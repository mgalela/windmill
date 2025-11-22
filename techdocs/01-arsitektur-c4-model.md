# Arsitektur Windmill - C4 Model

> **Dokumentasi Teknis**
> Windmill Developer Platform - Arsitektur Sistem menggunakan C4 Model
> Versi: 1.0
> Tanggal: 2025-01-22

## Daftar Isi

1. [Level 1: Context Diagram](#level-1-context-diagram)
2. [Level 2: Container Diagram](#level-2-container-diagram)
3. [Level 3: Component Diagram](#level-3-component-diagram)
4. [Level 4: Code Diagram](#level-4-code-diagram)
5. [Deployment Architecture](#deployment-architecture)

---

## Level 1: Context Diagram

### Gambaran Sistem

Windmill adalah platform developer open-source untuk membangun internal tools, workflows, API integrations, dan user interfaces. Sistem ini berinteraksi dengan berbagai aktor dan sistem eksternal.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CONTEXT DIAGRAM                                │
└─────────────────────────────────────────────────────────────────────────┘

                        ┌──────────────────┐
                        │   Developers     │
                        │  (Script Authors)│
                        └────────┬─────────┘
                                 │
                    ┌────────────┼────────────┐
                    │            │            │
                    ▼            ▼            ▼
            ┌───────────┐ ┌──────────┐ ┌──────────┐
            │ Web UI    │ │ VS Code  │ │   CLI    │
            │           │ │ Extension│ │   Tool   │
            └─────┬─────┘ └────┬─────┘ └────┬─────┘
                  │            │            │
                  └────────────┼────────────┘
                               │
                               ▼
        ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
        ┃                                               ┃
        ┃         WINDMILL PLATFORM                     ┃
        ┃                                               ┃
        ┃  • Script Execution Engine                   ┃
        ┃  • Workflow Orchestration                    ┃
        ┃  • API Gateway                                ┃
        ┃  • Resource Management                        ┃
        ┃  • Job Scheduling                             ┃
        ┃                                               ┃
        ┗━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
┌──────────────┐ ┌────────────┐ ┌─────────────┐
│   Git        │ │  External  │ │   Object    │
│ Repositories │ │    APIs    │ │  Storage    │
│              │ │            │ │   (S3)      │
└──────────────┘ └────────────┘ └─────────────┘

        ┌───────────────────────────────────┐
        │                                   │
        ▼                                   ▼
┌─────────────────┐              ┌──────────────────┐
│  Event Sources  │              │   Databases      │
│  • Webhooks     │              │  • PostgreSQL    │
│  • Kafka        │              │  • MySQL         │
│  • SQS          │              │  • Snowflake     │
│  • Pub/Sub      │              │  • BigQuery      │
│  • MQTT         │              │  • Oracle        │
│  • NATS         │              │  • DuckDB        │
└─────────────────┘              └──────────────────┘

        ▼
┌─────────────────┐
│  End Users      │
│  (App Users)    │
└─────────────────┘
```

### Aktor dan Sistem Eksternal

#### 1. **Developers (Primary Users)**
- **Peran**: Membuat dan mengelola scripts, flows, dan aplikasi
- **Interaksi**:
  - Menulis kode dalam berbagai bahasa (Python, TypeScript, Go, etc.)
  - Membuat workflow orchestration
  - Mengkonfigurasi triggers dan schedules
  - Mengelola resources dan secrets

#### 2. **End Users**
- **Peran**: Menggunakan aplikasi yang dibangun di Windmill
- **Interaksi**:
  - Mengakses aplikasi melalui custom URLs
  - Menjalankan scripts melalui UI yang auto-generated
  - Melihat hasil eksekusi dan logs

#### 3. **Git Repositories (GitHub, GitLab)**
- **Integrasi**: Two-way sync
- **Fungsi**:
  - Menyimpan scripts dan flows sebagai kode
  - Version control
  - Collaborative development
  - Webhook-driven updates

#### 4. **External APIs**
- **Contoh**: REST APIs, GraphQL endpoints
- **Fungsi**:
  - Data sources untuk scripts
  - Integration targets
  - Service composition

#### 5. **Event Sources**
- **Kafka**: Message streaming
- **AWS SQS**: Queue processing
- **GCP Pub/Sub**: Event-driven workflows
- **MQTT**: IoT device events
- **NATS**: Microservice messaging
- **Webhooks**: HTTP callbacks
- **Email**: Email-triggered workflows

#### 6. **Databases**
- **Windmill Database (PostgreSQL)**: Primary data store
- **External Databases**:
  - PostgreSQL, MySQL, MS SQL Server
  - Snowflake, BigQuery
  - Oracle, DuckDB
  - Digunakan sebagai data sources atau targets

#### 7. **Object Storage (S3)**
- **Fungsi**:
  - Large result storage
  - Log archival
  - Parquet exports
  - File uploads/downloads

---

## Level 2: Container Diagram

### Komponen Utama Platform

```
┌──────────────────────────────────────────────────────────────────────┐
│                       CONTAINER DIAGRAM                              │
└──────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │   Developers    │
                    └────────┬────────┘
                             │ HTTPS
                             ▼
                    ┌─────────────────┐
                    │  Load Balancer  │
                    │    (Caddy)      │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Frontend    │    │  Frontend    │    │  Frontend    │
│  Web App     │    │  Web App     │    │  Web App     │
│  (Svelte 5)  │    │  (Svelte 5)  │    │  (Svelte 5)  │
│              │    │              │    │              │
│ Port: 3000   │    │ Port: 3000   │    │ Port: 3000   │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │ HTTP/REST + WS
                           ▼
┌──────────────────────────────────────────────────────────┐
│            API Server (Rust/Axum)                        │
│                                                          │
│  • RESTful API (OpenAPI spec)                          │
│  • Authentication/Authorization                         │
│  • Job Queue Management                                 │
│  • Resource Management                                  │
│  • Trigger Management                                   │
│  • WebSocket for real-time updates                     │
│                                                          │
│  Ports: 8000 (HTTP), 8001 (Metrics)                    │
└────┬──────────────────────┬──────────────────────┬──────┘
     │                      │                      │
     ▼                      ▼                      ▼
┌─────────────┐    ┌─────────────┐    ┌──────────────────┐
│  Worker     │    │  Worker     │    │  Worker          │
│  (Default)  │    │  (Native)   │    │  (Custom Group)  │
│             │    │             │    │                  │
│  Rust       │    │  Bun/Deno   │    │  Rust + Custom   │
│  Multi-lang │    │  Native TS  │    │  Tags            │
│  Executor   │    │  Executor   │    │  (GPU, Reports)  │
│             │    │             │    │                  │
│  Replicas:  │    │  Workers:   │    │  Replicas: N     │
│  3          │    │  8          │    │                  │
└─────┬───────┘    └─────┬───────┘    └────────┬─────────┘
      │                  │                     │
      └──────────────────┼─────────────────────┘
                         │
                         ▼
         ┌───────────────────────────────┐
         │   Queue System (PostgreSQL)   │
         │                               │
         │  • v2_job                     │
         │  • v2_job_queue               │
         │  • v2_job_completed           │
         │  • Job prioritization         │
         │  • Concurrency management     │
         └───────┬───────────────────────┘
                 │
                 ▼
    ┌────────────────────────────────────┐
    │    Database (PostgreSQL 16)        │
    │                                    │
    │  • Scripts & Flows                 │
    │  • Resources & Variables           │
    │  • Users & Permissions             │
    │  • Schedules                       │
    │  • Audit Logs                      │
    │  • Metrics                         │
    │                                    │
    │  Port: 5432                        │
    └────────────────────────────────────┘

         ┌────────────────────┐
         │  Indexer (EE)      │
         │  (Tantivy)         │
         │                    │
         │  • Full-text search│
         │  • Code indexing   │
         └────────────────────┘

         ┌────────────────────┐
         │  LSP Server        │
         │  (Language Server) │
         │                    │
         │  • Code completion │
         │  • Type checking   │
         │  Port: 3001        │
         └────────────────────┘

         ┌────────────────────┐
         │  Multiplayer (EE)  │
         │  (Collaboration)   │
         │                    │
         │  • Real-time edit  │
         │  • Cursor tracking │
         │  Port: 3002        │
         └────────────────────┘
```

### Deskripsi Container

#### 1. **Frontend Web App (Svelte 5)**
- **Teknologi**: SvelteKit 2, Svelte 5 Runes
- **Port**: 3000
- **Tanggung Jawab**:
  - Single Page Application (SPA)
  - Script/Flow/App Editor (Monaco Editor)
  - Job execution monitoring
  - Resource management UI
  - User management
- **Komunikasi**:
  - REST API ke API Server
  - WebSocket untuk real-time updates
  - Auto-generated API client dari OpenAPI spec

#### 2. **API Server (Rust/Axum)**
- **Teknologi**: Rust, Axum framework, SQLx
- **Port**: 8000 (HTTP), 8001 (Metrics)
- **Crates**:
  - `windmill-api`: Core API
  - `windmill-queue`: Queue management
  - `windmill-common`: Shared utilities
- **Tanggung Jawab**:
  - RESTful API endpoints (20,000+ lines OpenAPI spec)
  - Authentication (JWT, OAuth2, SAML)
  - Authorization (RBAC dengan folders/groups)
  - Job creation dan queue management
  - Trigger coordination
  - WebSocket server untuk logs/updates
- **Komunikasi**:
  - PostgreSQL untuk semua state
  - HTTP ke external systems
  - WebSocket ke clients

#### 3. **Worker System**
- **Teknologi**: Rust multi-language executors
- **Tipe Workers**:

  a. **Default Workers**
  - Menjalankan semua bahasa (Python, Go, Bash, etc.)
  - Sandboxed dengan NSJAIL
  - Replicas: 3 (default)

  b. **Native Workers**
  - Menjalankan TypeScript/JavaScript native (Bun/Deno)
  - Tidak di-sandbox (faster)
  - Workers: 8 concurrent

  c. **Custom Group Workers**
  - Tagged workers (GPU, reports, etc.)
  - Dedicated resources
  - Configurable per deployment

- **Tanggung Jawab**:
  - Pull jobs dari queue
  - Execute scripts dalam sandboxed environment
  - Dependency installation (cached)
  - Log streaming
  - Result reporting
  - Metric collection

- **Language Executors**:
  ```
  • Python (3.10, 3.11, 3.12, 3.13)
  • TypeScript/JavaScript (Deno, Bun)
  • Go
  • Bash
  • PowerShell
  • Rust
  • PHP
  • C#
  • Java
  • Ruby
  • Nushell
  • Ansible
  • SQL (PostgreSQL, MySQL, MS SQL, Snowflake, BigQuery, Oracle, DuckDB)
  • GraphQL
  • AI Agents
  ```

#### 4. **Database (PostgreSQL 16)**
- **Port**: 5432
- **Schema**: 60+ tables
- **Tanggung Jawab**:
  - Script/Flow/App storage
  - Job queue (v2_job, v2_job_queue, v2_job_completed)
  - Resource/Variable storage (encrypted secrets)
  - User/Permission management
  - Audit logs
  - Metrics dan healthchecks
  - Schedule definitions
  - Trigger configurations

#### 5. **Indexer (Enterprise)**
- **Teknologi**: Rust + Tantivy (Lucene-like)
- **Tanggung Jawab**:
  - Full-text search indexing
  - Code search
  - Fuzzy matching
  - Search API

#### 6. **LSP Server**
- **Port**: 3001
- **Tanggung Jawab**:
  - Language Server Protocol
  - Code completion
  - Type checking
  - Linting
  - Documentation hints

#### 7. **Multiplayer Server (Enterprise)**
- **Port**: 3002
- **Tanggung Jawab**:
  - Real-time collaborative editing
  - Cursor position tracking
  - Conflict resolution
  - Presence awareness

#### 8. **Load Balancer (Caddy)**
- **Teknologi**: Caddy 2
- **Tanggung Jawab**:
  - Reverse proxy
  - TLS termination
  - Static file serving
  - Request routing
  - Rate limiting

---

## Level 3: Component Diagram

### API Server Components

```
┌─────────────────────────────────────────────────────────────────┐
│                  API SERVER (Rust/Axum)                         │
└─────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────┐
│  HTTP Layer (Axum Router)                                         │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Auth         │  │ Middleware   │  │ CORS         │           │
│  │ Middleware   │  │ (Logging)    │  │ Handler      │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  API Route Handlers (src/)                                        │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  scripts.rs - Script Management                            │  │
│  │  • create_script()                                         │  │
│  │  • update_script()                                         │  │
│  │  • get_script_by_path()                                    │  │
│  │  • get_script_by_hash()                                    │  │
│  │  • archive_script()                                        │  │
│  │  • get_hub_script()                                        │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  flows.rs - Workflow Management                            │  │
│  │  • create_flow()                                           │  │
│  │  • update_flow()                                           │  │
│  │  • get_flow_by_path()                                      │  │
│  │  • archive_flow()                                          │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  jobs.rs - Job Execution                                   │  │
│  │  • run_job()                                               │  │
│  │  • run_flow_by_path()                                      │  │
│  │  • run_wait_result()                                       │  │
│  │  • cancel_job()                                            │  │
│  │  • get_job()                                               │  │
│  │  • list_jobs()                                             │  │
│  │  • get_job_updates() [WebSocket]                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  resources.rs - Resource Management                        │  │
│  │  • create_resource()                                       │  │
│  │  • update_resource()                                       │  │
│  │  • get_resource()                                          │  │
│  │  • delete_resource()                                       │  │
│  │  • create_resource_type()                                  │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  variables.rs - Variable/Secret Storage                    │  │
│  │  • create_variable()                                       │  │
│  │  • update_variable()                                       │  │
│  │  • get_variable()                                          │  │
│  │  • encrypt_value()                                         │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  schedules.rs - Cron Scheduling                            │  │
│  │  • create_schedule()                                       │  │
│  │  • update_schedule()                                       │  │
│  │  • set_enabled()                                           │  │
│  │  • check_schedules() [background task]                     │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  users.rs - User Management                                │  │
│  │  • create_user()                                           │  │
│  │  • update_user()                                           │  │
│  │  • delete_user()                                           │  │
│  │  • list_workspace_users()                                  │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  apps.rs - Application Management                          │  │
│  │  • create_app()                                            │  │
│  │  • update_app()                                            │  │
│  │  • get_app()                                               │  │
│  │  • get_public_app() [no auth]                              │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  triggers/* - Event Trigger Management                     │  │
│  │  • http/       - HTTP endpoint triggers                    │  │
│  │  • kafka/      - Kafka consumer triggers                   │  │
│  │  • websocket/  - WebSocket triggers                        │  │
│  │  • postgres/   - PostgreSQL CDC triggers                   │  │
│  │  • sqs/        - AWS SQS triggers                          │  │
│  │  • gcp/        - GCP Pub/Sub triggers                      │  │
│  │  • mqtt/       - MQTT triggers                             │  │
│  │  • nats/       - NATS triggers                             │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  Business Logic Layer (windmill-common)                           │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Script       │  │ Flow Status  │  │ Job Queue    │           │
│  │ Parser       │  │ Manager      │  │ Manager      │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Permission   │  │ Error        │  │ Cache        │           │
│  │ Checker      │  │ Handler      │  │ Manager      │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  Data Access Layer (SQLx)                                         │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Database Queries (Prepared Statements)                    │  │
│  │  • Connection pooling                                      │  │
│  │  • Transaction management                                  │  │
│  │  • Row mapping (#[derive(FromRow)])                        │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
                      ┌──────────────┐
                      │ PostgreSQL   │
                      └──────────────┘
```

### Worker Components

```
┌─────────────────────────────────────────────────────────────────┐
│                  WORKER (Rust Multi-Executor)                   │
└─────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────┐
│  Main Worker Loop (worker.rs)                                     │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  async fn main_loop() {                                           │
│    loop {                                                         │
│      1. Pull job dari queue (make_pull_query)                     │
│      2. Validate permissions                                      │
│      3. Route ke language executor                                │
│      4. Monitor execution                                         │
│      5. Process result                                            │
│      6. Update job status                                         │
│    }                                                              │
│  }                                                                │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  Language Executors                                               │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  python_executor.rs                                        │  │
│  │  • Setup virtualenv                                        │  │
│  │  • Install dependencies (UV/pip)                           │  │
│  │  • Execute via NSJAIL                                      │  │
│  │  • Parse result from result.json                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  deno_executor.rs / bun_executor.rs                        │  │
│  │  • Resolve imports                                         │  │
│  │  • Install npm packages                                    │  │
│  │  • Execute via Deno/Bun runtime                            │  │
│  │  • Stream stdout/stderr                                    │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  go_executor.rs                                            │  │
│  │  • Generate main.go wrapper                                │  │
│  │  • go mod download                                         │  │
│  │  • go build + execute                                      │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  bash_executor.rs                                          │  │
│  │  • Write script to file                                    │  │
│  │  • Execute via /bin/bash                                   │  │
│  │  • Capture exit code                                       │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  SQL Executors (pg, mysql, snowflake, bigquery, etc.)     │  │
│  │  • Parse SQL from script                                   │  │
│  │  • Connect to resource database                            │  │
│  │  • Execute query                                           │  │
│  │  • Return rows as JSON                                     │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Other Executors (Rust, PHP, C#, Java, etc.)              │  │
│  │  • Language-specific build/run                             │  │
│  │  • Dependency management                                   │  │
│  │  • Sandboxed execution                                     │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  Workflow Engine (worker_flow.rs)                                 │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  • Execute flow modules sequentially                              │
│  • Handle branches (if/else)                                      │
│  • Handle loops (for-each)                                        │
│  • Error handlers                                                 │
│  • Retry logic                                                    │
│  • Update flow_status                                             │
│  • Suspend/resume support                                         │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  Sandboxing (NSJAIL)                                              │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  • PID namespace isolation                                        │
│  • Filesystem isolation (/tmp/windmill/<job_id>)                  │
│  • Network restrictions                                           │
│  • Memory limits                                                  │
│  • CPU limits                                                     │
│  • User namespace (uid/gid mapping)                               │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  Dependency Cache                                                 │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  /tmp/windmill/cache/                                             │
│  ├── python_3_11/<hash>/     # Virtualenvs                        │
│  ├── deno/<hash>/            # node_modules                       │
│  ├── go/<hash>/              # go modules                         │
│  └── ...                                                          │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

### Frontend Components

```
┌─────────────────────────────────────────────────────────────────┐
│              FRONTEND (SvelteKit + Svelte 5)                    │
└─────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────┐
│  Routes (SvelteKit File-based Routing)                            │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  routes/(root)/(logged)/                                          │
│  ├── apps/                  - App builder/editor                  │
│  ├── scripts/               - Script editor                       │
│  ├── flows/                 - Flow builder                        │
│  ├── resources/             - Resource management                 │
│  ├── schedules/             - Schedule management                 │
│  ├── runs/                  - Job execution history               │
│  ├── variables/             - Variable/secret management          │
│  └── ...                                                          │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  Components Library (lib/components/)                             │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  scriptEditor/                                             │  │
│  │  • ScriptEditor.svelte - Monaco wrapper                    │  │
│  │  • ScriptSchema.svelte - Schema form                       │  │
│  │  • ScriptBuilder.svelte - Main editor                      │  │
│  │  • LSPIntegration.svelte                                   │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  flows/                                                    │  │
│  │  • FlowBuilder.svelte - Visual flow editor                 │  │
│  │  • FlowGraph.svelte - XYFlow integration                   │  │
│  │  • FlowModule.svelte - Module configuration                │  │
│  │  • FlowPreview.svelte - Test flow                          │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  apps/editor/                                              │  │
│  │  • AppEditor.svelte - Grid-based editor                    │  │
│  │  • ComponentLibrary.svelte - Available components          │  │
│  │  • AppPreview.svelte - Live preview                        │  │
│  │  • ComponentConfig.svelte - Component settings             │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  jobs/                                                     │  │
│  │  • JobRuns.svelte - Job list                               │  │
│  │  • JobLogs.svelte - Live log viewer                        │  │
│  │  • JobArgs.svelte - Job input display                      │  │
│  │  • JobResult.svelte - Result visualization                 │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  schema/                                                   │  │
│  │  • SchemaForm.svelte - Auto-gen forms                      │  │
│  │  • ArgInput.svelte - Type-specific inputs                  │  │
│  │  • ResourcePicker.svelte                                   │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  common/ (Reusable UI)                                     │  │
│  │  • Button, Drawer, Modal, Tabs, Alert, Badge, etc.        │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  State Management                                                 │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Global Stores (stores.ts)                                 │  │
│  │  • userStore: writable<User>()                             │  │
│  │  • workspaceStore: writable<Workspace>()                   │  │
│  │  • oauthStore: writable<OAuthTokens>()                     │  │
│  │  • usageStore: writable<Usage>()                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Component State (Svelte 5 Runes)                          │  │
│  │  • let count = $state(0)                                   │  │
│  │  • const doubled = $derived(count * 2)                     │  │
│  │  • $effect(() => { ... })                                  │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
                              ▼
┌───────────────────────────────────────────────────────────────────┐
│  API Services (lib/gen/ - Auto-generated from OpenAPI)            │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  • ScriptService.getScript({ workspace, hash })                   │
│  • JobService.runJobById({ workspace, id, requestBody })          │
│  • FlowService.getFlowByPath({ workspace, path })                 │
│  • ResourceService.getResource({ workspace, path })               │
│  • VariableService.getVariable({ workspace, path })               │
│  • ...                                                            │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

## Level 4: Code Diagram

### Script Execution Flow (Kode Detail)

```rust
// ============================================================================
// LEVEL 4: CODE - Script Execution Detail
// ============================================================================

// 1. API Endpoint receives request
// File: backend/windmill-api/src/jobs.rs

#[derive(Deserialize)]
struct RunJobByPath {
    path: String,
    args: Option<serde_json::Value>,
}

async fn run_job_by_path(
    Extension(db): Extension<DB>,
    Path((w_id, path)): Path<(String, String)>,
    authed: ApiAuthed,
    Json(payload): Json<RunJobByPath>,
) -> JsonResult<Uuid> {
    // a. Validate permissions
    let (script, script_path) = get_script_by_path(&db, &w_id, &path).await?;
    require_owner_of_path(&authed, &script_path)?;

    // b. Create job
    let job_id = Uuid::new_v4();
    let tx = db.begin().await?;

    // c. Insert into v2_job table
    sqlx::query!(
        "INSERT INTO v2_job
         (id, workspace_id, created_by, script_path, script_hash, args, ...)
         VALUES ($1, $2, $3, $4, $5, $6, ...)",
        job_id, w_id, authed.username, script_path, script.hash, payload.args
    )
    .execute(&tx).await?;

    // d. Insert into queue
    sqlx::query!(
        "INSERT INTO v2_job_queue
         (id, workspace_id, scheduled_for, running, priority)
         VALUES ($1, $2, now(), false, $3)",
        job_id, w_id, priority
    )
    .execute(&tx).await?;

    tx.commit().await?;

    Ok(Json(job_id))
}

// ============================================================================
// 2. Worker pulls job from queue
// File: backend/windmill-worker/src/worker.rs

async fn pull_job(
    db: &DB,
    worker_name: &str,
    worker_group: &str,
    custom_tags: &[String],
) -> Result<Option<QueuedJob>> {
    // Query prioritized, unassigned jobs
    let job_option = sqlx::query_as::<_, QueuedJob>(
        "UPDATE v2_job_queue
         SET running = true,
             started_at = now(),
             worker = $1
         WHERE id = (
           SELECT id FROM v2_job_queue
           WHERE running = false
             AND scheduled_for <= now()
             AND (tag IS NULL OR tag = ANY($2))
             AND (suspend = 0 OR suspend_until < now())
           ORDER BY priority DESC NULLS LAST, scheduled_for ASC
           LIMIT 1
           FOR UPDATE SKIP LOCKED
         )
         RETURNING *"
    )
    .bind(worker_name)
    .bind(custom_tags)
    .fetch_optional(db)
    .await?;

    Ok(job_option)
}

// ============================================================================
// 3. Route to language executor
// File: backend/windmill-worker/src/worker.rs

async fn handle_queued_job(
    job: QueuedJob,
    db: &DB,
    worker_dir: &str,
) -> Result<JobResult> {
    // a. Get job details
    let job_details = get_job_details(db, &job.id).await?;

    // b. Create job directory
    let job_dir = format!("{}/{}", worker_dir, job.id);
    std::fs::create_dir_all(&job_dir)?;

    // c. Write args to file
    let inner_content = serde_json::to_string_pretty(&job_details.args)?;
    std::fs::write(format!("{}/inner.json", job_dir), inner_content)?;

    // d. Route to executor based on language
    let result = match job_details.language {
        ScriptLang::Python3 => {
            python_executor::execute_python(
                &job, &job_details, db, &job_dir
            ).await?
        }
        ScriptLang::Deno => {
            deno_executor::execute_deno(
                &job, &job_details, db, &job_dir
            ).await?
        }
        ScriptLang::Go => {
            go_executor::execute_go(
                &job, &job_details, db, &job_dir
            ).await?
        }
        // ... other languages
        _ => return Err(Error::UnsupportedLanguage(job_details.language))
    };

    Ok(result)
}

// ============================================================================
// 4. Python Executor (contoh)
// File: backend/windmill-worker/src/python_executor.rs

pub async fn execute_python(
    job: &QueuedJob,
    job_details: &JobDetails,
    db: &DB,
    job_dir: &str,
) -> Result<JobResult> {
    // a. Write script to main.py
    std::fs::write(
        format!("{}/main.py", job_dir),
        &job_details.content
    )?;

    // b. Parse dependencies from script
    let requirements = parse_python_requirements(&job_details.content)?;

    // c. Setup virtualenv (atau gunakan cache)
    let venv_dir = setup_python_venv(
        &requirements,
        &job_details.script_hash,
        job_dir
    ).await?;

    // d. Execute via NSJAIL
    let nsjail_cmd = NsjailCommand::new()
        .env("PATH", format!("{}/bin:$PATH", venv_dir))
        .working_dir(job_dir)
        .chroot(job_dir)
        .exec_file("/usr/bin/python3")
        .arg("main.py")
        .memory_limit(job_details.memory_limit_mb)
        .timeout(job_details.timeout_secs);

    let mut child = nsjail_cmd.spawn()?;

    // e. Stream logs
    let stdout = child.stdout.take().unwrap();
    let log_handle = tokio::spawn(async move {
        stream_logs_to_db(db, job.id, stdout).await
    });

    // f. Wait for completion
    let status = child.wait().await?;
    log_handle.await??;

    // g. Read result
    let result_json = std::fs::read_to_string(
        format!("{}/result.json", job_dir)
    )?;
    let result: serde_json::Value = serde_json::from_str(&result_json)?;

    Ok(JobResult {
        success: status.success(),
        result: Some(result),
        exit_code: status.code(),
    })
}

// ============================================================================
// 5. Dependency Cache Setup
// File: backend/windmill-worker/src/python_executor.rs

async fn setup_python_venv(
    requirements: &[String],
    script_hash: i64,
    job_dir: &str,
) -> Result<String> {
    let cache_dir = format!(
        "/tmp/windmill/cache/python_3_11/{}",
        script_hash
    );

    // Check if cached venv exists
    if Path::new(&cache_dir).exists() {
        tracing::info!("Using cached virtualenv: {}", cache_dir);
        return Ok(cache_dir);
    }

    // Create new venv
    std::fs::create_dir_all(&cache_dir)?;

    // Use UV for faster installation
    Command::new("uv")
        .args(&["venv", &cache_dir])
        .status()
        .await?;

    // Install dependencies
    if !requirements.is_empty() {
        let mut uv_install = Command::new("uv");
        uv_install
            .arg("pip")
            .arg("install")
            .args(requirements)
            .env("VIRTUAL_ENV", &cache_dir);

        let status = uv_install.status().await?;
        if !status.success() {
            return Err(Error::DependencyInstallFailed);
        }
    }

    Ok(cache_dir)
}

// ============================================================================
// 6. Process Result
// File: backend/windmill-worker/src/worker.rs

async fn process_job_result(
    job: &QueuedJob,
    result: JobResult,
    db: &DB,
) -> Result<()> {
    let tx = db.begin().await?;

    // a. Insert into completed table
    sqlx::query!(
        "INSERT INTO v2_job_completed
         (id, workspace_id, duration_ms, result, status, completed_at, memory_peak)
         SELECT id, workspace_id,
                EXTRACT(EPOCH FROM (now() - started_at)) * 1000,
                $1, $2, now(), $3
         FROM v2_job_queue
         WHERE id = $4",
        result.result,
        if result.success { JobStatus::Success } else { JobStatus::Failure },
        result.memory_peak_mb,
        job.id
    )
    .execute(&tx).await?;

    // b. Remove from queue
    sqlx::query!("DELETE FROM v2_job_queue WHERE id = $1", job.id)
        .execute(&tx).await?;

    tx.commit().await?;

    Ok(())
}
```

### Frontend Component Example (Svelte 5)

```svelte
<!-- ====================================================================== -->
<!-- LEVEL 4: CODE - Frontend Component Example -->
<!-- File: frontend/src/routes/(root)/(logged)/runs/[...path]/+page.svelte -->
<!-- ====================================================================== -->

<script lang="ts">
  import { JobService } from '$lib/gen'
  import { workspaceStore } from '$lib/stores'
  import JobLogs from '$lib/components/jobs/JobLogs.svelte'
  import JobResult from '$lib/components/jobs/JobResult.svelte'

  // Svelte 5 Runes for reactive state
  let jobId = $state<string>('')
  let job = $state<Job | null>(null)
  let loading = $state(true)
  let error = $state<string | null>(null)

  // Derived state
  const isCompleted = $derived(
    job?.status === 'success' || job?.status === 'failure'
  )

  // Fetch job on mount
  $effect(() => {
    loadJob()
  })

  async function loadJob() {
    try {
      loading = true
      const workspace = $workspaceStore?.id
      if (!workspace) throw new Error('No workspace')

      job = await JobService.getJob({
        workspace,
        id: jobId
      })
    } catch (e) {
      error = e.message
    } finally {
      loading = false
    }
  }

  async function cancelJob() {
    if (!job) return
    await JobService.cancelJob({
      workspace: $workspaceStore.id,
      id: job.id,
      requestBody: { reason: 'User cancelled' }
    })
    await loadJob()
  }
</script>

{#if loading}
  <div>Loading...</div>
{:else if error}
  <div class="error">{error}</div>
{:else if job}
  <div class="job-details">
    <h1>Job: {job.id}</h1>
    <div class="status" class:success={job.status === 'success'}>
      Status: {job.status}
    </div>

    {#if !isCompleted}
      <button onclick={cancelJob}>Cancel Job</button>
    {/if}

    <!-- Real-time logs -->
    <JobLogs {jobId} />

    <!-- Result display (if completed) -->
    {#if isCompleted && job.result}
      <JobResult result={job.result} />
    {/if}
  </div>
{/if}

<style>
  .status.success {
    color: green;
  }
</style>
```

---

## Deployment Architecture

### Production Deployment

```
┌────────────────────────────────────────────────────────────────┐
│                    PRODUCTION DEPLOYMENT                        │
└────────────────────────────────────────────────────────────────┘

                          ┌──────────────┐
                          │    Users     │
                          └──────┬───────┘
                                 │ HTTPS
                                 ▼
                    ┌─────────────────────┐
                    │  Load Balancer      │
                    │  (Cloud LB / Caddy) │
                    │  + TLS Termination  │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ API Server    │    │ API Server    │    │ API Server    │
│ (Pod 1)       │    │ (Pod 2)       │    │ (Pod 3)       │
│               │    │               │    │               │
│ Stateless     │    │ Stateless     │    │ Stateless     │
│ Replicas: N   │    │               │    │               │
└───────┬───────┘    └───────┬───────┘    └───────┬───────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
                             ▼
            ┌────────────────────────────────┐
            │   PostgreSQL (Primary)         │
            │   + Read Replicas (optional)   │
            │                                │
            │   • High Availability          │
            │   • Automated backups          │
            │   • Point-in-time recovery     │
            └────────┬───────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ Worker   │  │ Worker   │  │ Worker   │  │ Worker   │
│ Pool 1   │  │ Pool 2   │  │ Pool 3   │  │ Pool N   │
│ (default)│  │ (native) │  │ (gpu)    │  │ (custom) │
│          │  │          │  │          │  │          │
│ Scale:   │  │ Scale:   │  │ Scale:   │  │ Scale:   │
│ 3-10     │  │ 2-8      │  │ 1-4      │  │ 1-5      │
└──────────┘  └──────────┘  └──────────┘  └──────────┘

        │                                           │
        ▼                                           ▼
┌─────────────────┐                      ┌─────────────────┐
│ Shared Volume   │                      │  Object Store   │
│ (Cache)         │                      │  (S3/GCS/Azure) │
│                 │                      │                 │
│ /tmp/windmill/  │                      │ • Large results │
│ cache/          │                      │ • Logs archive  │
└─────────────────┘                      │ • File storage  │
                                          └─────────────────┘

┌─────────────────────────────────────────────────────────┐
│              MONITORING & OBSERVABILITY                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Prometheus   │  │ Grafana      │  │ Loki         │ │
│  │ (Metrics)    │  │ (Dashboard)  │  │ (Logs)       │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐                    │
│  │ Jaeger       │  │ Alertmanager │                    │
│  │ (Tracing)    │  │ (Alerts)     │                    │
│  └──────────────┘  └──────────────┘                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Kubernetes Deployment

```yaml
# API Server Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: windmill-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: windmill-api
  template:
    metadata:
      labels:
        app: windmill-api
    spec:
      containers:
      - name: windmill
        image: ghcr.io/windmill-labs/windmill:latest
        env:
        - name: MODE
          value: "server"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: windmill-secrets
              key: database-url
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
---
# Worker Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: windmill-worker
spec:
  replicas: 5
  selector:
    matchLabels:
      app: windmill-worker
  template:
    metadata:
      labels:
        app: windmill-worker
    spec:
      containers:
      - name: windmill
        image: ghcr.io/windmill-labs/windmill:latest
        env:
        - name: MODE
          value: "worker"
        - name: NUM_WORKERS
          value: "3"
        - name: WORKER_GROUP
          value: "default"
        volumeMounts:
        - name: cache
          mountPath: /tmp/windmill/cache
      volumes:
      - name: cache
        persistentVolumeClaim:
          claimName: windmill-cache-pvc
```

### Horizontal Scaling Strategy

```
┌────────────────────────────────────────────────────────────┐
│               HORIZONTAL SCALING RULES                     │
└────────────────────────────────────────────────────────────┘

API Servers (Stateless):
├── Scale based on:
│   ├── CPU usage > 70%
│   ├── Memory usage > 80%
│   └── Request latency > 500ms
├── Min replicas: 2
├── Max replicas: 10
└── Scale up/down: 1 pod at a time

Workers (Stateful per job):
├── Scale based on:
│   ├── Queue depth > 100 jobs
│   ├── Average job wait time > 30s
│   └── Worker CPU usage > 80%
├── Min replicas: 3 (per group)
├── Max replicas: 20 (per group)
└── Scale up: immediate, Scale down: gradual

Database:
├── Primary: Single instance
├── Read replicas: Scale for read-heavy workloads
├── Connection pooling: PgBouncer
└── Vertical scaling for primary
```

---

## Kesimpulan

Dokumentasi C4 Model ini menggambarkan arsitektur Windmill dari empat tingkat abstraksi:

1. **Context**: Interaksi sistem dengan users dan external systems
2. **Container**: Komponen utama platform (API, Workers, DB, Frontend)
3. **Component**: Detail internal dari setiap container
4. **Code**: Implementasi spesifik di level kode

Arsitektur ini dirancang untuk:
- **Scalability**: Horizontal scaling untuk API dan Workers
- **Multi-tenancy**: Workspace isolation
- **Security**: Sandboxed execution, encrypted secrets
- **Performance**: Dependency caching, connection pooling
- **Observability**: Metrics, logging, tracing
- **High Availability**: Stateless design, database replication
