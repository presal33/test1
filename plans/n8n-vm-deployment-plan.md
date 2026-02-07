# n8n Workflow Deployment Plan -- Beget VM

## Overview

Deploy n8n on a Beget VM to receive webhook data from Tenderland, download tender documents, store files on Beget S3, and persist tender metadata in SQLite.

---

## Infrastructure Summary

| Component       | Detail                                  |
|-----------------|-----------------------------------------|
| VM Provider     | Beget                                   |
| OS              | Ubuntu 22.04                            |
| CPU             | 1 core                                  |
| RAM             | 2 GB                                    |
| Storage         | 15 GB NVMe                              |
| Network         | 250 Mb/s                                |
| Docker          | Already installed                       |
| Domain          | https://lienaklefulon.beget.app/        |
| S3              | Beget S3 with existing credentials      |

---

## Architecture

```mermaid
flowchart TD
    TL[Tenderland Service] -->|Webhook POST JSON| HTTPS[HTTPS - lienaklefulon.beget.app]
    HTTPS --> NGINX[Nginx Reverse Proxy :443 -> :5678]
    NGINX --> N8N[n8n Container :5678]

    N8N --> WH[Webhook Trigger Node]
    WH --> PARSE[Extract Tender Metadata + File URLs]
    PARSE --> DL[HTTP Request Node - Download Files]
    DL --> S3[S3 Upload Node - Beget S3]
    PARSE --> DB[SQLite Node - Store Metadata]

    subgraph Docker Compose
        NGINX
        N8N
        VOL_N8N[Volume: n8n-data]
        VOL_DB[Volume: tender-db]
    end

    N8N --> VOL_N8N
    DB --> VOL_DB
```

### Data Flow

1. Tenderland sends a webhook POST with JSON payload containing tender metadata and file URLs
2. n8n receives the webhook at a dedicated endpoint
3. The workflow extracts metadata fields and file download URLs from the JSON
4. Files are downloaded via HTTP Request nodes
5. Downloaded files are uploaded to Beget S3 bucket
6. Tender metadata is saved to a local SQLite database with a reference to the S3 file path

---

## Repository Structure

```
test1/
  docker-compose.yml          # n8n + nginx services
  .env.example                # Template for environment variables
  .env                        # Actual env vars - gitignored
  .gitignore                  # Ignore .env, volumes, etc.
  nginx/
    nginx.conf                # Reverse proxy config
  data/
    .gitkeep                  # Placeholder for n8n data volume mount
  db/
    .gitkeep                  # Placeholder for SQLite tender DB
  workflows/
    tenderland-webhook.json   # Exported n8n workflow definition
  plans/
    n8n-vm-deployment-plan.md # This plan
  README.md                   # Setup and deployment instructions
```

---

## Component Details

### 1. Docker Compose Configuration

The `docker-compose.yml` will define two services:

**n8n service:**
- Image: `n8nio/n8n:latest`
- Port: 5678 (internal only, proxied via nginx)
- Volumes: `./data:/home/node/.n8n` for n8n config/DB, `./db:/home/node/tender-db` for tender SQLite
- Environment variables for webhook URL, timezone, basic auth
- Restart policy: `unless-stopped`
- Memory limit: ~1.2 GB (to leave room for nginx and OS)

**nginx service:**
- Image: `nginx:alpine`
- Port: 80 and 443 exposed
- Volume mount for `nginx.conf`
- Depends on n8n service
- Restart policy: `unless-stopped`

> **Note on SSL:** If Beget handles SSL termination at the `.beget.app` level and proxies traffic to port 80 on the VM, then nginx only needs to listen on port 80 and proxy to n8n on 5678. If Beget does NOT handle SSL, we will use Caddy instead of nginx for automatic Let's Encrypt certificates. This needs to be verified during setup.

### 2. Nginx Configuration

Reverse proxy configuration that:
- Listens on port 80
- Proxies all traffic to `http://n8n:5678`
- Sets proper WebSocket headers for the n8n editor UI
- Adds security headers
- Limits request body size to accommodate file downloads

### 3. Environment Variables

The `.env` file will contain:

