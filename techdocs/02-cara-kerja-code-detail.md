# Cara Kerja Code Windmill Secara Detail

> **Dokumentasi Teknis**
> Windmill Developer Platform - Internal Code Mechanics
> Versi: 1.0
> Tanggal: 2025-01-22

## Daftar Isi

1. [Job Execution Lifecycle](#1-job-execution-lifecycle)
2. [Queue System Detail](#2-queue-system-detail)
3. [Language Executor Internals](#3-language-executor-internals)
4. [Workflow Engine](#4-workflow-engine)
5. [Permission System](#5-permission-system)
6. [Dependency Caching](#6-dependency-caching)
7. [Sandboxing & Security](#7-sandboxing--security)
8. [Real-time Updates (WebSocket)](#8-real-time-updates-websocket)
9. [Trigger System](#9-trigger-system)
10. [Database Transaction Patterns](#10-database-transaction-patterns)

---

## 1. Job Execution Lifecycle

### 1.1 Overview

Job execution di Windmill mengikuti alur berikut:

```
┌─────────────────────────────────────────────────────────────────┐
│                   JOB EXECUTION LIFECYCLE                        │
└─────────────────────────────────────────────────────────────────┘

User/Trigger Request
        │
        ▼
┌───────────────────┐
│ 1. Job Creation   │ ← API validates permissions
│    (API Server)   │ ← Creates UUID
│                   │ ← Prepares metadata
└────────┬──────────┘
         │ INSERT INTO v2_job
         ▼
┌───────────────────┐
│ 2. Queue Insert   │ ← INSERT INTO v2_job_queue
│    (Database)     │ ← Set priority, scheduled_for
│                   │ ← Apply concurrency limits
└────────┬──────────┘
         │
         │ Worker polls queue
         ▼
┌───────────────────┐
│ 3. Job Claiming   │ ← UPDATE ... FOR UPDATE SKIP LOCKED
│    (Worker)       │ ← Set running = true
│                   │ ← Assign worker ID
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ 4. Job Setup      │ ← Create job directory
│    (Worker)       │ ← Write args to inner.json
│                   │ ← Determine language executor
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ 5. Dependency     │ ← Check cache
│    Resolution     │ ← Install if missing
│    (Executor)     │ ← Setup virtual environment
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ 6. Script Exec    │ ← Execute in sandbox (NSJAIL)
│    (Executor)     │ ← Stream logs to DB
│                   │ ← Monitor memory/CPU
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ 7. Result Process │ ← Parse result.json
│    (Worker)       │ ← INSERT INTO v2_job_completed
│                   │ ← DELETE FROM v2_job_queue
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ 8. Cleanup        │ ← Remove job directory (optional)
│    (Worker)       │ ← Update metrics
│                   │ ← Trigger next flow step (if flow)
└───────────────────┘
```

### 1.2 Job Creation Detail

**File**: `backend/windmill-api/src/jobs.rs`

```rust
pub async fn run_job_by_path(
    Extension(db): Extension<DB>,
    Path((w_id, path)): Path<(String, String)>,
    authed: ApiAuthed,
    Json(payload): Json<RunJobByPath>,
) -> JsonResult<Uuid> {
    // 1. Get script metadata
    let script = sqlx::query_as!(
        Script,
        "SELECT workspace_id, hash, path, content, language,
                lock, schema, dedicated_worker, tag,
                concurrent_limit, concurrency_time_window_s,
                timeout, priority
         FROM script
         WHERE workspace_id = $1 AND path = $2 AND archived = false",
        w_id,
        path
    )
    .fetch_one(&db)
    .await
    .map_err(|_| Error::NotFound(format!("Script not found: {}", path)))?;

    // 2. Validate permissions
    let authed_owner = authed.username.clone();
    require_owner_of_path(&authed, &path)?;

    // 3. Check concurrency limits
    if let Some(limit) = script.concurrent_limit {
        let current_count = sqlx::query_scalar!(
            "SELECT COUNT(*)::int FROM v2_job_queue
             WHERE workspace_id = $1
               AND script_path = $2
               AND running = true",
            w_id,
            path
        )
        .fetch_one(&db)
        .await?;

        if current_count >= limit {
            return Err(Error::ConcurrencyLimitReached);
        }
    }

    // 4. Create job ID
    let job_id = Uuid::new_v4();

    // 5. Start database transaction
    let mut tx = db.begin().await?;

    // 6. Insert job metadata
    sqlx::query!(
        "INSERT INTO v2_job (
            id, workspace_id, created_by, created_at,
            script_path, script_hash, script_lang,
            args, kind, tag, timeout, priority,
            permissioned_as
         ) VALUES (
            $1, $2, $3, now(),
            $4, $5, $6,
            $7, 'script', $8, $9, $10,
            $11
         )",
        job_id,
        w_id,
        authed.username,
        script.path,
        script.hash,
        script.language as ScriptLang,
        payload.args,
        script.tag,
        script.timeout,
        script.priority,
        authed_owner  // Job will run with these permissions
    )
    .execute(&mut *tx)
    .await?;

    // 7. Calculate scheduled_for time
    let scheduled_for = match payload.scheduled_for {
        Some(timestamp) => timestamp,
        None => chrono::Utc::now(),
    };

    // 8. Insert into queue
    sqlx::query!(
        "INSERT INTO v2_job_queue (
            id, workspace_id, scheduled_for,
            running, priority, tag
         ) VALUES (
            $1, $2, $3,
            false, $4, $5
         )",
        job_id,
        w_id,
        scheduled_for,
        script.priority,
        script.tag
    )
    .execute(&mut *tx)
    .await?;

    // 9. Commit transaction
    tx.commit().await?;

    // 10. Return job ID
    Ok(Json(job_id))
}
```

**Key Points**:
- Permission check dilakukan sebelum job creation
- Concurrency limit dicek untuk menghindari overload
- Transaction memastikan atomic insert ke `v2_job` dan `v2_job_queue`
- `permissioned_as` menentukan user context untuk job execution
- Tag digunakan untuk worker routing

---

## 2. Queue System Detail

### 2.1 Queue Pull Query

**File**: `backend/windmill-worker/src/worker.rs`

Worker menggunakan query yang sophisticated untuk pull jobs:

```rust
pub async fn pull_job(
    db: &DB,
    worker_name: &str,
    worker_group: &str,
    custom_tags: &[String],
) -> Result<Option<QueuedJob>> {
    let job = sqlx::query_as!(
        QueuedJob,
        r#"
        UPDATE v2_job_queue
        SET
            running = true,
            started_at = now(),
            worker = $1
        WHERE id = (
            SELECT q.id
            FROM v2_job_queue q
            INNER JOIN v2_job j ON q.id = j.id
            WHERE
                q.running = false
                AND q.scheduled_for <= now()

                -- Suspend handling
                AND (q.suspend = 0 OR q.suspend_until < now())

                -- Worker group filter
                AND (
                    -- No tag means any worker can take it
                    q.tag IS NULL
                    -- Or tag matches worker's custom tags
                    OR q.tag = ANY($2)
                )

                -- Concurrency key handling
                AND NOT EXISTS (
                    SELECT 1 FROM concurrency_counter cc
                    WHERE cc.concurrency_id = j.concurrency_key
                    AND jsonb_array_length(cc.job_uuids) >=
                        (SELECT max_concurrent FROM concurrency_limits
                         WHERE id = j.concurrency_key)
                )

            ORDER BY
                -- Priority first (DESC NULLS LAST means NULL is lowest)
                q.priority DESC NULLS LAST,
                -- Then by scheduled time (FIFO)
                q.scheduled_for ASC

            LIMIT 1

            -- CRITICAL: Prevent race conditions between workers
            FOR UPDATE SKIP LOCKED
        )
        RETURNING
            v2_job_queue.id,
            v2_job_queue.workspace_id,
            v2_job_queue.started_at,
            v2_job_queue.tag
        "#,
        worker_name,
        custom_tags
    )
    .fetch_optional(db)
    .await?;

    Ok(job)
}
```

**Key Mechanisms**:

1. **`FOR UPDATE SKIP LOCKED`**:
   - Ensures only one worker claims a job
   - Workers yang concurrent tidak akan blocking
   - Skip jobs yang sedang di-lock oleh worker lain

2. **Priority Handling**:
   - Higher priority jobs diambil dulu
   - `NULLS LAST` berarti jobs tanpa priority paling rendah

3. **Scheduled Jobs**:
   - `scheduled_for <= now()` ensures jobs run at correct time
   - Supports delayed/scheduled execution

4. **Suspend Mechanism**:
   - Jobs bisa di-suspend (e.g., waiting for approval)
   - `suspend_until` untuk temporary pause

5. **Worker Tags**:
   - Jobs dengan tag hanya diambil oleh workers dengan tag matching
   - `NULL` tag means any worker can take it

6. **Concurrency Control**:
   - Limit concurrent runs per concurrency_key
   - Implemented via `concurrency_counter` table

### 2.2 Concurrency Management

**Concurrency Key Pattern**:

```rust
// File: backend/windmill-api/src/jobs.rs

pub async fn handle_concurrency_limit(
    db: &DB,
    job_id: Uuid,
    concurrency_key: &str,
    max_concurrent: i32,
) -> Result<()> {
    // 1. Try to acquire slot
    let acquired = sqlx::query_scalar!(
        r#"
        INSERT INTO concurrency_counter (concurrency_id, job_uuids)
        VALUES ($1, $2::jsonb)
        ON CONFLICT (concurrency_id) DO UPDATE
        SET job_uuids = (
            CASE
                WHEN jsonb_array_length(concurrency_counter.job_uuids) < $3
                THEN concurrency_counter.job_uuids || $2::jsonb
                ELSE concurrency_counter.job_uuids
            END
        )
        RETURNING (jsonb_array_length(job_uuids) <= $3) as acquired
        "#,
        concurrency_key,
        serde_json::json!([job_id]),
        max_concurrent
    )
    .fetch_one(db)
    .await?;

    if !acquired.unwrap_or(false) {
        // 2. Suspend job if limit reached
        sqlx::query!(
            "UPDATE v2_job_queue
             SET suspend = suspend + 1,
                 suspend_until = now() + interval '10 seconds'
             WHERE id = $1",
            job_id
        )
        .execute(db)
        .await?;
    }

    Ok(())
}

// Release slot when job completes
pub async fn release_concurrency_slot(
    db: &DB,
    job_id: Uuid,
    concurrency_key: &str,
) -> Result<()> {
    sqlx::query!(
        r#"
        UPDATE concurrency_counter
        SET job_uuids = (
            SELECT jsonb_agg(elem)
            FROM jsonb_array_elements(job_uuids) elem
            WHERE elem::text != $1::text
        )
        WHERE concurrency_id = $2
        "#,
        job_id.to_string(),
        concurrency_key
    )
    .execute(db)
    .await?;

    Ok(())
}
```

---

## 3. Language Executor Internals

### 3.1 Python Executor Deep Dive

**File**: `backend/windmill-worker/src/python_executor.rs`

```rust
pub async fn execute_python(
    job: &QueuedJob,
    db: &DB,
    job_dir: &str,
) -> Result<JobResult> {
    // ========================================
    // PHASE 1: Script Preparation
    // ========================================

    // 1. Get job details with script content
    let job_details = sqlx::query_as!(
        JobDetails,
        "SELECT
            j.id, j.workspace_id, j.args, j.timeout,
            j.raw_code as content,
            j.raw_lock as lock_file
         FROM v2_job j
         WHERE j.id = $1",
        job.id
    )
    .fetch_one(db)
    .await?;

    // 2. Write script to main.py
    let main_py_path = format!("{}/main.py", job_dir);
    tokio::fs::write(&main_py_path, &job_details.content).await?;

    // 3. Write args to inner.json (for wmill.* SDK functions)
    let inner_json = serde_json::to_string_pretty(&job_details.args)?;
    tokio::fs::write(
        format!("{}/inner.json", job_dir),
        inner_json
    ).await?;

    // ========================================
    // PHASE 2: Dependency Resolution
    // ========================================

    // 4. Parse requirements from script or lockfile
    let requirements = if let Some(lock) = &job_details.lock_file {
        // Use lockfile if available (preferred for reproducibility)
        parse_python_lockfile(lock)?
    } else {
        // Parse from script imports
        parse_python_imports(&job_details.content)?
    };

    // 5. Generate cache key from requirements
    let cache_key = calculate_cache_hash(&requirements);
    let cache_dir = format!("/tmp/windmill/cache/python_3_11/{}", cache_key);

    // 6. Setup virtualenv (cached or new)
    let venv_path = if Path::new(&cache_dir).exists() {
        tracing::info!("Cache hit for {}", cache_key);
        cache_dir
    } else {
        tracing::info!("Cache miss, creating virtualenv");
        create_python_venv(&cache_dir, &requirements).await?
    };

    // ========================================
    // PHASE 3: Execution Setup
    // ========================================

    // 7. Prepare environment variables
    let mut env_vars = HashMap::new();
    env_vars.insert("PATH", format!("{}/bin:/usr/local/bin:/usr/bin", venv_path));
    env_vars.insert("PYTHONPATH", job_dir.to_string());
    env_vars.insert("WM_WORKSPACE", job.workspace_id.clone());
    env_vars.insert("WM_JOB_ID", job.id.to_string());

    // Add workspace env vars from database
    let workspace_envs = sqlx::query_as!(
        WorkspaceEnv,
        "SELECT name, value FROM workspace_env WHERE workspace_id = $1",
        job.workspace_id
    )
    .fetch_all(db)
    .await?;

    for env in workspace_envs {
        env_vars.insert(&env.name, env.value);
    }

    // 8. Build NSJAIL command
    let mut nsjail_cmd = Command::new("nsjail");
    nsjail_cmd
        .args(&[
            "--config", "/etc/nsjail/nsjail.cfg",
            "--cwd", job_dir,
            "--bindmount", &format!("{}:/tmp/shared", job_dir),
            "--bindmount", &format!("{}:/tmp/venv:ro", venv_path),
            "--time_limit", &job_details.timeout.unwrap_or(300).to_string(),
            "--rlimit_as", "soft",  // Memory limit
            "--"
        ])
        .arg("/tmp/venv/bin/python3")
        .arg("main.py")
        .current_dir(job_dir)
        .stdout(Stdio::piped())
        .stderr(Stdio::piped());

    // Apply env vars
    for (key, val) in env_vars {
        nsjail_cmd.env(key, val);
    }

    // ========================================
    // PHASE 4: Execution
    // ========================================

    // 9. Start process
    let mut child = nsjail_cmd.spawn()?;
    let job_id = job.id;

    // 10. Stream logs to database (concurrent task)
    let stdout = child.stdout.take().unwrap();
    let stderr = child.stderr.take().unwrap();

    let log_handle = tokio::spawn(async move {
        stream_logs_to_db(db, job_id, stdout, stderr).await
    });

    // 11. Monitor memory usage (concurrent task)
    let pid = child.id().unwrap();
    let memory_monitor = tokio::spawn(async move {
        monitor_memory_usage(db, job_id, pid).await
    });

    // 12. Wait for completion
    let start_time = Instant::now();
    let status = child.wait().await?;
    let duration_ms = start_time.elapsed().as_millis() as i64;

    // 13. Wait for log streaming to finish
    log_handle.await??;
    let peak_memory_mb = memory_monitor.await??;

    // ========================================
    // PHASE 5: Result Processing
    // ========================================

    // 14. Read result from result.json (written by script)
    let result_path = format!("{}/result.json", job_dir);
    let result = if status.success() && Path::new(&result_path).exists() {
        let result_str = tokio::fs::read_to_string(&result_path).await?;
        Some(serde_json::from_str(&result_str)?)
    } else {
        None
    };

    // 15. Build JobResult
    Ok(JobResult {
        success: status.success(),
        result,
        exit_code: status.code(),
        duration_ms,
        memory_peak_mb: peak_memory_mb,
    })
}

// ============================================
// Helper: Stream logs to database
// ============================================

async fn stream_logs_to_db(
    db: &DB,
    job_id: Uuid,
    stdout: impl AsyncRead + Unpin,
    stderr: impl AsyncRead + Unpin,
) -> Result<()> {
    let mut stdout_reader = BufReader::new(stdout).lines();
    let mut stderr_reader = BufReader::new(stderr).lines();

    let mut log_buffer = String::new();
    let mut log_offset = 0;

    loop {
        tokio::select! {
            // Read from stdout
            line = stdout_reader.next_line() => {
                match line? {
                    Some(line) => {
                        log_buffer.push_str(&line);
                        log_buffer.push('\n');
                    }
                    None => break,
                }
            }

            // Read from stderr
            line = stderr_reader.next_line() => {
                match line? {
                    Some(line) => {
                        log_buffer.push_str("[STDERR] ");
                        log_buffer.push_str(&line);
                        log_buffer.push('\n');
                    }
                    None => break,
                }
            }
        }

        // Flush logs to DB every 1000 lines or 100KB
        if log_buffer.lines().count() > 1000 || log_buffer.len() > 100_000 {
            flush_logs_to_db(db, job_id, &log_buffer, log_offset).await?;
            log_offset += log_buffer.len() as i32;
            log_buffer.clear();
        }
    }

    // Flush remaining logs
    if !log_buffer.is_empty() {
        flush_logs_to_db(db, job_id, &log_buffer, log_offset).await?;
    }

    Ok(())
}

async fn flush_logs_to_db(
    db: &DB,
    job_id: Uuid,
    logs: &str,
    offset: i32,
) -> Result<()> {
    sqlx::query!(
        "INSERT INTO job_logs (job_id, logs, log_offset, created_at)
         VALUES ($1, $2, $3, now())
         ON CONFLICT (job_id, log_offset) DO UPDATE
         SET logs = job_logs.logs || EXCLUDED.logs",
        job_id,
        logs,
        offset
    )
    .execute(db)
    .await?;

    Ok(())
}
```

### 3.2 TypeScript/Deno Executor

**File**: `backend/windmill-worker/src/deno_executor.rs`

```rust
pub async fn execute_deno(
    job: &QueuedJob,
    db: &DB,
    job_dir: &str,
) -> Result<JobResult> {
    // 1. Write TypeScript code
    let main_ts = format!("{}/main.ts", job_dir);
    tokio::fs::write(&main_ts, &job.raw_code).await?;

    // 2. Resolve dependencies from lockfile or parse imports
    let deps = if let Some(lock) = &job.raw_lock {
        // Parse package.json-style lockfile
        parse_npm_lockfile(lock)?
    } else {
        // Parse imports from TypeScript
        parse_ts_imports(&job.raw_code)?
    };

    // 3. Install dependencies via Deno cache
    if !deps.is_empty() {
        let cache_dir = format!("/tmp/windmill/cache/deno/{}", job.script_hash);
        ensure_deno_cache(&cache_dir, &deps).await?;
    }

    // 4. Execute via Deno
    let mut deno_cmd = Command::new("deno");
    deno_cmd
        .args(&[
            "run",
            "--allow-all",  // Permissions (can be restricted per script)
            "--import-map", &format!("{}/import_map.json", job_dir),
            "--cached-only",  // Use only cached deps
            "main.ts"
        ])
        .current_dir(job_dir)
        .env("WM_WORKSPACE", &job.workspace_id)
        .env("WM_JOB_ID", &job.id.to_string())
        .stdout(Stdio::piped())
        .stderr(Stdio::piped());

    // Execute and process (similar to Python)
    execute_and_process(deno_cmd, db, job).await
}
```

---

## 4. Workflow Engine

### 4.1 Flow Execution

**File**: `backend/windmill-worker/src/worker_flow.rs`

```rust
pub async fn execute_flow(
    flow_job: &QueuedJob,
    db: &DB,
) -> Result<JobResult> {
    // 1. Parse flow definition
    let flow_value: FlowValue = serde_json::from_value(
        flow_job.raw_flow.clone()
    )?;

    // 2. Initialize flow status
    let mut flow_status = FlowStatus {
        modules: vec![],
        failure_module: None,
        retry: HashMap::new(),
    };

    // 3. Execute modules sequentially
    for (idx, module) in flow_value.modules.iter().enumerate() {
        // 3a. Check if should skip
        if should_skip_module(module, &flow_status)? {
            flow_status.modules.push(FlowStatusModule {
                type_: "WaitingForPriorSteps".to_string(),
                ..Default::default()
            });
            continue;
        }

        // 3b. Transform inputs using previous results
        let transformed_args = transform_module_inputs(
            &module.value.input_transforms,
            &flow_status,
            &flow_job.args,
        )?;

        // 3c. Create child job for this module
        let module_job_id = match &module.value {
            ModuleValue::Script { path, hash } => {
                create_script_job(
                    db,
                    &flow_job.workspace_id,
                    path,
                    *hash,
                    transformed_args,
                    Some(flow_job.id),  // parent_job
                    idx as i32,  // flow_step
                    &module.id,  // flow_step_id
                ).await?
            }
            ModuleValue::Flow { path } => {
                create_flow_job(
                    db,
                    &flow_job.workspace_id,
                    path,
                    transformed_args,
                    Some(flow_job.id),
                    idx as i32,
                ).await?
            }
            ModuleValue::RawScript { content, language } => {
                create_raw_script_job(
                    db,
                    &flow_job.workspace_id,
                    content,
                    *language,
                    transformed_args,
                    Some(flow_job.id),
                    idx as i32,
                ).await?
            }
        };

        // 3d. Update flow status (in progress)
        flow_status.modules.push(FlowStatusModule {
            type_: "InProgress".to_string(),
            job: Some(module_job_id.to_string()),
            ..Default::default()
        });

        update_flow_status(db, flow_job.id, &flow_status).await?;

        // 3e. Wait for module completion
        let module_result = wait_for_job_completion(
            db,
            module_job_id,
            module.stop_after_if_expr.as_ref(),
            module.sleep.as_ref(),
        ).await?;

        // 3f. Handle result
        match module_result.status {
            JobStatus::Success => {
                flow_status.modules[idx] = FlowStatusModule {
                    type_: "Success".to_string(),
                    job: Some(module_job_id.to_string()),
                    result: module_result.result.clone(),
                    ..Default::default()
                };
            }
            JobStatus::Failure => {
                // Handle retry
                if let Some(retry) = &module.retry {
                    let attempts = flow_status.retry
                        .entry(module.id.clone())
                        .or_insert(0);

                    if *attempts < retry.max_attempts {
                        *attempts += 1;
                        // Retry this module
                        continue;
                    }
                }

                // Execute error handler if exists
                if let Some(error_handler) = &flow_value.failure_module {
                    flow_status.failure_module = Some(Box::new(
                        execute_error_handler(
                            db,
                            flow_job,
                            error_handler,
                            &module_result,
                        ).await?
                    ));
                }

                // Fail flow
                return Err(Error::FlowStepFailed(idx, module_result.error));
            }
            _ => {}
        }

        update_flow_status(db, flow_job.id, &flow_status).await?;

        // 3g. Handle branches (if this was a branch module)
        if let Some(branches) = &module.branches {
            let branch_to_execute = evaluate_branch_predicate(
                branches,
                &module_result.result,
            )?;

            if let Some(branch) = branch_to_execute {
                // Execute branch as sub-flow
                execute_branch(db, flow_job, &branch, &flow_status).await?;
            }
        }

        // 3h. Handle loops (for-each)
        if let Some(for_loop) = &module.for_loop {
            let iterator_value = evaluate_iterator(
                &for_loop.iterator,
                &flow_status,
            )?;

            if let Some(items) = iterator_value.as_array() {
                for (loop_idx, item) in items.iter().enumerate() {
                    // Execute module for each item
                    let loop_args = serde_json::json!({
                        "iter": {
                            "value": item,
                            "index": loop_idx,
                        }
                    });

                    // Create and execute loop iteration job
                    // (similar to module execution above)
                }
            }
        }
    }

    // 4. Return flow result
    Ok(JobResult {
        success: true,
        result: Some(serde_json::to_value(&flow_status)?),
        duration_ms: 0,  // Calculated separately
        ..Default::default()
    })
}

// ============================================
// Helper: Transform module inputs
// ============================================

fn transform_module_inputs(
    transforms: &HashMap<String, InputTransform>,
    flow_status: &FlowStatus,
    flow_args: &serde_json::Value,
) -> Result<serde_json::Value> {
    let mut result = serde_json::Map::new();

    for (key, transform) in transforms {
        let value = match transform.type_.as_str() {
            "static" => {
                // Static value
                transform.value.clone()
            }
            "javascript" => {
                // Evaluate JavaScript expression
                let expr = transform.expr.as_ref()
                    .ok_or(Error::MissingExpression)?;

                evaluate_js_expression(expr, flow_status, flow_args)?
            }
            "previous_result" => {
                // Get result from previous step
                let step_idx = transform.step_index
                    .ok_or(Error::MissingStepIndex)?;

                flow_status.modules
                    .get(step_idx)
                    .and_then(|m| m.result.clone())
                    .ok_or(Error::StepResultNotFound(step_idx))?
            }
            "flow_input" => {
                // Get from flow input args
                let path = transform.path.as_ref()
                    .ok_or(Error::MissingPath)?;

                get_json_path(flow_args, path)?
            }
            _ => return Err(Error::UnknownTransformType(transform.type_.clone()))
        };

        result.insert(key.clone(), value);
    }

    Ok(serde_json::Value::Object(result))
}
```

### 4.2 Branch Evaluation

```rust
fn evaluate_branch_predicate(
    branches: &[Branch],
    previous_result: &Option<serde_json::Value>,
) -> Result<Option<Branch>> {
    for branch in branches {
        // Evaluate predicate expression
        let predicate_result = evaluate_js_expression(
            &branch.predicate,
            &previous_result,
        )?;

        // Check if predicate is truthy
        if is_truthy(&predicate_result) {
            return Ok(Some(branch.clone()));
        }
    }

    // No matching branch (use default if exists)
    Ok(branches.iter().find(|b| b.is_default).cloned())
}
```

---

## 5. Permission System

### 5.1 Permission Check

**File**: `backend/windmill-common/src/permissions.rs`

```rust
#[derive(Debug, Clone)]
pub struct Authed {
    pub username: String,
    pub email: String,
    pub is_admin: bool,
    pub is_operator: bool,
    pub groups: Vec<String>,
    pub folders: Vec<String>,
}

pub async fn require_owner_of_path(
    authed: &Authed,
    db: &DB,
    workspace_id: &str,
    path: &str,
) -> Result<()> {
    // 1. Admins can access everything
    if authed.is_admin {
        return Ok(());
    }

    // 2. Parse path to get folder
    let folder = extract_folder_from_path(path);

    // 3. Check if user is in allowed folders
    if folder == "f/starter" || authed.folders.contains(&folder) {
        return Ok(());
    }

    // 4. Check extra_perms for this resource
    let extra_perms = get_extra_perms(db, workspace_id, path).await?;

    if is_allowed_in_extra_perms(&extra_perms, authed) {
        return Ok(());
    }

    // 5. Deny access
    Err(Error::PermissionDenied(format!(
        "User {} not allowed to access {}",
        authed.username, path
    )))
}

fn is_allowed_in_extra_perms(
    extra_perms: &serde_json::Value,
    authed: &Authed,
) -> bool {
    if let Some(perms) = extra_perms.as_object() {
        // Check individual user permission
        if let Some(true) = perms.get(&authed.username).and_then(|v| v.as_bool()) {
            return true;
        }

        // Check group permissions
        for group in &authed.groups {
            if let Some(true) = perms.get(group).and_then(|v| v.as_bool()) {
                return true;
            }
        }
    }

    false
}
```

### 5.2 Extra Permissions Structure

```json
{
  "extra_perms": {
    "u/alice": true,
    "u/bob": false,
    "g/developers": true,
    "g/viewers": false,
    "f/engineering": true
  }
}
```

---

## 6. Dependency Caching

### 6.1 Cache Key Generation

```rust
pub fn calculate_cache_hash(requirements: &[String]) -> String {
    use sha2::{Sha256, Digest};

    // Sort requirements for deterministic hash
    let mut sorted_reqs = requirements.to_vec();
    sorted_reqs.sort();

    // Create hash
    let mut hasher = Sha256::new();
    for req in sorted_reqs {
        hasher.update(req.as_bytes());
        hasher.update(b"\n");
    }

    format!("{:x}", hasher.finalize())
}
```

### 6.2 Cache Directory Structure

```
/tmp/windmill/cache/
├── python_3_11/
│   ├── <hash1>/          # Virtualenv for specific deps
│   │   ├── bin/
│   │   ├── lib/
│   │   └── pyvenv.cfg
│   └── <hash2>/
├── deno/
│   ├── <hash1>/          # node_modules cache
│   │   └── node_modules/
│   └── <hash2>/
├── go/
│   ├── <hash1>/          # go.mod cache
│   │   └── go.mod
│   └── <hash2>/
└── uv/                   # UV package manager cache
    └── ...
```

---

## 7. Sandboxing & Security

### 7.1 NSJAIL Configuration

**File**: `/etc/nsjail/nsjail.cfg`

```protobuf
mode: ONCE
hostname: "windmill-job"
cwd: "/tmp/job"

# Filesystem isolation
mount {
  src: "/tmp/job"
  dst: "/tmp/job"
  is_bind: true
  rw: true
}

mount {
  src: "/usr"
  dst: "/usr"
  is_bind: true
  rw: false  # Read-only
}

mount {
  src: "/lib"
  dst: "/lib"
  is_bind: true
  rw: false
}

# User namespace
uidmap {
  inside_id: "1000"
  outside_id: "1000"
  count: 1
}

gidmap {
  inside_id: "1000"
  outside_id: "1000"
  count: 1
}

# Resource limits
rlimit_as_type: SOFT  # Memory limit
rlimit_cpu_type: SOFT  # CPU time limit
rlimit_fsize_type: SOFT  # File size limit
rlimit_nofile_type: SOFT  # Open files limit

# Network (can be disabled)
clone_newnet: false

# Time limit (seconds)
time_limit: 300
```

### 7.2 Secret Access Control

```rust
pub async fn get_variable_value(
    db: &DB,
    workspace_id: &str,
    path: &str,
    authed: &Authed,
) -> Result<String> {
    // 1. Check permissions
    require_owner_of_path(authed, db, workspace_id, path).await?;

    // 2. Get encrypted value
    let variable = sqlx::query!(
        "SELECT value, is_secret FROM variable
         WHERE workspace_id = $1 AND path = $2",
        workspace_id,
        path
    )
    .fetch_one(db)
    .await?;

    // 3. Decrypt if secret
    let value = if variable.is_secret {
        decrypt_value(&variable.value)?
    } else {
        variable.value
    };

    Ok(value)
}

fn decrypt_value(encrypted: &str) -> Result<String> {
    use aes_gcm::{Aes256Gcm, Key, Nonce};
    use aes_gcm::aead::{Aead, NewAead};

    // Get encryption key from environment
    let key_bytes = std::env::var("ENCRYPTION_KEY")?;
    let key = Key::from_slice(key_bytes.as_bytes());
    let cipher = Aes256Gcm::new(key);

    // Decrypt
    let encrypted_bytes = base64::decode(encrypted)?;
    let nonce = Nonce::from_slice(&encrypted_bytes[0..12]);
    let ciphertext = &encrypted_bytes[12..];

    let plaintext = cipher
        .decrypt(nonce, ciphertext)
        .map_err(|_| Error::DecryptionFailed)?;

    Ok(String::from_utf8(plaintext)?)
}
```

---

## 8. Real-time Updates (WebSocket)

### 8.1 WebSocket Handler

**File**: `backend/windmill-api/src/jobs.rs`

```rust
pub async fn get_job_updates(
    ws: WebSocketUpgrade,
    Path((w_id, job_id)): Path<(String, Uuid)>,
    authed: ApiAuthed,
    Extension(db): Extension<DB>,
) -> impl IntoResponse {
    ws.on_upgrade(move |socket| {
        handle_job_updates_socket(socket, w_id, job_id, authed, db)
    })
}

async fn handle_job_updates_socket(
    mut socket: WebSocket,
    workspace_id: String,
    job_id: Uuid,
    authed: ApiAuthed,
    db: DB,
) {
    // 1. Check permissions
    if let Err(e) = check_job_access(&db, &workspace_id, job_id, &authed).await {
        let _ = socket.send(Message::Text(
            serde_json::to_string(&json!({
                "error": e.to_string()
            })).unwrap()
        )).await;
        return;
    }

    // 2. Stream logs and status updates
    let mut last_log_offset = 0;
    let mut last_status = None;

    loop {
        tokio::select! {
            // Check for new logs every 500ms
            _ = tokio::time::sleep(Duration::from_millis(500)) => {
                // Get new logs
                let new_logs = sqlx::query!(
                    "SELECT logs, log_offset FROM job_logs
                     WHERE job_id = $1 AND log_offset > $2
                     ORDER BY log_offset",
                    job_id,
                    last_log_offset
                )
                .fetch_all(&db)
                .await;

                if let Ok(logs) = new_logs {
                    for log in logs {
                        let _ = socket.send(Message::Text(
                            serde_json::to_string(&json!({
                                "type": "log",
                                "content": log.logs,
                                "offset": log.log_offset
                            })).unwrap()
                        )).await;

                        last_log_offset = log.log_offset;
                    }
                }

                // Check job status
                let status = get_job_status(&db, job_id).await.ok();
                if status != last_status {
                    if let Some(s) = &status {
                        let _ = socket.send(Message::Text(
                            serde_json::to_string(&json!({
                                "type": "status",
                                "status": s
                            })).unwrap()
                        )).await;
                    }
                    last_status = status.clone();

                    // Exit if job completed
                    if matches!(status, Some(JobStatus::Success | JobStatus::Failure | JobStatus::Canceled)) {
                        break;
                    }
                }
            }

            // Handle client messages
            msg = socket.recv() => {
                match msg {
                    Some(Ok(Message::Close(_))) | None => break,
                    _ => {}
                }
            }
        }
    }
}
```

---

## 9. Trigger System

### 9.1 HTTP Trigger

**File**: `backend/windmill-api/src/triggers/http.rs`

```rust
pub async fn handle_http_trigger(
    Path(route_path): Path<String>,
    method: Method,
    headers: HeaderMap,
    body: Bytes,
    Extension(db): Extension<DB>,
) -> Result<Response> {
    // 1. Find matching trigger
    let trigger = sqlx::query_as!(
        HttpTrigger,
        "SELECT * FROM http_trigger
         WHERE route_path = $1 AND http_method = $2
         AND (workspaced_route = false OR ...)",  // Complex routing logic
        route_path,
        method.as_str()
    )
    .fetch_optional(&db)
    .await?
    .ok_or(Error::TriggerNotFound)?;

    // 2. Authenticate request
    let authenticated = match trigger.authentication_method {
        AuthMethod::None => true,
        AuthMethod::ApiKey => validate_api_key(&headers, &db).await?,
        AuthMethod::BasicHttp => validate_basic_auth(&headers).await?,
        AuthMethod::CustomScript => {
            execute_auth_script(&trigger.authentication_resource_path, &headers).await?
        }
        _ => false,
    };

    if !authenticated {
        return Err(Error::Unauthorized);
    }

    // 3. Parse request body as args
    let args = parse_request_body(
        &body,
        headers.get("content-type"),
        trigger.wrap_body,
    )?;

    // 4. Create job
    let job_id = if trigger.is_flow {
        run_flow_by_path(&db, &trigger.workspace_id, &trigger.script_path, args).await?
    } else {
        run_script_by_path(&db, &trigger.workspace_id, &trigger.script_path, args).await?
    };

    // 5. Handle async vs sync
    if trigger.is_async {
        // Return immediately with job ID
        Ok(Response::builder()
            .status(202)
            .body(json!({ "job_id": job_id }).to_string())
            .unwrap())
    } else {
        // Wait for result
        let result = wait_for_job_result(&db, job_id, Duration::from_secs(300)).await?;

        Ok(Response::builder()
            .status(200)
            .body(serde_json::to_string(&result.result).unwrap())
            .unwrap())
    }
}
```

### 9.2 Kafka Trigger (Background Daemon)

**File**: `backend/windmill-api/src/triggers/kafka/mod.rs`

```rust
pub async fn run_kafka_consumer(
    trigger: KafkaTrigger,
    db: DB,
) {
    let config = ClientConfig::new()
        .set("bootstrap.servers", &trigger.kafka_resource.brokers)
        .set("group.id", &trigger.group_id)
        .set("auto.offset.reset", "earliest");

    let consumer: StreamConsumer = config.create().unwrap();
    consumer.subscribe(&trigger.topics.split(',').collect::<Vec<_>>()).unwrap();

    loop {
        match consumer.recv().await {
            Ok(message) => {
                // Parse message
                let payload = message.payload()
                    .and_then(|bytes| std::str::from_utf8(bytes).ok())
                    .unwrap_or("");

                let args = serde_json::json!({
                    "topic": message.topic(),
                    "key": message.key()
                        .and_then(|k| std::str::from_utf8(k).ok()),
                    "payload": payload,
                    "offset": message.offset(),
                    "partition": message.partition(),
                });

                // Trigger job
                let job_id = if trigger.is_flow {
                    run_flow_by_path(
                        &db,
                        &trigger.workspace_id,
                        &trigger.script_path,
                        args
                    ).await
                } else {
                    run_script_by_path(
                        &db,
                        &trigger.workspace_id,
                        &trigger.script_path,
                        args
                    ).await
                };

                match job_id {
                    Ok(id) => tracing::info!("Triggered job {} from Kafka", id),
                    Err(e) => tracing::error!("Failed to trigger job: {}", e),
                }

                // Commit offset
                consumer.commit_message(&message, CommitMode::Async).unwrap();
            }
            Err(e) => {
                tracing::error!("Kafka error: {}", e);
                tokio::time::sleep(Duration::from_secs(5)).await;
            }
        }
    }
}
```

---

## 10. Database Transaction Patterns

### 10.1 Optimistic Locking

```rust
pub async fn update_script_with_version_check(
    db: &DB,
    workspace_id: &str,
    path: &str,
    new_content: &str,
    expected_hash: i64,
) -> Result<i64> {
    let mut tx = db.begin().await?;

    // 1. Read current version
    let current = sqlx::query!(
        "SELECT hash FROM script
         WHERE workspace_id = $1 AND path = $2
         FOR UPDATE",  // Lock row
        workspace_id,
        path
    )
    .fetch_one(&mut *tx)
    .await?;

    // 2. Check version
    if current.hash != expected_hash {
        return Err(Error::ConcurrentModification);
    }

    // 3. Calculate new hash
    let new_hash = calculate_script_hash(new_content);

    // 4. Update
    sqlx::query!(
        "UPDATE script
         SET content = $1,
             hash = $2,
             edited_at = now(),
             parent_hashes = array_append(parent_hashes, $3)
         WHERE workspace_id = $4 AND path = $5",
        new_content,
        new_hash,
        current.hash,
        workspace_id,
        path
    )
    .execute(&mut *tx)
    .await?;

    tx.commit().await?;

    Ok(new_hash)
}
```

### 10.2 Batch Operations

```rust
pub async fn bulk_insert_jobs(
    db: &DB,
    jobs: Vec<JobToCreate>,
) -> Result<Vec<Uuid>> {
    let mut tx = db.begin().await?;

    let mut job_ids = Vec::new();

    for job in jobs {
        let job_id = Uuid::new_v4();

        sqlx::query!(
            "INSERT INTO v2_job (...) VALUES (...)",
            // ... bind all parameters
        )
        .execute(&mut *tx)
        .await?;

        job_ids.push(job_id);
    }

    tx.commit().await?;

    Ok(job_ids)
}
```

---

## Kesimpulan

Dokumentasi ini menjelaskan cara kerja internal Windmill secara detail:

1. **Job Lifecycle**: Dari creation hingga completion dengan transaction safety
2. **Queue System**: Sophisticated pull-based queue dengan priority, concurrency control
3. **Executors**: Multi-language execution dengan caching dan sandboxing
4. **Workflow Engine**: Complex flow orchestration dengan branches, loops, error handling
5. **Permissions**: Multi-level permission system (user, group, folder, extra_perms)
6. **Caching**: Intelligent dependency caching untuk performance
7. **Security**: NSJAIL sandboxing + encrypted secrets
8. **Real-time**: WebSocket untuk live log streaming
9. **Triggers**: Event-driven architecture (HTTP, Kafka, etc.)
10. **Database**: Transaction patterns untuk consistency

Semua komponen dirancang untuk scalability, security, dan reliability.
