# Design Patterns dan Critical Parts Windmill

> **Dokumentasi Teknis**
> Windmill Developer Platform - Architecture Patterns & Critical Components
> Versi: 1.0
> Tanggal: 2025-01-22

## Daftar Isi

1. [Design Patterns](#1-design-patterns)
2. [Critical Parts - Perlu Perhatian Khusus](#2-critical-parts---perlu-perhatian-khusus)
3. [Performance Optimization Patterns](#3-performance-optimization-patterns)
4. [Security Patterns](#4-security-patterns)
5. [Error Handling Patterns](#5-error-handling-patterns)
6. [Testing Strategies](#6-testing-strategies)
7. [Migration & Backwards Compatibility](#7-migration--backwards-compatibility)
8. [Best Practices](#8-best-practices)

---

## 1. Design Patterns

### 1.1 Pull-Based Queue Pattern

**Problem**: Distributed workers need to claim jobs without race conditions

**Solution**: PostgreSQL-based queue dengan `FOR UPDATE SKIP LOCKED`

```rust
// Pattern Implementation
let job = sqlx::query!(
    "UPDATE v2_job_queue
     SET running = true, worker = $1
     WHERE id = (
       SELECT id FROM v2_job_queue
       WHERE running = false AND scheduled_for <= now()
       ORDER BY priority DESC NULLS LAST, scheduled_for ASC
       LIMIT 1
       FOR UPDATE SKIP LOCKED  // 🔑 Critical: Prevents race conditions
     )
     RETURNING *"
)
.fetch_optional(db)
.await?;
```

**Benefits**:
- ✅ No central dispatcher needed (horizontal scaling)
- ✅ Workers fail independently
- ✅ Automatic load balancing
- ✅ Database handles locking

**Drawbacks**:
- ❌ Database becomes bottleneck at extreme scale
- ❌ Polling overhead (mitigated by `SLEEP_QUEUE`)

**Alternatives Considered**:
- Redis queue (lacks transactional guarantees)
- RabbitMQ (adds operational complexity)
- Message queue (eventual consistency issues)

**Decision**: PostgreSQL chosen for ACID guarantees and operational simplicity

---

### 1.2 Content-Addressable Caching Pattern

**Problem**: Dependency installation is slow, need deterministic caching

**Solution**: Hash-based cache keys from dependencies

```rust
// Pattern: Generate deterministic cache key
use sha2::{Sha256, Digest};

fn cache_key(requirements: &[String]) -> String {
    let mut sorted = requirements.to_vec();
    sorted.sort();  // 🔑 Deterministic ordering

    let mut hasher = Sha256::new();
    for req in sorted {
        hasher.update(req.as_bytes());
        hasher.update(b"\n");
    }

    format!("{:x}", hasher.finalize())
}

// Cache path
let cache_path = format!("/tmp/windmill/cache/python_3_11/{}", cache_key(&deps));

if Path::new(&cache_path).exists() {
    // Cache hit - reuse virtualenv
    return Ok(cache_path);
}
```

**Benefits**:
- ✅ Deterministic cache hits
- ✅ Automatic cache invalidation on dependency change
- ✅ Shared across all workers
- ✅ Survives worker restarts

**Critical Details**:
- **MUST** sort requirements for determinism
- **MUST** include version pins in hash
- **Consider** cache eviction strategy (LRU, size-based)

---

### 1.3 Optimistic Locking Pattern

**Problem**: Concurrent edits to scripts/flows cause data loss

**Solution**: Version-based optimistic locking

```rust
// Pattern: Check version before update
pub async fn update_script(
    db: &DB,
    path: &str,
    new_content: &str,
    expected_hash: i64,  // 🔑 Version check
) -> Result<i64> {
    let mut tx = db.begin().await?;

    // 1. Read current version (with row lock)
    let current = sqlx::query!(
        "SELECT hash FROM script
         WHERE path = $1
         FOR UPDATE",  // Lock row
        path
    )
    .fetch_one(&mut *tx)
    .await?;

    // 2. Verify version
    if current.hash != expected_hash {
        return Err(Error::ConcurrentModification(
            "Script was modified by another user"
        ));
    }

    // 3. Update with new version
    let new_hash = calculate_hash(new_content);

    sqlx::query!(
        "UPDATE script
         SET content = $1,
             hash = $2,
             parent_hashes = array_append(parent_hashes, $3)
         WHERE path = $4",
        new_content,
        new_hash,
        current.hash,  // Store parent for history
        path
    )
    .execute(&mut *tx)
    .await?;

    tx.commit().await?;

    Ok(new_hash)
}
```

**Benefits**:
- ✅ Prevents lost updates
- ✅ No long-held locks
- ✅ Maintains version history

**Tradeoffs**:
- ⚠️ Users must handle conflicts
- ⚠️ Frontend must refresh on conflict

---

### 1.4 Saga Pattern for Workflows

**Problem**: Multi-step workflows need compensating actions on failure

**Solution**: Flow status tracking dengan error handlers

```rust
// Pattern: Execute flow with compensation
pub async fn execute_flow_with_compensation(
    flow: &FlowValue,
    db: &DB,
) -> Result<()> {
    let mut flow_status = FlowStatus::new();
    let mut completed_steps = Vec::new();

    for (idx, module) in flow.modules.iter().enumerate() {
        // Execute step
        match execute_module(module, db).await {
            Ok(result) => {
                completed_steps.push((idx, result));
                flow_status.mark_success(idx, result);
            }
            Err(e) => {
                // 🔑 Compensating actions
                if let Some(error_handler) = &flow.failure_module {
                    execute_error_handler(error_handler, &e).await?;
                }

                // Rollback completed steps (if defined)
                for (step_idx, _) in completed_steps.iter().rev() {
                    if let Some(rollback) = flow.modules[*step_idx].rollback {
                        execute_rollback(rollback, db).await?;
                    }
                }

                return Err(e);
            }
        }
    }

    Ok(())
}
```

**Benefits**:
- ✅ Graceful failure handling
- ✅ Resource cleanup
- ✅ Partial execution support

**Patterns Used**:
- Error handlers (global compensation)
- Per-step rollback (local compensation)
- Flow status tracking (audit trail)

---

### 1.5 Resource Pool Pattern

**Problem**: Database connections expensive to create

**Solution**: SQLx connection pooling

```rust
// Pattern: Shared connection pool
use sqlx::postgres::PgPoolOptions;

pub async fn create_db_pool(database_url: &str) -> Result<PgPool> {
    PgPoolOptions::new()
        .max_connections(20)  // 🔑 Limit connections
        .min_connections(5)   // Keep warm connections
        .acquire_timeout(Duration::from_secs(30))
        .idle_timeout(Duration::from_secs(600))
        .max_lifetime(Duration::from_secs(1800))
        .connect(database_url)
        .await?
}

// Usage: Pool shared via Axum Extension
let app = Router::new()
    .route("/api/jobs", post(create_job))
    .layer(Extension(db_pool));  // 🔑 Shared pool

async fn create_job(
    Extension(db): Extension<PgPool>,  // Get from pool
) -> Result<()> {
    // Automatic acquire/release
    sqlx::query!("INSERT INTO v2_job ...").execute(&db).await?;
    Ok(())
}
```

**Configuration Guidelines**:
- **API Servers**: `max_connections = 20` (per instance)
- **Workers**: `max_connections = 10` (less DB-intensive)
- **Max total** ≤ PostgreSQL `max_connections` (default 100)

---

### 1.6 Circuit Breaker Pattern

**Problem**: Failures cascade when external service is down

**Solution**: Circuit breaker untuk external calls

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use tokio::time::{Duration, Instant};

pub struct CircuitBreaker {
    failure_count: AtomicU64,
    last_failure: Arc<std::sync::Mutex<Option<Instant>>>,
    threshold: u64,
    timeout: Duration,
}

impl CircuitBreaker {
    pub fn new(threshold: u64, timeout: Duration) -> Self {
        Self {
            failure_count: AtomicU64::new(0),
            last_failure: Arc::new(std::sync::Mutex::new(None)),
            threshold,
            timeout,
        }
    }

    pub async fn call<F, T, E>(&self, f: F) -> Result<T, E>
    where
        F: FnOnce() -> Result<T, E>,
    {
        // Check if circuit is open
        if self.is_open() {
            return Err(/* CircuitOpen */);
        }

        // Execute
        match f() {
            Ok(result) => {
                // Reset on success
                self.failure_count.store(0, Ordering::SeqCst);
                Ok(result)
            }
            Err(e) => {
                // Increment failures
                self.failure_count.fetch_add(1, Ordering::SeqCst);
                *self.last_failure.lock().unwrap() = Some(Instant::now());
                Err(e)
            }
        }
    }

    fn is_open(&self) -> bool {
        let failures = self.failure_count.load(Ordering::SeqCst);
        if failures < self.threshold {
            return false;
        }

        // Check if timeout elapsed (half-open)
        if let Some(last) = *self.last_failure.lock().unwrap() {
            if last.elapsed() > self.timeout {
                self.failure_count.store(0, Ordering::SeqCst);
                return false;
            }
        }

        true  // Circuit is open
    }
}

// Usage
let breaker = CircuitBreaker::new(5, Duration::from_secs(60));

breaker.call(|| {
    call_external_api()
}).await?;
```

---

## 2. Critical Parts - Perlu Perhatian Khusus

### 2.1 ⚠️ CRITICAL: Worker Column Selection

**NEVER use `SELECT *` in worker-executed queries**

**Reason**: Workers running behind API server version will fail when new columns are added.

❌ **WRONG**:
```rust
let job = sqlx::query!("SELECT * FROM v2_job WHERE id = $1", job_id)
    .fetch_one(db)
    .await?;
```

✅ **CORRECT**:
```rust
let job = sqlx::query!(
    "SELECT id, workspace_id, script_path, script_hash,
            args, created_at, permissioned_as
     FROM v2_job
     WHERE id = $1",
    job_id
)
.fetch_one(db)
.await?;
```

**Impact of Violation**:
- 🔥 Workers crash on new column addition
- 🔥 Requires simultaneous worker update (no rolling deployment)
- 🔥 Production downtime

**Enforcement**:
- Code review checklist
- Automated linting (TODO: implement)

---

### 2.2 ⚠️ CRITICAL: Database Transactions

**All multi-step operations MUST use transactions**

❌ **WRONG** (Race Condition):
```rust
// Insert job
sqlx::query!("INSERT INTO v2_job ...").execute(db).await?;

// Insert into queue (SEPARATE transaction)
sqlx::query!("INSERT INTO v2_job_queue ...").execute(db).await?;

// 💥 If second insert fails, orphaned job!
```

✅ **CORRECT**:
```rust
let mut tx = db.begin().await?;

sqlx::query!("INSERT INTO v2_job ...").execute(&mut *tx).await?;
sqlx::query!("INSERT INTO v2_job_queue ...").execute(&mut *tx).await?;

tx.commit().await?;  // 🔑 Atomic commit
```

**Rules**:
1. **Always** use transactions for related writes
2. **Never** hold transactions across `await` points if possible
3. **Always** handle transaction rollback on error
4. **Use** `SERIALIZABLE` isolation for critical sections

---

### 2.3 ⚠️ CRITICAL: Secret Encryption

**Secrets MUST be encrypted at rest**

```rust
use aes_gcm::{Aes256Gcm, Key, Nonce};
use aes_gcm::aead::{Aead, NewAead};

pub fn encrypt_secret(plaintext: &str) -> Result<String> {
    // 🔑 Key MUST be from environment (not hardcoded)
    let key_bytes = std::env::var("ENCRYPTION_KEY")
        .expect("ENCRYPTION_KEY not set");
    let key = Key::from_slice(key_bytes.as_bytes());

    let cipher = Aes256Gcm::new(key);

    // Generate random nonce
    let nonce = Nonce::from_slice(&generate_random_bytes(12));

    // Encrypt
    let ciphertext = cipher
        .encrypt(nonce, plaintext.as_bytes())
        .map_err(|_| Error::EncryptionFailed)?;

    // Store nonce + ciphertext
    let mut result = nonce.to_vec();
    result.extend_from_slice(&ciphertext);

    Ok(base64::encode(&result))
}

pub fn decrypt_secret(encrypted: &str) -> Result<String> {
    let encrypted_bytes = base64::decode(encrypted)?;

    let key_bytes = std::env::var("ENCRYPTION_KEY")?;
    let key = Key::from_slice(key_bytes.as_bytes());
    let cipher = Aes256Gcm::new(key);

    // Extract nonce (first 12 bytes)
    let nonce = Nonce::from_slice(&encrypted_bytes[0..12]);
    let ciphertext = &encrypted_bytes[12..];

    // Decrypt
    let plaintext = cipher
        .decrypt(nonce, ciphertext)
        .map_err(|_| Error::DecryptionFailed)?;

    Ok(String::from_utf8(plaintext)?)
}
```

**Security Requirements**:
- ✅ Use AES-256-GCM (authenticated encryption)
- ✅ Random nonce per encryption
- ✅ Key rotation support (version prefix)
- ✅ Never log decrypted secrets
- ✅ Clear secrets from memory after use

**Logging Safety**:
```rust
// ❌ NEVER log secrets
tracing::info!("Using password: {}", password);  // 💥 SECRET LEAK!

// ✅ Redact in logs
tracing::info!("Using password: [REDACTED]");

// ✅ Use Debug impl that redacts
#[derive(Debug)]
struct Secret(String);

impl std::fmt::Debug for Secret {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "[REDACTED]")
    }
}
```

---

### 2.4 ⚠️ CRITICAL: NSJAIL Escapes

**Sandboxing is security-critical, misconfigurations lead to container escapes**

**Common Mistakes**:

❌ Mounting host filesystem read-write:
```bash
--bindmount /:/host:rw  # 💥 Full host access!
```

❌ Disabling user namespaces:
```bash
--disable_clone_newuser  # 💥 Runs as root!
```

❌ No resource limits:
```bash
# Missing: --rlimit_as, --time_limit, --rlimit_fsize
# 💥 Allows resource exhaustion attacks
```

✅ **Secure Configuration**:
```bash
nsjail \
  --mode ONCE \
  --chroot /tmp/job \
  --cwd /tmp/job \
  --user 1000 \
  --group 1000 \
  --rlimit_as soft \
  --rlimit_fsize soft \
  --rlimit_nofile soft \
  --time_limit 300 \
  --disable_proc \
  --bindmount /tmp/job:/tmp/job:rw \
  --bindmount /usr:/usr:ro \
  --bindmount /lib:/lib:ro \
  --env PATH=/usr/bin:/bin \
  -- /usr/bin/python3 main.py
```

**Security Checklist**:
- ✅ User namespace enabled
- ✅ Filesystem isolation (chroot)
- ✅ Read-only system directories
- ✅ Resource limits configured
- ✅ Network isolation (optional)
- ✅ No capabilities granted

---

### 2.5 ⚠️ CRITICAL: SQL Injection Prevention

**Always use parameterized queries, never string concatenation**

❌ **VULNERABLE**:
```rust
let query = format!(
    "SELECT * FROM users WHERE username = '{}'",
    username  // 💥 SQL injection!
);
sqlx::query(&query).fetch_all(db).await?;
```

✅ **SAFE**:
```rust
sqlx::query!(
    "SELECT * FROM users WHERE username = $1",
    username  // 🔑 Parameterized
)
.fetch_all(db)
.await?;
```

**SQLx Macro Safety**:
```rust
// ✅ Compile-time SQL verification
sqlx::query!("SELECT id, name FROM users WHERE id = $1", user_id)

// 💥 Compile error if:
// - Table doesn't exist
// - Column doesn't exist
// - Type mismatch
```

---

### 2.6 ⚠️ CRITICAL: Async Runtime Blocking

**Never block Tokio worker threads**

❌ **WRONG** (Blocks async runtime):
```rust
async fn process_file(path: &str) {
    // 💥 Synchronous I/O blocks thread!
    let content = std::fs::read_to_string(path).unwrap();
    process(content);
}
```

✅ **CORRECT**:
```rust
async fn process_file(path: &str) {
    // ✅ Async I/O
    let content = tokio::fs::read_to_string(path).await.unwrap();
    process(content);
}

// For CPU-intensive work
async fn compute_hash(data: &[u8]) {
    // ✅ Offload to thread pool
    let result = tokio::task::spawn_blocking(move || {
        use sha2::{Sha256, Digest};
        let mut hasher = Sha256::new();
        hasher.update(data);
        hasher.finalize()
    }).await.unwrap();
}
```

**Rules**:
- **Use** `tokio::fs` not `std::fs`
- **Use** `tokio::task::spawn_blocking` for CPU work
- **Never** `std::thread::sleep` (use `tokio::time::sleep`)
- **Never** `std::sync::Mutex` in async (use `tokio::sync::Mutex`)

---

## 3. Performance Optimization Patterns

### 3.1 Batch Database Operations

**Pattern**: Reduce round-trips by batching

❌ **SLOW** (N queries):
```rust
for user in users {
    sqlx::query!("INSERT INTO audit_log VALUES ($1, $2)", user.id, now())
        .execute(db)
        .await?;
}
```

✅ **FAST** (1 query):
```rust
let values: Vec<_> = users.iter()
    .map(|u| format!("('{}', now())", u.id))
    .collect();

sqlx::query(&format!(
    "INSERT INTO audit_log (user_id, timestamp) VALUES {}",
    values.join(", ")
))
.execute(db)
.await?;

// Or use UNNEST
sqlx::query!(
    "INSERT INTO audit_log (user_id, timestamp)
     SELECT unnest($1::text[]), now()",
    &user_ids
)
.execute(db)
.await?;
```

**Speedup**: 10-100x for large batches

---

### 3.2 Index Strategy

**Critical Indexes**:

```sql
-- Queue pulling (hot path)
CREATE INDEX queue_sort_v2
ON v2_job_queue (priority DESC NULLS LAST, scheduled_for, tag)
WHERE running = false;

-- Job history queries
CREATE INDEX ix_completed_job_workspace_id_started_at
ON v2_job_completed (workspace_id, started_at DESC);

-- Worker health monitoring
CREATE INDEX worker_ping_on_ping_at
ON worker_ping (ping_at);

-- Concurrency key lookups
CREATE INDEX concurrency_key_ended_at_idx
ON concurrency_key (key, ended_at DESC);
```

**Index Maintenance**:
```sql
-- Rebuild indexes (monthly)
REINDEX TABLE v2_job_queue;

-- Analyze for query planner
ANALYZE v2_job_queue;
```

---

### 3.3 Dependency Cache Warming

**Pattern**: Pre-populate caches during deployment

```bash
#!/bin/bash
# warmup-cache.sh

# Python common packages
python3 -m pip install --cache-dir /tmp/windmill/cache/uv \
  pandas numpy requests sqlalchemy boto3

# Deno common packages
deno cache --reload \
  npm:axios npm:lodash npm:date-fns

# Go common modules
cd /tmp/warmup && go get \
  github.com/aws/aws-sdk-go \
  gorm.io/gorm
```

**Docker Image**:
```dockerfile
# Pre-install common dependencies in image
RUN pip install pandas numpy sqlalchemy boto3
RUN deno cache https://deno.land/std/http/server.ts
```

---

## 4. Security Patterns

### 4.1 Permission Check Pattern

**Always check permissions before operations**

```rust
#[derive(Clone)]
pub struct Authed {
    pub username: String,
    pub email: String,
    pub is_admin: bool,
    pub groups: Vec<String>,
    pub folders: Vec<String>,
}

pub async fn require_owner_of_path(
    authed: &Authed,
    db: &DB,
    workspace_id: &str,
    path: &str,
) -> Result<()> {
    // 1. Admins can do anything
    if authed.is_admin {
        return Ok(());
    }

    // 2. Check folder ownership
    let folder = extract_folder_from_path(path);
    if authed.folders.contains(&folder) {
        return Ok(());
    }

    // 3. Check extra_perms
    let extra_perms = get_extra_perms(db, workspace_id, path).await?;
    if is_allowed_in_extra_perms(&extra_perms, authed) {
        return Ok(());
    }

    // 4. Deny
    Err(Error::PermissionDenied(path.to_string()))
}

// Use in endpoints
async fn delete_script(
    authed: ApiAuthed,
    path: String,
) -> Result<()> {
    // 🔑 Check first!
    require_owner_of_path(&authed.authed, &db, &workspace_id, &path).await?;

    // Then delete
    sqlx::query!("DELETE FROM script WHERE path = $1", path)
        .execute(db)
        .await?;

    Ok(())
}
```

---

### 4.2 Rate Limiting Pattern

```rust
use governor::{Quota, RateLimiter};

pub struct ApiRateLimiter {
    limiter: RateLimiter<
        governor::state::NotKeyed,
        governor::state::InMemoryState,
        governor::clock::DefaultClock
    >,
}

impl ApiRateLimiter {
    pub fn new(requests_per_second: u32) -> Self {
        let quota = Quota::per_second(
            std::num::NonZeroU32::new(requests_per_second).unwrap()
        );
        Self {
            limiter: RateLimiter::direct(quota),
        }
    }

    pub async fn check(&self) -> Result<()> {
        self.limiter.check()
            .map_err(|_| Error::RateLimitExceeded)?;
        Ok(())
    }
}

// Per-user rate limiting
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;

pub struct UserRateLimiter {
    limiters: Arc<RwLock<HashMap<String, ApiRateLimiter>>>,
}

impl UserRateLimiter {
    pub async fn check(&self, user_id: &str) -> Result<()> {
        let mut limiters = self.limiters.write().await;
        let limiter = limiters
            .entry(user_id.to_string())
            .or_insert_with(|| ApiRateLimiter::new(100));

        limiter.check().await
    }
}
```

---

## 5. Error Handling Patterns

### 5.1 Custom Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum Error {
    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),

    #[error("Not found: {0}")]
    NotFound(String),

    #[error("Permission denied: {0}")]
    PermissionDenied(String),

    #[error("Concurrency limit reached")]
    ConcurrencyLimitReached,

    #[error("Invalid input: {0}")]
    BadRequest(String),

    #[error("Internal error: {0}")]
    InternalError(String),
}

impl Error {
    pub fn status_code(&self) -> StatusCode {
        match self {
            Error::NotFound(_) => StatusCode::NOT_FOUND,
            Error::PermissionDenied(_) => StatusCode::FORBIDDEN,
            Error::BadRequest(_) => StatusCode::BAD_REQUEST,
            Error::ConcurrencyLimitReached => StatusCode::TOO_MANY_REQUESTS,
            _ => StatusCode::INTERNAL_SERVER_ERROR,
        }
    }
}

// Axum integration
impl IntoResponse for Error {
    fn into_response(self) -> Response {
        let status = self.status_code();
        let body = Json(json!({
            "error": self.to_string()
        }));

        (status, body).into_response()
    }
}
```

---

### 5.2 Retry Pattern

```rust
pub async fn retry_with_backoff<F, Fut, T, E>(
    mut f: F,
    max_attempts: u32,
    initial_delay: Duration,
) -> Result<T, E>
where
    F: FnMut() -> Fut,
    Fut: Future<Output = Result<T, E>>,
{
    let mut attempt = 0;
    let mut delay = initial_delay;

    loop {
        match f().await {
            Ok(result) => return Ok(result),
            Err(e) => {
                attempt += 1;
                if attempt >= max_attempts {
                    return Err(e);
                }

                tracing::warn!(
                    "Attempt {} failed, retrying in {:?}",
                    attempt,
                    delay
                );

                tokio::time::sleep(delay).await;

                // Exponential backoff
                delay *= 2;
            }
        }
    }
}

// Usage
let result = retry_with_backoff(
    || call_external_api(),
    3,
    Duration::from_secs(1)
).await?;
```

---

## 6. Testing Strategies

### 6.1 Unit Testing

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_cache_key_deterministic() {
        let deps1 = vec!["pandas==1.0".to_string(), "numpy==1.2".to_string()];
        let deps2 = vec!["numpy==1.2".to_string(), "pandas==1.0".to_string()];

        assert_eq!(cache_key(&deps1), cache_key(&deps2));
    }

    #[tokio::test]
    async fn test_job_creation() {
        let db = setup_test_db().await;

        let job_id = create_job(
            &db,
            "test_workspace",
            "f/test/script",
            json!({"arg": "value"})
        ).await.unwrap();

        let job = get_job(&db, job_id).await.unwrap();
        assert_eq!(job.workspace_id, "test_workspace");
    }
}
```

### 6.2 Integration Testing

```bash
#!/bin/bash
# integration-test.sh

# Start test environment
docker-compose -f docker-compose.test.yml up -d

# Wait for services
sleep 10

# Run tests
cargo test --test integration_tests

# Cleanup
docker-compose -f docker-compose.test.yml down
```

---

## 7. Migration & Backwards Compatibility

### 7.1 Database Migration Pattern

```sql
-- migrations/20250122_add_timeout_column.sql

-- Add column with default (backwards compatible)
ALTER TABLE script
ADD COLUMN timeout INTEGER DEFAULT 300;

-- Backfill existing rows (if needed)
UPDATE script SET timeout = 300 WHERE timeout IS NULL;

-- ⚠️ CRITICAL: Deploy order
-- 1. Run migration
-- 2. Deploy API servers (can handle NULL or value)
-- 3. Deploy workers (uses new column)
```

**Rules**:
1. **Never** remove columns in same release as code change
2. **Always** add columns as nullable first
3. **Use** feature flags for breaking changes
4. **Test** with mixed versions running

---

### 7.2 API Versioning

```rust
// Support both old and new API
#[derive(Deserialize)]
struct RunJobRequest {
    path: Option<String>,  // Old field
    script_path: Option<String>,  // New field
    #[serde(flatten)]
    args: HashMap<String, Value>,
}

async fn run_job(Json(req): Json<RunJobRequest>) -> Result<Uuid> {
    // Support both fields
    let script_path = req.script_path
        .or(req.path)
        .ok_or(Error::BadRequest("Missing script_path"))?;

    // ...
}
```

---

## 8. Best Practices

### 8.1 Code Organization

```
windmill-api/src/
├── main.rs              # Entry point
├── lib.rs               # Route setup
├── db.rs                # Database utilities
├── error.rs             # Error types
├── middleware/          # Middleware
│   ├── auth.rs
│   └── logging.rs
├── handlers/            # Request handlers
│   ├── jobs.rs
│   ├── scripts.rs
│   └── flows.rs
└── models/              # Data models
    ├── job.rs
    └── script.rs
```

### 8.2 Logging Best Practices

```rust
// ✅ Structured logging
tracing::info!(
    job_id = %job.id,
    workspace = %job.workspace_id,
    duration_ms = job.duration_ms,
    "Job completed successfully"
);

// ✅ Different levels
tracing::debug!("Cache hit for {}", cache_key);
tracing::warn!("Retry attempt {}/{}", attempt, max_attempts);
tracing::error!(error = %e, "Failed to execute job");

// ❌ Don't log secrets
tracing::info!("API key: {}", api_key);  // 💥
```

### 8.3 Documentation

```rust
/// Creates a new job and adds it to the queue.
///
/// # Arguments
///
/// * `db` - Database connection pool
/// * `workspace_id` - Workspace identifier
/// * `script_path` - Path to script (e.g., "f/folder/script")
/// * `args` - Job arguments as JSON
///
/// # Returns
///
/// UUID of the created job
///
/// # Errors
///
/// Returns `Error::NotFound` if script doesn't exist
/// Returns `Error::PermissionDenied` if user lacks permissions
/// Returns `Error::ConcurrencyLimitReached` if limit exceeded
///
/// # Example
///
/// ```
/// let job_id = create_job(
///     &db,
///     "my_workspace",
///     "f/data/etl_script",
///     json!({"date": "2024-01-01"})
/// ).await?;
/// ```
pub async fn create_job(
    db: &DB,
    workspace_id: &str,
    script_path: &str,
    args: Value,
) -> Result<Uuid> {
    // ...
}
```

---

## Kesimpulan

Dokumentasi ini mencakup:

### Design Patterns
1. **Pull-based Queue**: Horizontal scaling dengan PostgreSQL
2. **Content-Addressable Cache**: Deterministic dependency caching
3. **Optimistic Locking**: Concurrent edit prevention
4. **Saga Pattern**: Workflow compensation
5. **Resource Pool**: Connection management
6. **Circuit Breaker**: Failure isolation

### Critical Parts (MUST KNOW)
1. ⚠️ **Worker Column Selection**: Never `SELECT *`
2. ⚠️ **Database Transactions**: Always atomic
3. ⚠️ **Secret Encryption**: AES-256-GCM mandatory
4. ⚠️ **NSJAIL Security**: Proper sandboxing
5. ⚠️ **SQL Injection**: Parameterized queries only
6. ⚠️ **Async Runtime**: Never block Tokio threads

### Performance Patterns
- Batch operations
- Strategic indexing
- Cache warming

### Security Patterns
- Permission checks
- Rate limiting
- Error handling

### Best Practices
- Code organization
- Logging standards
- Documentation requirements

**Engineers working on Windmill MUST understand these patterns and critical parts to avoid production incidents.**
