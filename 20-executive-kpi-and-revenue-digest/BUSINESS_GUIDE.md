# Business Guide — 20: Executive KPI & Revenue Digest

## Best For
Founders, CFOs, and RevOps teams sending weekly revenue and pipeline summaries to leadership.

## How It Works
1. **Schedule Trigger** runs every week (`weeksInterval: 1`).
2. **Fetch Revenue KPIs** and **Fetch CRM Pipeline** pull data in parallel and combine in **Merge Metrics**.
3. **AI Executive Briefing** produces `headline`, `key_wins`, `risks_or_anomalies`, and `recommended_actions`.
4. **Slack Leadership Digest** and **Email Stakeholders** deliver the briefing.

## Quick Setup
1. Replace `YOUR_BILLING_KPI_API_URL` and `YOUR_CRM_PIPELINE_API_URL` (use read-only API keys).
2. Attach your Chat Model credential to **AI Executive Briefing**.
3. Replace `YOUR_SLACK_WEBHOOK_URL`, `YOUR_EMAIL_API_URL`, and `YOUR_LEADERSHIP_EMAIL`.
