# 17 - Competitor Pricing & Market Monitor

Automated commercial competitive-intelligence workflow that runs on a weekly schedule, fetches competitor pricing pages, extracts plans and tiers with AI, and alerts leadership on Slack.

## Flow

1. **Schedule Trigger** — Runs automatically every week (configurable cron/interval).
2. **Fetch Competitor Page** — Downloads the target competitor pricing page HTML.
3. **Extract Pricing Text** — Strips HTML tags into clean readable text.
4. **AI Pricing Analyzer** — Extracts plans, pricing tiers, billing cadence, key features, and strategic positioning notes.
5. **Slack Market Alert** — Sends the structured competitive digest to your `#market-intel` or `#product` channel.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Pricing Analyzer**.
3. Replace `YOUR_COMPETITOR_PRICING_URL` and `YOUR_SLACK_WEBHOOK_URL` placeholders.
4. Run manually to verify extraction before enabling the schedule.

> Commercial starter template — respect target website terms of service and robots.txt policies.
