# 01 — Deployment & Hosting Guide

How to run these n8n templates for your business or organization.

## 1. Pick a Hosting Option

- **n8n Cloud**: Easiest setup. No servers to manage, built-in HTTPS and upgrades.
- **Self-Hosted (Docker)**: Best for data privacy and unlimited runs on your own server.

## 2. Simple Docker Setup (Production)

Use PostgreSQL instead of SQLite for reliability:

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
    volumes:
      - n8n_data:/home/node/.n8n
```

## 3. Import Any Template

1. Open n8n → **Workflows** → **Import from File**.
2. Choose `workflow.json` from any folder (`01`–`25`).
3. Keep it **Inactive** until you add credentials and test it once manually.

## 4. Backups

- Back up your PostgreSQL database daily.
- Save `N8N_ENCRYPTION_KEY` in a password manager or secret vault (required to decrypt saved credentials).
