# Business Adoption Guide — 12: Customer Support Ticket Triage & Routing

## Who Should Use This
- **SaaS & E-Commerce Support Teams** reducing first-response SLA
- **Managed Service Providers (MSPs)** routing urgent P1 incidents
- **Customer Experience (CX) Ops** tracking ticket sentiment trends

## Sample Input Payload (`POST /webhook/support-ticket-triage`)
```json
{
  "ticket_id": "TCK-8841",
  "customer_email": "buyer@enterprise.com",
  "subject": "Production checkout returning 500 error",
  "message": "Our entire team is blocked from completing checkout since 09:00 UTC."
}
```

## Configuration for Your Organization
1. **Categories & SLAs**: Edit the prompt in `AI Ticket Triage` to match your exact support queues (e.g., `billing`, `api`, `enterprise-onboarding`).
2. **Escalation Rules**: In `Urgent Priority Check`, expand conditions if you also want to escalate `negative` sentiment VIP accounts.
3. **Helpdesk Sync**: Replace `YOUR_HELPDESK_API_URL` with Zendesk, Intercom, Freshdesk, or Jira Service Management.

## Governance & Controls
- Use `suggested_reply` as an **agent draft** rather than auto-sending until QA accuracy exceeds 95%.
- Strip payment card numbers or sensitive credentials before LLM processing.
