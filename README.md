# n8n Tenderland Webhook -- Beget VM Deployment

Self-hosted [n8n](https://n8n.io/) instance on a Beget VM that receives webhook data from [Tenderland](https://tenderland.ru/), downloads tender documents, stores files on Beget S3, and persists tender metadata in SQLite.

## Architecture

```
Tenderland --> HTTPS webhook --> nginx (port 80) --> n8n (port 5678)
                                                       |
                                                       +--> Download files
                                                       +--> Upload to Beget S3
                                                       +--> Save metadata to SQLite
```

## Prerequisites

- Ubuntu 22.04 VM with Docker and Docker Compose installed
- Domain pointed at the VM (e.g., `lienaklefulon.beget.app`)
- Beget S3 bucket credentials (access key, secret key)
- Tenderland account with webhook integration enabled

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/presal33/test1.git
cd test1
```

### 2. Configure environment variables

```bash
cp .env.example .env
nano .env
```

Fill in the following values:

| Variable | Description |
|----------|-------------|
| `N8N_BASIC_AUTH_USER` | Username for the n8n editor UI |
| `N8N_BASIC_AUTH_PASSWORD` | Strong password for the n8n editor UI |
| `N8N_HOST` | Your domain (default: `lienaklefulon.beget.app`) |
| `WEBHOOK_URL` | Full HTTPS URL for webhooks |

### 3. Start the containers

```bash
docker compose up -d
```

### 4. Verify the deployment

```bash
# Check container status
docker compose ps

# Check n8n logs
docker compose logs -f n8n

# Check nginx logs
docker compose logs -f nginx
```

n8n should be accessible at `https://lienaklefulon.beget.app/`.

### 5. Configure n8n

1. Open the n8n editor in your browser
2. Create a user account on first login
3. Add **Beget S3 credentials** in Settings > Credentials:
   - Type: **AWS S3**
   - Endpoint: `https://s3.ru1.storage.beget.cloud`
   - Region: `ru1`
   - Bucket: `8842b0d3741b-bitrixs3`
   - Force Path Style: `true`
   - Access Key and Secret Key from your Beget S3 dashboard
4. Import the workflow from `workflows/tenderland-webhook.json` (if available), or build it manually following the plan in `plans/n8n-vm-deployment-plan.md`

### 6. Configure Tenderland

Point Tenderland's webhook URL to:

```
https://lienaklefulon.beget.app/webhook/tenderland
```

## Workflow Overview

The n8n workflow performs these steps:

1. **Webhook Trigger** -- receives POST from Tenderland at `/webhook/tenderland`
2. **Extract Fields** -- parses JSON, extracts tender ID, title, description, dates, file URLs
3. **Download Files** -- fetches files from URLs in the payload
4. **S3 Upload** -- uploads files to Beget S3 as `tenders/<TENDER_ID>/<filename>`
5. **Save Metadata** -- inserts a row into SQLite with metadata and S3 file references
6. **Respond 200 OK** -- confirms receipt to Tenderland

## File Structure

```
.
├── docker-compose.yml          # n8n + nginx services
├── .env.example                # Environment variable template
├── .env                        # Actual env vars (gitignored)
├── .gitignore
├── nginx/
│   └── nginx.conf              # Reverse proxy configuration
├── data/                       # n8n data volume mount (gitignored)
├── db/                         # SQLite tender DB volume mount (gitignored)
├── workflows/                  # Exported n8n workflow definitions
├── plans/
│   └── n8n-vm-deployment-plan.md  # Detailed deployment plan
└── README.md
```

## Common Operations

### Stop the services

```bash
docker compose down
```

### Restart the services

```bash
docker compose restart
```

### Update n8n to the latest version

```bash
docker compose pull n8n
docker compose up -d
```

### Back up the SQLite database

```bash
cp db/tenders.db db/tenders-backup-$(date +%Y%m%d).db
```

### View execution history

Open the n8n editor UI and navigate to Executions in the sidebar.

## Resource Limits

The VM has 1 CPU core and 2 GB RAM. The n8n container is limited to 1200 MB of memory. Execution history is pruned after 7 days to save disk space.

## Security Notes

- n8n editor UI is protected with basic auth (configure strong credentials in `.env`)
- Port 5678 is bound to `127.0.0.1` only -- not accessible from the internet
- S3 credentials are stored in n8n's encrypted credential manager, not in environment variables
- The `.env` file is gitignored to prevent credential leaks
