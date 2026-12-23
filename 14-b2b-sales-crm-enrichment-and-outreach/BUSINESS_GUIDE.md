# Business Guide — 14: B2B Sales CRM Enrichment & Outreach

## Best For
B2B sales teams enriching new inbound leads and drafting outreach.

## How It Works
1. **Webhook** receives `POST /webhook/b2b-lead-enrichment` with `body.domain` and `body.email`.
2. **Enrich Company Data** calls `YOUR_ENRICHMENT_API_URL?domain={{$json.body.domain}}`.
3. **AI Outreach Drafter** returns `icp_fit_score`, `email_subject`, `email_body`, and `linkedin_note`.
4. **Update CRM** saves the lead, enrichment, and outreach, then **Slack Sales Alert** notifies your team.

## Quick Setup
1. Replace `YOUR_ENRICHMENT_API_URL` in **Enrich Company Data**.
2. Attach your Chat Model credential to **AI Outreach Drafter**.
3. Replace `YOUR_CRM_API_URL` in **Update CRM** and `YOUR_SLACK_WEBHOOK_URL` in **Slack Sales Alert**.

## Test Payload
```json
{
  "name": "Alex Rivera",
  "email": "alex@northstarlogistics.io",
  "domain": "northstarlogistics.io"
}
```
