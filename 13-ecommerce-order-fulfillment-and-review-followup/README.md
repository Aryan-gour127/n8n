# 13 - E-Commerce Order Fulfillment & Review Follow-Up

Automated commercial e-commerce workflow that triggers when an order is fulfilled, drafts a personalized thank-you and review request, sends the customer email, and logs the follow-up in your CRM.

## Flow

1. **Webhook** — Receives order fulfillment event from Shopify, WooCommerce, or Stripe.
2. **Format Order Data** — Normalizes customer name, email, order ID, and purchased items.
3. **AI Personalized Follow-Up** — Generates a warm, brand-aligned thank-you message and review request tailored to the items purchased.
4. **Send Email** — Dispatches the follow-up message via your email service API.
5. **Log to CRM** — Records the outreach event on the customer profile.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Personalized Follow-Up**.
3. Replace `YOUR_EMAIL_API_URL` and `YOUR_CRM_WEBHOOK_URL` placeholders.
4. Test with a sample order payload before activating.

> Commercial starter template — comply with regional marketing consent rules (GDPR/CAN-SPAM) before production use.
