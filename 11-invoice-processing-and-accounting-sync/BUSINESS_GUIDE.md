# Business Adoption Guide — 11: Invoice Processing & Accounting Sync

## Who Should Use This
- **SMBs & Startups** automating AP (Accounts Payable) intake
- **Accounting Firms & Bookkeepers** processing multi-client vendor bills
- **Operations Teams** enforcing spend approval thresholds

## Sample Input Payload (`POST /webhook/invoice-intake`)
```json
{
  "vendor_name": "Acme Cloud Hosting",
  "invoice_text": "Invoice #INV-2026-0412 | Date: 2026-12-01 | Due: 2026-12-31 | Cloud Hosting: $1,250.00 | Tax: $100.00 | Total: $1,350.00"
}
```

## Configuration for Your Organization
1. **LLM Node**: Attach your organization's OpenAI, Anthropic, or Gemini Chat Model to `AI Invoice Extractor`.
2. **Approval Threshold**: In `High Value Check`, adjust `1000` to match your company's PO/approval policy (e.g., `$500` or `$5,000`).
3. **ERP Integration**: Point `Sync to Accounting` to QuickBooks Online, Xero, NetSuite, or an internal Google Sheet/database.
4. **Slack Approvals**: Replace `YOUR_SLACK_WEBHOOK_URL` with your `#finance-approvals` webhook.

## Governance & Controls
- Keep human approval enabled for invoices above your threshold or from first-time vendors.
- Store raw PDFs in immutable cloud storage (S3/Google Drive) for tax audit compliance.
