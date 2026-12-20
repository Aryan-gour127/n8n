# 19 - E-Commerce Abandoned Cart Recovery

Automated commercial revenue-recovery workflow that listens for abandoned checkout events, segments high-value carts for incentive offers, drafts personalized recovery copy with AI, and dispatches the email.

## Flow

1. **Webhook** — Receives abandoned cart payload (customer email, cart items, cart total, checkout URL).
2. **High Value Cart Check** — Checks if `cart_total` exceeds `100` to determine whether to include a VIP discount tier.
3. **AI Recovery Copywriter** — Generates a tailored recovery email subject and body referencing the exact items left behind.
4. **Send Recovery Email** — Dispatches the recovery email via your email provider API.
5. **Log Recovery Event** — Records the campaign touchpoint in your analytics/CRM webhook.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Recovery Copywriter**.
3. Replace `YOUR_EMAIL_API_URL` and `YOUR_ANALYTICS_WEBHOOK_URL` placeholders.
4. Test with a sample abandoned cart payload before activating.

> Commercial starter template — verify discount rules and email opt-in compliance before production use.
