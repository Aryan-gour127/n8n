# 14 - B2B Sales CRM Enrichment & Outreach

Automated commercial B2B sales workflow that enriches incoming leads with company data, generates tailored outreach copy, updates your CRM, and notifies the sales team for review.

## Flow

1. **Webhook** — Receives a new B2B lead (name, email, company domain).
2. **Enrich Company Data** — Queries a B2B enrichment API (Clearbit / Apollo / HubSpot) for company size, industry, and location.
3. **AI Outreach Drafter** — Crafts a personalized B2B outreach email and LinkedIn connection note based on the enriched profile.
4. **Update CRM** — Saves enriched firmographics and draft outreach to your CRM record.
5. **Slack Sales Alert** — Notifies the assigned sales rep with the lead score and draft for quick approval.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Outreach Drafter**.
3. Replace `YOUR_ENRICHMENT_API_URL`, `YOUR_CRM_API_URL`, and `YOUR_SLACK_WEBHOOK_URL` placeholders.
4. Test with a sample lead payload before activating.

> Commercial starter template — verify opt-in and B2B outreach compliance before production use.
