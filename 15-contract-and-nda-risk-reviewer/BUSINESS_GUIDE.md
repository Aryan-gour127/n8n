# Business Guide — 15: Contract & NDA Risk Reviewer

## Best For
Legal, procurement, and deal-desk teams pre-screening NDAs and vendor contracts.

## How It Works
1. **Webhook** receives `POST /webhook/contract-risk-review` with `body.contract_text`.
2. **AI Contract Risk Analyzer** extracts `risk_level`, `counterparty`, `governing_law`, `auto_renewal`, `liability_cap`, `red_flags`, and `redline_suggestions`.
3. **Slack Legal Alert** posts the risk level and counterparty to Slack, and **Response** returns the full JSON report.

## Quick Setup
1. Attach your Chat Model credential to **AI Contract Risk Analyzer**.
2. Replace `YOUR_SLACK_WEBHOOK_URL` in **Slack Legal Alert**.
3. Update the prompt in **AI Contract Risk Analyzer** with your company's liability and governing-law rules.

## Test Payload
```json
{
  "contract_text": "This Agreement with GlobalTech Corp auto-renews for 12 months unless 90 days notice is given. Vendor liability is uncapped."
}
```
