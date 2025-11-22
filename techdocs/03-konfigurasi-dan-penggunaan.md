# Panduan Konfigurasi dan Penggunaan Windmill

> **Dokumentasi Teknis**
> Windmill Developer Platform - Configuration & Usage Guide
> Versi: 1.0
> Tanggal: 2025-01-22

## Daftar Isi

1. [Instalasi dan Setup](#1-instalasi-dan-setup)
2. [Konfigurasi Environment](#2-konfigurasi-environment)
3. [Scenario 1: Script Development](#3-scenario-1-script-development)
4. [Scenario 2: Workflow Orchestration](#4-scenario-2-workflow-orchestration)
5. [Scenario 3: App Building](#5-scenario-3-app-building)
6. [Scenario 4: Resource Management](#6-scenario-4-resource-management)
7. [Scenario 5: Scheduling & Automation](#7-scenario-5-scheduling--automation)
8. [Scenario 6: HTTP Triggers & APIs](#8-scenario-6-http-triggers--apis)
9. [Scenario 7: Event-Driven Workflows](#9-scenario-7-event-driven-workflows)
10. [Scenario 8: Multi-tenancy & Permissions](#10-scenario-8-multi-tenancy--permissions)
11. [Scenario 9: Production Deployment](#11-scenario-9-production-deployment)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Instalasi dan Setup

### 1.1 Quick Start dengan Docker Compose

```bash
# Clone repository
git clone https://github.com/windmill-labs/windmill.git
cd windmill

# Start dengan Docker Compose
docker-compose up -d

# Tunggu services siap (30-60 detik)
docker-compose logs -f windmill_server

# Akses UI
open http://localhost
```

**Default Credentials**:
- Email: `admin@windmill.dev`
- Password: `changeme`

### 1.2 Docker Compose Configuration

**File**: `docker-compose.yml`

```yaml
version: "3.7"

services:
  # Database
  db:
    image: postgres:16
    restart: unless-stopped
    volumes:
      - db_data:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: changeme
      POSTGRES_DB: windmill
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # API Server
  windmill_server:
    image: ghcr.io/windmill-labs/windmill:latest
    restart: unless-stopped
    ports:
      - "8000:8000"
    environment:
      - MODE=server
      - DATABASE_URL=postgres://postgres:changeme@db/windmill?sslmode=disable
      - BASE_URL=http://localhost:8000
      - RUST_LOG=info
      - NUM_WORKERS=0  # Server mode, no workers
      - DISABLE_SERVER=false
      - METRICS_ADDR=0.0.0.0:8001
    depends_on:
      db:
        condition: service_healthy

  # Default Workers
  windmill_worker:
    image: ghcr.io/windmill-labs/windmill:latest
    restart: unless-stopped
    deploy:
      replicas: 3  # 3 worker instances
    environment:
      - MODE=worker
      - DATABASE_URL=postgres://postgres:changeme@db/windmill?sslmode=disable
      - WORKER_GROUP=default
      - NUM_WORKERS=3  # 3 concurrent jobs per instance
      - SLEEP_QUEUE=50  # Poll queue every 50ms
      - KEEP_JOB_DIR=false
      - RUST_LOG=info
    volumes:
      - worker_cache:/tmp/windmill/cache
    depends_on:
      db:
        condition: service_healthy

  # Native TypeScript Workers (faster)
  windmill_worker_native:
    image: ghcr.io/windmill-labs/windmill:latest
    restart: unless-stopped
    environment:
      - MODE=worker
      - DATABASE_URL=postgres://postgres:changeme@db/windmill?sslmode=disable
      - WORKER_GROUP=native
      - NUM_WORKERS=8
      - WORKER_TAGS=deno,bun,nativets
    depends_on:
      db:
        condition: service_healthy

  # LSP Server
  lsp:
    image: ghcr.io/windmill-labs/windmill-lsp:latest
    restart: unless-stopped
    ports:
      - "3001:3001"

  # Reverse Proxy
  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - windmill_server

volumes:
  db_data:
  worker_cache:
  caddy_data:
  caddy_config:
```

### 1.3 Environment Variables Reference

#### Server Configuration

| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `MODE` | - | `server`, `worker`, `indexer` |
| `DATABASE_URL` | - | PostgreSQL connection string |
| `BASE_URL` | `http://localhost:8000` | Base URL untuk webhooks/callbacks |
| `NUM_WORKERS` | `3` | Concurrent workers (0 untuk server mode) |
| `WORKER_GROUP` | `default` | Worker group name |
| `RUST_LOG` | `info` | Log level (trace, debug, info, warn, error) |

#### Security

| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `SUPERADMIN_SECRET` | - | Token untuk superadmin access |
| `JWT_SECRET` | auto-generated | JWT signing key |
| `ENCRYPTION_KEY` | auto-generated | Key untuk encrypt secrets |
| `SCIM_TOKEN` | - | SCIM authentication token (EE) |

#### Features

| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `DISABLE_FLOW_SCRIPT` | `false` | Disable inline flow scripts |
| `DISABLE_NUSER` | `false` | Disable user namespace in sandbox |
| `EXPOSE_METRICS` | `false` | Enable Prometheus metrics |
| `EXPOSE_DEBUG_METRICS` | `false` | Detailed debug metrics |
| `KEEP_JOB_DIR` | `false` | Keep job directories for debugging |

#### Worker Configuration

| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `SLEEP_QUEUE` | `50` | Queue poll interval (ms) |
| `WORKER_TAGS` | - | Comma-separated custom tags |
| `DEDICATED_WORKER` | - | Dedicated worker path |
| `MEMORY_LIMIT` | `2048` | Memory limit per job (MB) |
| `TIMEOUT` | `300` | Default job timeout (seconds) |

#### Storage

| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `S3_CACHE_BUCKET` | - | S3 bucket untuk large results |
| `OBJECT_STORE_CACHE_CONFIG` | - | S3/Azure/GCS config JSON |

---

## 2. Konfigurasi Environment

### 2.1 Production Setup

```bash
# .env file untuk production
MODE=server
DATABASE_URL=postgresql://windmill:secure_password@db.example.com/windmill
BASE_URL=https://windmill.company.com

# Security
SUPERADMIN_SECRET=very_secure_random_token_here
JWT_SECRET=jwt_signing_key_256_bits
ENCRYPTION_KEY=encryption_key_256_bits

# Performance
NUM_WORKERS=0
RUST_LOG=warn
EXPOSE_METRICS=true

# TLS
TLS_CERT=/etc/windmill/cert.pem
TLS_KEY=/etc/windmill/key.pem
```

### 2.2 Worker Pools Configuration

```yaml
# docker-compose.override.yml

services:
  # GPU Workers
  windmill_worker_gpu:
    image: ghcr.io/windmill-labs/windmill:latest
    deploy:
      replicas: 2
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    environment:
      - MODE=worker
      - WORKER_GROUP=gpu
      - WORKER_TAGS=gpu,cuda
      - NUM_WORKERS=1  # 1 job per GPU

  # Report Generation Workers (with Chromium)
  windmill_worker_reports:
    image: ghcr.io/windmill-labs/windmill:latest
    deploy:
      replicas: 2
    environment:
      - MODE=worker
      - WORKER_GROUP=reports
      - WORKER_TAGS=chromium,scraping
      - NUM_WORKERS=2

  # Heavy Computation Workers
  windmill_worker_compute:
    image: ghcr.io/windmill-labs/windmill:latest
    deploy:
      replicas: 5
      resources:
        limits:
          cpus: '4'
          memory: 8G
    environment:
      - MODE=worker
      - WORKER_GROUP=compute
      - WORKER_TAGS=heavy,ml
      - NUM_WORKERS=2
      - MEMORY_LIMIT=4096
```

---

## 3. Scenario 1: Script Development

### 3.1 Python Script - Data Processing

**Use Case**: ETL pipeline untuk process data dari database dan save ke S3

**Script Path**: `f/data/etl_customer_data`

```python
# Windmill auto-generates this UI from type hints
import wmill
from typing import List, Dict

# wmill SDK untuk akses resources
def main(
    source_db: dict,  # Type = "postgresql" resource
    s3_config: dict,  # Type = "s3" resource
    date_from: str = "2024-01-01",
    date_to: str = "2024-12-31"
) -> Dict[str, int]:
    """
    ETL pipeline untuk extract customer data dan upload ke S3

    Args:
        source_db: PostgreSQL database connection
        s3_config: S3 bucket configuration
        date_from: Start date untuk filter
        date_to: End date untuk filter

    Returns:
        Dictionary dengan statistics
    """
    import pandas as pd
    import boto3
    from sqlalchemy import create_engine

    # 1. Connect ke database menggunakan resource
    connection_string = f"postgresql://{source_db['user']}:{source_db['password']}@{source_db['host']}/{source_db['dbname']}"
    engine = create_engine(connection_string)

    # 2. Extract data
    query = f"""
        SELECT *
        FROM customers
        WHERE created_at BETWEEN '{date_from}' AND '{date_to}'
    """
    df = pd.read_sql(query, engine)

    # 3. Transform
    df['full_name'] = df['first_name'] + ' ' + df['last_name']
    df['created_at'] = pd.to_datetime(df['created_at'])

    # 4. Save to CSV
    csv_buffer = df.to_csv(index=False)

    # 5. Upload to S3
    s3_client = boto3.client(
        's3',
        aws_access_key_id=s3_config['accessKeyId'],
        aws_secret_access_key=s3_config['secretAccessKey']
    )

    filename = f"customers_{date_from}_{date_to}.csv"
    s3_client.put_object(
        Bucket=s3_config['bucket'],
        Key=f"etl/{filename}",
        Body=csv_buffer
    )

    # 6. Return statistics
    return {
        "total_rows": len(df),
        "date_range": f"{date_from} to {date_to}",
        "s3_path": f"s3://{s3_config['bucket']}/etl/{filename}"
    }
```

**Lockfile** (dependencies auto-detected):

```
# requirements.txt
pandas==2.1.0
sqlalchemy==2.0.0
boto3==1.28.0
psycopg2-binary==2.9.0
```

**Cara Pakai**:

1. **Via UI**:
   - Navigate ke Scripts → New Script
   - Paste code di editor
   - Click "Save"
   - Click "Run" dan isi parameters

2. **Via CLI**:
   ```bash
   wmill script run f/data/etl_customer_data \
     --data '{"source_db": "$res:f/databases/prod_db", "s3_config": "$res:u/myuser/s3", "date_from": "2024-01-01"}'
   ```

3. **Via API**:
   ```bash
   curl -X POST https://windmill.company.com/api/w/myworkspace/jobs/run/p/f/data/etl_customer_data \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "args": {
         "source_db": "$res:f/databases/prod_db",
         "s3_config": "$res:u/myuser/s3",
         "date_from": "2024-01-01"
       }
     }'
   ```

### 3.2 TypeScript Script - API Integration

**Use Case**: Sync data dari Stripe ke internal database

**Script Path**: `f/integrations/stripe_sync`

```typescript
import * as wmill from "windmill-client"
import Stripe from "stripe"

type StripeResource = {
  apiKey: string
}

type DatabaseResource = {
  host: string
  port: number
  database: string
  user: string
  password: string
}

export async function main(
  stripe_config: StripeResource,
  target_db: DatabaseResource,
  sync_from_date?: string
): Promise<{ synced: number; errors: number }> {
  // 1. Initialize Stripe client
  const stripe = new Stripe(stripe_config.apiKey, {
    apiVersion: "2023-10-16"
  })

  // 2. Connect to database
  const { Client } = await import("pg")
  const db = new Client({
    host: target_db.host,
    port: target_db.port,
    database: target_db.database,
    user: target_db.user,
    password: target_db.password
  })
  await db.connect()

  // 3. Fetch customers from Stripe
  const startDate = sync_from_date
    ? new Date(sync_from_date)
    : new Date(Date.now() - 24 * 60 * 60 * 1000) // Last 24h

  let synced = 0
  let errors = 0

  try {
    const customers = await stripe.customers.list({
      created: {
        gte: Math.floor(startDate.getTime() / 1000)
      },
      limit: 100
    })

    // 4. Sync each customer
    for (const customer of customers.data) {
      try {
        await db.query(
          `INSERT INTO customers (stripe_id, email, name, created_at)
           VALUES ($1, $2, $3, $4)
           ON CONFLICT (stripe_id) DO UPDATE
           SET email = $2, name = $3`,
          [customer.id, customer.email, customer.name, new Date(customer.created * 1000)]
        )
        synced++
      } catch (err) {
        console.error(`Error syncing customer ${customer.id}:`, err)
        errors++
      }
    }
  } finally {
    await db.end()
  }

  return { synced, errors }
}
```

**package.json**:

```json
{
  "dependencies": {
    "stripe": "^14.0.0",
    "pg": "^8.11.0",
    "windmill-client": "*"
  }
}
```

---

## 4. Scenario 2: Workflow Orchestration

### 4.1 Complex ETL Flow

**Use Case**: Multi-step data pipeline dengan error handling

**Flow Path**: `f/data/complete_etl_pipeline`

**Flow Definition**:

```yaml
summary: Complete ETL Pipeline with Error Handling
description: Extract → Transform → Load → Notify

modules:
  # Step 1: Extract from API
  - id: extract
    value:
      type: script
      path: f/data/extract_api_data
      input_transforms:
        api_endpoint:
          type: static
          value: "https://api.example.com/data"
        api_key:
          type: resource
          value: "$res:u/myuser/api_credentials"
    retry:
      constant:
        attempts: 3
        seconds: 60

  # Step 2: Validate data
  - id: validate
    value:
      type: rawscript
      language: python3
      content: |
        def main(data):
            if not data or len(data) == 0:
                raise Exception("No data received")
            if not all('id' in item for item in data):
                raise Exception("Missing required fields")
            return {"valid": True, "count": len(data)}
      input_transforms:
        data:
          type: javascript
          expr: "results.extract.data"

  # Step 3: Transform data
  - id: transform
    value:
      type: script
      path: f/data/transform_data
      input_transforms:
        raw_data:
          type: javascript
          expr: "results.extract.data"
        transformation_rules:
          type: static
          value:
            normalize: true
            deduplicate: true

  # Step 4: Branch based on data volume
  - id: load_branch
    value:
      type: branchall
      branches:
        # Large dataset → Batch load
        - summary: Batch Load
          expr: "results.validate.count > 1000"
          modules:
            - id: batch_load
              value:
                type: script
                path: f/data/batch_load_to_warehouse
                input_transforms:
                  data:
                    type: javascript
                    expr: "results.transform.transformed_data"
                  batch_size:
                    type: static
                    value: 500

        # Small dataset → Direct load
        - summary: Direct Load
          expr: "results.validate.count <= 1000"
          modules:
            - id: direct_load
              value:
                type: script
                path: f/data/direct_load_to_db
                input_transforms:
                  data:
                    type: javascript
                    expr: "results.transform.transformed_data"

  # Step 5: Send notification
  - id: notify_success
    value:
      type: script
      path: f/notifications/send_slack_message
      input_transforms:
        channel:
          type: static
          value: "#data-pipeline"
        message:
          type: javascript
          expr: |
            `ETL Pipeline completed successfully!
            Processed: ${results.validate.count} records
            Method: ${results.validate.count > 1000 ? 'Batch' : 'Direct'}`

# Error handler
failure_module:
  value:
    type: script
    path: f/notifications/send_error_alert
    input_transforms:
      error_details:
        type: javascript
        expr: |
          {
            "step": failed_step.id,
            "error": failed_step.error,
            "timestamp": new Date().toISOString()
          }
```

**Cara Menjalankan Flow**:

```bash
# Via CLI
wmill flow run f/data/complete_etl_pipeline

# Via API dengan scheduling
curl -X POST https://windmill.company.com/api/w/myworkspace/schedules/create \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "path": "etl_daily",
    "script_path": "f/data/complete_etl_pipeline",
    "schedule": "0 2 * * *",
    "timezone": "America/New_York",
    "enabled": true
  }'
```

### 4.2 For-Each Loop Flow

**Use Case**: Process multiple files dari S3 bucket

```yaml
summary: Process All Files in S3 Bucket

modules:
  # Step 1: List files
  - id: list_files
    value:
      type: script
      path: f/storage/list_s3_files
      input_transforms:
        bucket:
          type: static
          value: "data-imports"
        prefix:
          type: static
          value: "pending/"

  # Step 2: Process each file (parallel)
  - id: process_files
    value:
      type: forloop
      iterator:
        type: javascript
        expr: "results.list_files.files"
      modules:
        - id: process_single_file
          value:
            type: script
            path: f/data/process_csv_file
            input_transforms:
              file_path:
                type: javascript
                expr: "iter.value.path"
              file_name:
                type: javascript
                expr: "iter.value.name"
      parallel: true  # Process files in parallel
      parallelism: 5  # Max 5 concurrent

  # Step 3: Aggregate results
  - id: aggregate
    value:
      type: rawscript
      language: python3
      content: |
        def main(results):
            total_rows = sum(r['rows_processed'] for r in results)
            errors = [r for r in results if r.get('error')]
            return {
                "total_files": len(results),
                "total_rows": total_rows,
                "errors": errors
            }
      input_transforms:
        results:
          type: javascript
          expr: "results.process_files.map(r => r.process_single_file)"
```

---

## 5. Scenario 3: App Building

### 5.1 Admin Dashboard

**Use Case**: Internal dashboard untuk monitoring dan operations

**App Path**: `f/apps/admin_dashboard`

**App Definition** (JSON):

```json
{
  "grid": [
    {
      "id": "header",
      "data": {
        "type": "headercomponent",
        "configuration": {
          "title": "Admin Dashboard",
          "subtitle": "System monitoring and operations"
        }
      },
      "position": { "x": 0, "y": 0, "w": 12, "h": 1 }
    },
    {
      "id": "stats",
      "data": {
        "type": "statsgridcomponent",
        "configuration": {
          "items": [
            {
              "label": "Active Jobs",
              "value": {
                "type": "eval",
                "expr": "ctx.jobs_count.result"
              },
              "icon": "Activity"
            },
            {
              "label": "Queue Depth",
              "value": {
                "type": "eval",
                "expr": "ctx.queue_stats.result.depth"
              },
              "icon": "Queue"
            },
            {
              "label": "Worker Health",
              "value": {
                "type": "eval",
                "expr": "`${ctx.worker_health.result.healthy}/${ctx.worker_health.result.total}`"
              },
              "icon": "Server"
            }
          ]
        },
        "componentInput": {
          "type": "runnable",
          "runnable": {
            "type": "runnableByPath",
            "path": "f/monitoring/get_system_stats"
          },
          "autoRefresh": true,
          "refreshInterval": 5
        }
      },
      "position": { "x": 0, "y": 1, "w": 12, "h": 2 }
    },
    {
      "id": "job_list",
      "data": {
        "type": "tablecomponent",
        "configuration": {
          "columns": [
            { "field": "id", "headerName": "Job ID" },
            { "field": "script_path", "headerName": "Script" },
            { "field": "created_at", "headerName": "Created" },
            { "field": "status", "headerName": "Status" },
            { "field": "duration_ms", "headerName": "Duration (ms)" }
          ],
          "actions": [
            {
              "label": "View Logs",
              "onClick": {
                "type": "openModal",
                "modalId": "job_logs_modal"
              }
            },
            {
              "label": "Cancel",
              "onClick": {
                "type": "runScript",
                "path": "f/jobs/cancel_job",
                "args": {
                  "job_id": { "type": "eval", "expr": "row.id" }
                }
              },
              "confirmMessage": "Are you sure you want to cancel this job?"
            }
          ]
        },
        "componentInput": {
          "type": "runnable",
          "runnable": {
            "type": "runnableByPath",
            "path": "f/jobs/list_recent_jobs"
          },
          "autoRefresh": true,
          "refreshInterval": 10
        }
      },
      "position": { "x": 0, "y": 3, "w": 12, "h": 8 }
    },
    {
      "id": "actions",
      "data": {
        "type": "containercomponent",
        "configuration": {
          "title": "Actions"
        },
        "components": [
          {
            "id": "refresh_cache",
            "data": {
              "type": "buttoncomponent",
              "configuration": {
                "label": "Clear Worker Cache",
                "color": "red",
                "size": "md"
              },
              "componentInput": {
                "type": "runnable",
                "runnable": {
                  "type": "runnableByPath",
                  "path": "f/admin/clear_cache"
                },
                "onSuccess": {
                  "type": "toast",
                  "message": "Cache cleared successfully"
                }
              }
            }
          },
          {
            "id": "export_logs",
            "data": {
              "type": "buttoncomponent",
              "configuration": {
                "label": "Export Logs",
                "color": "blue"
              },
              "componentInput": {
                "type": "runnable",
                "runnable": {
                  "type": "runnableByPath",
                  "path": "f/admin/export_logs"
                },
                "onSuccess": {
                  "type": "download",
                  "filename": "logs.zip"
                }
              }
            }
          }
        ]
      },
      "position": { "x": 0, "y": 11, "w": 12, "h": 2 }
    }
  ]
}
```

**Backend Scripts**:

```python
# f/monitoring/get_system_stats
def main():
    import wmill

    # Query job counts
    jobs_count = wmill.run_sql_query("""
        SELECT COUNT(*) as count
        FROM v2_job_queue
        WHERE running = true
    """)

    queue_depth = wmill.run_sql_query("""
        SELECT COUNT(*) as depth
        FROM v2_job_queue
        WHERE running = false
    """)

    worker_health = wmill.run_sql_query("""
        SELECT
            COUNT(*) as total,
            COUNT(*) FILTER (WHERE ping_at > now() - interval '1 minute') as healthy
        FROM worker_ping
    """)

    return {
        "jobs_count": jobs_count[0]['count'],
        "queue_stats": {"depth": queue_depth[0]['depth']},
        "worker_health": worker_health[0]
    }
```

---

## 6. Scenario 4: Resource Management

### 6.1 Create Resources

```bash
# PostgreSQL Resource
wmill resource create \
  --path f/databases/analytics_db \
  --resource-type postgresql \
  --value '{
    "host": "analytics.db.company.com",
    "port": 5432,
    "database": "analytics",
    "user": "windmill",
    "password": "secret123",
    "sslmode": "require"
  }'

# S3 Resource
wmill resource create \
  --path u/myuser/s3_bucket \
  --resource-type s3 \
  --value '{
    "bucket": "company-data",
    "region": "us-east-1",
    "accessKeyId": "AKIA...",
    "secretAccessKey": "secret..."
  }'

# Slack Resource
wmill resource create \
  --path f/integrations/slack \
  --resource-type slack \
  --value '{
    "token": "xoxb-..."
  }'
```

### 6.2 Use Resources in Scripts

```python
# Resources are passed as dictionaries
def main(
    db: dict,  # Type hint triggers resource picker in UI
    s3: dict
):
    # Access resource fields
    print(f"Connecting to {db['host']}")

    # Resources are automatically encrypted in database
    # Secrets never appear in logs
```

### 6.3 Resource Types

```bash
# List available resource types
wmill resource-type list

# Create custom resource type
wmill resource-type create \
  --name custom_api \
  --schema '{
    "type": "object",
    "properties": {
      "base_url": {"type": "string"},
      "api_key": {"type": "string", "format": "password"},
      "timeout": {"type": "integer", "default": 30}
    },
    "required": ["base_url", "api_key"]
  }'
```

---

## 7. Scenario 5: Scheduling & Automation

### 7.1 Cron Schedules

```bash
# Daily at 2 AM
wmill schedule create \
  --path daily_backup \
  --script f/maintenance/backup_database \
  --schedule "0 2 * * *" \
  --timezone "UTC" \
  --enabled

# Every 15 minutes
wmill schedule create \
  --path sync_data \
  --script f/integrations/sync_from_api \
  --schedule "*/15 * * * *" \
  --args '{"incremental": true}'

# Weekly on Monday
wmill schedule create \
  --path weekly_report \
  --flow f/reports/weekly_summary \
  --schedule "0 9 * * 1" \
  --on-failure f/notifications/alert_team
```

### 7.2 Error Handling in Schedules

```yaml
# Schedule with error handlers
path: critical_job
script_path: f/jobs/critical_process
schedule: "0 * * * *"

# Retry on failure
retry:
  constant:
    attempts: 3
    seconds: 300

# Alert on failure (after retries exhausted)
on_failure: f/notifications/pagerduty_alert
on_failure_extra_args:
  severity: "critical"
  component: "data-pipeline"

# Alert on recovery
on_recovery: f/notifications/send_recovery_notice

# Prevent overlapping executions
no_flow_overlap: true
```

---

## 8. Scenario 6: HTTP Triggers & APIs

### 8.1 Public API Endpoint

```bash
# Create HTTP trigger
curl -X POST https://windmill.company.com/api/w/myworkspace/http_triggers/create \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "path": "webhook_stripe",
    "script_path": "f/webhooks/handle_stripe_event",
    "http_method": "POST",
    "route_path": "/webhooks/stripe",
    "is_async": false,
    "authentication_method": "custom_script",
    "authentication_resource_path": "f/auth/verify_stripe_signature"
  }'
```

**Handler Script**:

```typescript
// f/webhooks/handle_stripe_event
export async function main(
  headers: Record<string, string>,
  body: any
): Promise<{ received: boolean }> {
  const event = body

  // Process different event types
  switch (event.type) {
    case "payment_intent.succeeded":
      await handlePaymentSuccess(event.data.object)
      break

    case "customer.subscription.created":
      await handleNewSubscription(event.data.object)
      break

    default:
      console.log(`Unhandled event type: ${event.type}`)
  }

  return { received: true }
}

async function handlePaymentSuccess(paymentIntent: any) {
  // Update database, send email, etc.
  await wmill.run_script_by_path("f/payments/record_payment", {
    payment_id: paymentIntent.id,
    amount: paymentIntent.amount,
    customer: paymentIntent.customer
  })
}
```

**Public URL**:
```
https://windmill.company.com/api/w/myworkspace/webhooks/stripe
```

### 8.2 Authenticated API

```yaml
# HTTP trigger with API key auth
path: api_get_customers
script_path: f/api/get_customers
http_method: GET
route_path: /api/customers
authentication_method: api_key
is_async: false
```

**Usage**:

```bash
curl https://windmill.company.com/api/w/myworkspace/api/customers \
  -H "Authorization: Bearer $WINDMILL_TOKEN"
```

---

## 9. Scenario 7: Event-Driven Workflows

### 9.1 Kafka Consumer

```bash
# Create Kafka trigger
curl -X POST https://windmill.company.com/api/w/myworkspace/kafka_triggers/create \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "path": "kafka_orders",
    "kafka_resource_path": "f/messaging/kafka_cluster",
    "topics": "orders,payments",
    "group_id": "windmill-orders-processor",
    "script_path": "f/events/process_order_event",
    "enabled": true
  }'
```

**Event Handler**:

```python
# f/events/process_order_event
def main(
    topic: str,
    key: str,
    payload: dict,
    offset: int,
    partition: int
):
    """
    Process Kafka events from orders/payments topics
    """
    import json
    import wmill

    print(f"Processing event from {topic} (partition {partition}, offset {offset})")

    if topic == "orders":
        # Process order event
        order_id = payload.get("order_id")
        wmill.run_script_by_path("f/orders/create_order", {
            "order_data": payload
        })

    elif topic == "payments":
        # Process payment event
        payment_id = payload.get("payment_id")
        wmill.run_script_by_path("f/payments/record_payment", {
            "payment_data": payload
        })

    return {"processed": True, "topic": topic}
```

### 9.2 AWS SQS Trigger

```yaml
# SQS Trigger configuration
path: sqs_image_processing
queue_url: https://sqs.us-east-1.amazonaws.com/123456789/image-uploads
aws_resource_path: f/aws/credentials
script_path: f/media/process_uploaded_image
is_flow: false
enabled: true
```

---

## 10. Scenario 8: Multi-tenancy & Permissions

### 10.1 Workspace Setup

```bash
# Create workspace
curl -X POST https://windmill.company.com/api/workspaces/create \
  -H "Authorization: Bearer $SUPERADMIN_TOKEN" \
  -d '{
    "id": "acme-corp",
    "name": "ACME Corporation",
    "owner": "admin@acme.com"
  }'

# Add users
curl -X POST https://windmill.company.com/api/w/acme-corp/users/add \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "email": "developer@acme.com",
    "username": "dev1",
    "is_admin": false,
    "operator": false
  }'
```

### 10.2 Folder-based Permissions

```bash
# Create folder
curl -X POST https://windmill.company.com/api/w/acme-corp/folders/create \
  -d '{
    "name": "engineering",
    "display_name": "Engineering Team",
    "owners": ["g/engineers", "u/tech-lead"]
  }'

# Create script in folder
# Path: f/engineering/deploy_service
# Only users in "engineers" group or "tech-lead" can access
```

### 10.3 Groups

```bash
# Create group
curl -X POST https://windmill.company.com/api/w/acme-corp/groups/create \
  -d '{
    "name": "engineers",
    "summary": "Engineering team members"
  }'

# Add users to group
curl -X POST https://windmill.company.com/api/w/acme-corp/groups/engineers/adduser \
  -d '{
    "username": "dev1"
  }'
```

### 10.4 Extra Permissions

```json
{
  "extra_perms": {
    "u/alice": true,
    "u/bob": true,
    "g/data-team": true
  }
}
```

---

## 11. Scenario 9: Production Deployment

### 11.1 Kubernetes Deployment

```yaml
# windmill-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: windmill-api
  namespace: windmill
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
        image: ghcr.io/windmill-labs/windmill:1.583.1
        env:
        - name: MODE
          value: "server"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: windmill-secrets
              key: database-url
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: windmill-secrets
              key: jwt-secret
        ports:
        - containerPort: 8000
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: windmill-api
  namespace: windmill
spec:
  selector:
    app: windmill-api
  ports:
  - port: 80
    targetPort: 8000
  type: LoadBalancer
```

### 11.2 Monitoring Setup

```yaml
# prometheus-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: windmill-metrics
  namespace: windmill
spec:
  selector:
    matchLabels:
      app: windmill-api
  endpoints:
  - port: metrics
    path: /metrics
    interval: 30s
```

### 11.3 Backup Strategy

```bash
# Database backup script
#!/bin/bash

# Backup PostgreSQL
pg_dump -h $DB_HOST -U windmill -Fc windmill > backup_$(date +%Y%m%d).dump

# Upload to S3
aws s3 cp backup_$(date +%Y%m%d).dump s3://windmill-backups/

# Retention: Keep last 30 days
aws s3 ls s3://windmill-backups/ | \
  awk '{print $4}' | \
  sort -r | \
  tail -n +31 | \
  xargs -I {} aws s3 rm s3://windmill-backups/{}
```

---

## 12. Troubleshooting

### 12.1 Common Issues

#### Workers Not Picking Up Jobs

**Symptom**: Jobs stuck in queue

**Debug**:

```bash
# Check worker health
docker-compose exec windmill_worker curl -s localhost:8001/metrics | grep worker_status

# Check database connectivity
docker-compose exec windmill_worker psql $DATABASE_URL -c "SELECT COUNT(*) FROM v2_job_queue WHERE running = false"

# Check worker logs
docker-compose logs -f windmill_worker
```

**Solutions**:
- Verify `DATABASE_URL` is correct
- Check worker tags match job tags
- Ensure workers have network access to DB

#### Dependency Installation Failing

**Symptom**: Jobs fail with "Module not found"

**Debug**:

```bash
# Check cache directory
docker-compose exec windmill_worker ls -la /tmp/windmill/cache/python_3_11/

# Enable debug logging
docker-compose exec windmill_worker env RUST_LOG=debug
```

**Solutions**:
- Clear cache: `rm -rf /tmp/windmill/cache/*`
- Check network access to PyPI/npm
- Verify lockfile syntax

#### High Memory Usage

**Symptom**: Workers crashing with OOM

**Debug**:

```sql
SELECT
  id,
  workspace_id,
  script_path,
  memory_peak
FROM v2_job_completed
WHERE memory_peak > 1000
ORDER BY completed_at DESC
LIMIT 10;
```

**Solutions**:
- Reduce `NUM_WORKERS` per instance
- Increase worker memory limit
- Optimize scripts to use less memory

### 12.2 Performance Tuning

```bash
# Increase worker pool size
NUM_WORKERS=5

# Reduce queue poll interval
SLEEP_QUEUE=10

# Enable metrics
EXPOSE_METRICS=true
EXPOSE_DEBUG_METRICS=true

# Database connection pooling
DATABASE_URL=postgresql://windmill:password@db/windmill?pool_max_conns=20
```

### 12.3 Debugging Tips

```python
# Enable verbose logging in scripts
import logging
logging.basicConfig(level=logging.DEBUG)

# Use wmill.get_state() to inspect execution context
import wmill
print("Current workspace:", wmill.get_workspace())
print("Current job ID:", wmill.get_job_id())

# Inspect environment
import os
print("Environment:", {k: v for k, v in os.environ.items() if k.startswith('WM_')})
```

---

## Kesimpulan

Dokumentasi ini mencakup penggunaan Windmill untuk berbagai use case:

1. **Script Development**: Python, TypeScript, multi-language support
2. **Workflow Orchestration**: Complex flows dengan branching, looping, error handling
3. **App Building**: Internal dashboards dan tools
4. **Resource Management**: Secure credential storage
5. **Scheduling**: Cron jobs dengan retry logic
6. **HTTP Triggers**: Public APIs dan webhooks
7. **Event-Driven**: Kafka, SQS, real-time processing
8. **Multi-tenancy**: Workspace, folder, group permissions
9. **Production Deployment**: Kubernetes, monitoring, backups
10. **Troubleshooting**: Common issues dan solutions

Platform ini sangat flexible dan dapat di-customize sesuai kebutuhan organisasi.
