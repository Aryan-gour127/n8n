# 20 - Executive KPI & Revenue Digest

Automated commercial reporting workflow that runs on a weekly schedule, pulls revenue and pipeline metrics from Stripe and your CRM, generates an executive briefing with AI, and delivers it to leadership on Slack and email.

## Flow

1. **Schedule Trigger** — Runs weekly (configurable day and time).
2. **Fetch Revenue KPIs** — Retrieves weekly MRR/revenue summary from your billing API (Stripe / Chargebee).
3. **Fetch CRM Pipeline** — Retrieves open pipeline, won deals, and churn signals from your CRM API.
4. **AI Executive Briefing** — Synthesizes metrics into an executive summary highlighting wins, risks, anomalies, and recommended actions.
5. **Slack Leadership Digest** — Posts the briefing to `#leadership`.
6. **Email Stakeholders** — Sends the formatted digest to executive stakeholders.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Executive Briefing**.
3. Replace `YOUR_BILLING_KPI_API_URL`, `YOUR_CRM_PIPELINE_API_URL`, `YOUR_SLACK_WEBHOOK_URL`, and `YOUR_EMAIL_API_URL` placeholders.
4. Test manually before enabling the weekly schedule.

> Commercial starter template — verify financial metric definitions and access permissions before production use.
