# Business Guide — 12: Customer Support Ticket Triage & Routing

## Best For
Support and CX teams routing incoming tickets and drafting first responses.

## How It Works
1. **Webhook** receives `POST /webhook/support-ticket-triage`.
2. **AI Ticket Triage** classifies `category`, `priority` (`P1`–`P4`), `sentiment`, `summary`, and `suggested_reply`.
3. **Urgent Priority Check** checks if `priority == "P1"`:
   - **True**: Sends **Slack Escalation** → **Update Helpdesk** → **Response**.
   - **False**: Goes directly to **Update Helpdesk** → **Response**.

## Quick Setup
1. Attach your Chat Model credential to **AI Ticket Triage**.
2. Replace `YOUR_SLACK_WEBHOOK_URL` in **Slack Escalation**.
3. Replace `YOUR_HELPDESK_API_URL` in **Update Helpdesk**.

## Test Payload
```json
{
  "ticket_id": "TCK-8841",
  "customer_email": "buyer@company.com",
  "subject": "Checkout returning 500 error",
  "message": "Customers cannot complete checkout since 09:00 UTC."
}
```
