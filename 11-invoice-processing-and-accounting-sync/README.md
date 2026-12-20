# 11 - Invoice Processing & Accounting Sync

Automated commercial workflow for extracting structured line items and totals from incoming vendor invoices, flagging high-value approvals, and syncing records to your accounting system.

## Flow

1. **Webhook** — Receives invoice payload or PDF metadata from email parser / upload portal.
2. **AI Invoice Extractor** — Extracts vendor name, invoice number, dates, currency, line items, tax, and total as structured JSON.
3. **High Value Check** — Routes invoices over `1000` for manager approval via Slack.
4. **Sync to Accounting** — Sends normalized invoice data to your accounting API (QuickBooks / Xero / ERP webhook).
5. **Response** — Returns processing status and extracted invoice summary.

## Setup

1. Import `workflow.json` into n8n.
2. Configure your LLM credentials on the **AI Invoice Extractor** node.
3. Replace `YOUR_SLACK_WEBHOOK_URL` and `YOUR_ACCOUNTING_API_URL` placeholders.
4. Test with a sample POST request before activating.

> Commercial starter template — review tax, currency, and approval rules before production use.