```
# n8n Configuration
N8N_HOST=lienaklefulon.beget.app
N8N_PORT=5678
N8N_PROTOCOL=https
WEBHOOK_URL=https://lienaklefulon.beget.app/
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=<username>
N8N_BASIC_AUTH_PASSWORD=<strong-password>
GENERIC_TIMEZONE=Europe/Moscow
TZ=Europe/Moscow

# Beget S3 Credentials (used in n8n credentials, not env vars)
# Configure these directly in n8n's credential manager
```

### 4. n8n Workflow Design

The Tenderland webhook workflow will consist of these nodes:

```mermaid
flowchart LR
    A[Webhook Trigger] --> B[Set Node - Extract Fields]
    B --> C{Has File URLs?}
    C -->|Yes| D[HTTP Request - Download Files]
    D --> E[S3 Upload - Beget S3]
    E --> F[SQLite - Save Metadata + S3 Path]
    C -->|No| F
    F --> G[Respond to Webhook - 200 OK]
```

**Node breakdown:**

| Node | Type | Purpose |
|------|------|---------|
| Webhook Trigger | Webhook | Listens for POST from Tenderland at `/webhook/tenderland` |
| Extract Fields | Set / Code | Parses the incoming JSON, extracts tender ID, title, description, dates, file URLs |
| Has File URLs? | IF | Checks if the payload contains downloadable file URLs |
| Download Files | HTTP Request | Downloads each file from the provided URLs |
| S3 Upload | AWS S3 | Uploads files to Beget S3 bucket with a structured key like `tenders/TENDER_ID/filename.ext` |
| Save Metadata | SQLite | Inserts a row into the `tenders` table with metadata and S3 file references |
| Respond to Webhook | Respond to Webhook | Returns 200 OK to Tenderland so it knows delivery succeeded |

### 5. SQLite Schema for Tender Data

```sql
CREATE TABLE IF NOT EXISTS tenders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tender_id TEXT UNIQUE,
    title TEXT,
    description TEXT,
    source_url TEXT,
    published_date TEXT,
    deadline_date TEXT,
    s3_file_paths TEXT,
    raw_json TEXT,
    received_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

- `tender_id`: Unique identifier from Tenderland
- `s3_file_paths`: Comma-separated or JSON array of S3 paths for associated files
- `raw_json`: Full original webhook payload for future reference

### 6. Beget S3 Configuration in n8n

S3-compatible storage credentials will be configured in n8n's Credential Manager:
- **Service Endpoint**: `https://s3.ru1.storage.beget.cloud`
- **Access Key ID**: From Beget S3 credentials
- **Secret Access Key**: From Beget S3 credentials
- **Bucket Name**: `8842b0d3741b-bitrixs3`
- **Region**: `ru1`

The S3 node in n8n supports S3-compatible storage. Use these specific Beget S3 settings:

| Setting | Value |
|---------|-------|
| **S3 Endpoint** | `https://s3.ru1.storage.beget.cloud` |
| **Bucket Name** | `8842b0d3741b-bitrixs3` |
| **Region** | `ru1` |
| **Path Style** | `https://s3.ru1.storage.beget.cloud/8842b0d3741b-bitrixs3` |
| **Virtual Hosted Style** | `https://8842b0d3741b-bitrixs3.s3.ru1.storage.beget.cloud` |
| **Force Path Style** | `true` (recommended for S3-compatible providers) |

In n8n, use the **AWS S3** node with a custom endpoint. Set "Force Path Style" to true so it uses `s3.ru1.storage.beget.cloud/BUCKET` rather than `BUCKET.s3.ru1.storage.beget.cloud`.

---

## Resource Considerations

With 1 CPU core and 2 GB RAM, resource management is important:

| Component | Estimated RAM | Notes |
|-----------|---------------|-------|
| OS + system | ~300 MB | Ubuntu minimal |
| Docker engine | ~100 MB | Daemon overhead |
| n8n container | ~500-800 MB | Depends on workflow complexity |
| nginx container | ~20 MB | Very lightweight |
| SQLite | ~10 MB | In-process, minimal overhead |
| **Total** | **~930-1230 MB** | Leaves ~800 MB buffer |

