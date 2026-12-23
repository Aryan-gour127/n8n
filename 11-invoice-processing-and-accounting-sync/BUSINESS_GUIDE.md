# Business Guide — 11: Invoice Processing & Accounting Sync

## Best For
Finance teams, bookkeepers, and SMBs automating vendor bill intake.

## How It Works
1. **Webhook** receives `POST /webhook/invoice-intake`.
2. **AI Invoice Extractor** extracts `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `subtotal`, `tax_amount`, `total_amount`, and `line_items`.
3. **High Value Check** checks if `total_amount > 1000`:
   - **True**: Sends **Slack Approval Alert** → **Response**.
   - **False**: Sends data to **Sync to Accounting** → **Response**.

## Quick Setup
1. Attach your Chat Model credential to **AI Invoice Extractor**.
2. Replace `YOUR_SLACK_WEBHOOK_URL` in **Slack Approval Alert**.
3. Replace `YOUR_ACCOUNTING_API_URL` in **Sync to Accounting**.
4. Adjust `1000` in **High Value Check** to match your approval limit.

## Test Payload
```json
{
  "vendor_name": "Acme Cloud",
  "invoice_text": "Invoice #INV-104 | Date: 2026-12-01 | Due: 2026-12-31 | Hosting: $1,250 | Tax: $100 | Total: $1,350"
}
```
