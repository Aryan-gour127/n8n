# 12 - Customer Support Ticket Triage & Routing

Automated commercial support workflow that classifies incoming customer tickets by category, urgency, and sentiment, escalates P1 issues to Slack, and drafts a first-response reply.

## Flow

1. **Webhook** — Receives support ticket payload from Zendesk, Intercom, Freshdesk, or web forms.
2. **AI Ticket Triage** — Classifies `category`, `priority` (`P1`-`P4`), `sentiment`, `summary`, and `suggested_reply`.
3. **Urgent Priority Check** — Checks if ticket is `P1` or `negative` urgent escalation.
4. **Slack Escalation** — Alerts on-call support channel for urgent tickets.
5. **Update Helpdesk** — Posts tags, priority, and draft reply back to your helpdesk API.
6. **Response** — Returns triage output to the caller.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Ticket Triage**.
3. Replace `YOUR_SLACK_WEBHOOK_URL` and `YOUR_HELPDESK_API_URL` placeholders.
4. Test with a sample ticket payload before activating.

> Commercial starter template — review escalation thresholds and auto-reply policies before production use.