**Recommendations:**
- Set Docker memory limits to prevent OOM kills
- Configure n8n to prune execution history older than 7 days to save disk space
- Monitor disk usage since 15 GB NVMe is limited; large tender files should go to S3, not local storage

---

## Security Considerations

1. **Basic Auth**: n8n will be protected with username/password via `N8N_BASIC_AUTH`
2. **Webhook Security**: The Tenderland webhook endpoint should ideally verify requests using a shared secret or HMAC signature. Check if Tenderland supports webhook signing.
3. **S3 Credentials**: Stored in n8n's encrypted credential store, never in environment variables or code
4. **Firewall**: Only ports 80 and 443 should be open. Port 5678 should NOT be exposed publicly.
5. **`.env` file**: Must be in `.gitignore` to prevent credential leaks

---

## Implementation Steps

### Phase 1: Repository Setup
1. Create `.gitignore` with entries for `.env`, `data/`, `db/`, and Docker volumes
2. Create `.env.example` with all required variables (without actual values)
3. Create `README.md` with setup and deployment instructions

### Phase 2: Docker Infrastructure
4. Write `docker-compose.yml` with n8n and nginx services
5. Write `nginx/nginx.conf` with reverse proxy configuration
6. Create placeholder directories: `data/`, `db/`, `workflows/`

### Phase 3: VM Deployment
7. Clone the repo on the Beget VM
8. Copy `.env.example` to `.env` and fill in actual values
9. Run `docker compose up -d` to start services
10. Verify n8n is accessible at https://lienaklefulon.beget.app/
11. Set up n8n user account on first login

### Phase 4: n8n Workflow Configuration
12. Add Beget S3 credentials in n8n Credential Manager (using S3-compatible endpoint)
13. Add SQLite connection pointing to `/home/node/tender-db/tenders.db`
14. Build the Tenderland webhook workflow with all nodes described above
15. Export the workflow JSON and save to `workflows/tenderland-webhook.json` in the repo
16. Activate the workflow

### Phase 5: Testing and Validation
17. Send a test webhook POST to `/webhook/tenderland` with sample Tenderland payload
18. Verify the data appears in SQLite
19. Verify files are uploaded to S3
20. Verify the webhook returns 200 OK
21. Configure Tenderland to send webhooks to `https://lienaklefulon.beget.app/webhook/tenderland`

### Phase 6: Operational Hardening
22. Configure n8n execution history pruning (keep 7 days)
23. Set up a simple cron job on the VM to back up the SQLite database to S3 weekly
24. Test container restart behavior with `docker compose restart`

---

## Open Questions / Risks

| Item | Description | Impact |
|------|-------------|--------|
| SSL Handling | Need to verify if Beget handles SSL for `.beget.app` domains or if we need to manage certificates ourselves | Affects nginx vs Caddy choice |
| Tenderland Payload Schema | Need the exact JSON structure from Tenderland webhooks to build the workflow correctly | Blocks workflow node configuration |
| Webhook Authentication | Does Tenderland support webhook signing/secrets? | Security risk if not |
| File Size | How large are tender document files? Large files may hit n8n memory limits on a 2GB VM | May need streaming or chunked upload |
| Disk Space | 15 GB is limited; need to ensure all large files go to S3 and local storage stays clean | Risk of running out of disk |
| Beget S3 Compatibility | **Resolved** -- endpoint `s3.ru1.storage.beget.cloud`, region `ru1`, bucket `8842b0d3741b-bitrixs3` | Use Force Path Style in n8n S3 node |

---

## Alternatives Considered

**Why Docker Compose over bare npm install?**
- Easier to manage, update, and reproduce
- Better isolation from the host OS
- Simple rollback by changing image tags
- Slightly higher memory overhead, but acceptable for this use case

**Why nginx over Caddy?**
- Lighter resource footprint
- More widely documented
- If Beget handles SSL, we only need basic proxying which nginx handles well
- If SSL is needed, switching to Caddy is straightforward since it handles Let's Encrypt automatically

**Why SQLite over PostgreSQL for tender data?**
- Much lower resource usage (critical with 2 GB RAM)
- No additional container needed
- Sufficient for write-light, read-occasional workloads like storing webhook data
- Can migrate to PostgreSQL later if needed
