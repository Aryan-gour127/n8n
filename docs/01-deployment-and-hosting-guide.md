# 01 — Deployment & Hosting Guide for Businesses and Organizations

This guide explains how any business, agency, SaaS team, or organization can deploy and run the n8n templates in this repository reliably in production.

---

## 1. Choose Your Hosting Model

| Option | Best For | Pros | Considerations |
|---|---|---|---|
| **n8n Cloud** | Small–Mid businesses, non-ops teams | Zero server maintenance, managed SSL, automatic upgrades | Execution-based pricing; data resides in n8n Cloud regions |
| **Self-Hosted Docker (Single Node)** | Agencies, startups, internal IT | Full data residency, unlimited executions, custom packages | Requires VPS/VM management and backups |
| **Self-Hosted Queue Mode (Redis + Workers)** | High-volume enterprises | Horizontal scaling, isolated webhook & worker processes | Requires Redis, PostgreSQL, and container orchestration |

---

## 2. Recommended Production Stack (Self-Hosted)

For commercial workloads, avoid SQLite in production. Use:

- **Database**: PostgreSQL 15+
- **Reverse Proxy**: Caddy, Nginx, or Traefik with TLS (HTTPS)
- **Queue Backend** (for high concurrency): Redis
- **Secrets Management**: Environment variables injected via Docker Secrets, AWS Secrets Manager, or Vault

### Minimal `docker-compose.yml` Example

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=n8n.yourcompany.com
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://n8n.yourcompany.com/
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - EXECUTIONS_DATA_PRUNE=true
      - EXECUTIONS_DATA_MAX_AGE=168
    volumes:
      - n8n_data:/home/node/.n8n
```

---

## 3. Importing a Template

1. Open your n8n workspace (**Workflows → Import from File**).
2. Select `workflow.json` from any template folder (`01`–`25`).
3. Keep the workflow **Inactive** until all credentials, URLs, and test payloads are verified.
4. Tag workflows by department (e.g., `finance`, `sales`, `hr`, `support`) for governance.

---

## 4. Backup & Disaster Recovery

- Back up the **PostgreSQL database** daily.
- Back up `N8N_ENCRYPTION_KEY` in a secure password/secret vault — without it, stored credentials cannot be decrypted.
- Export production workflows to Git regularly so changes are version-controlled.
