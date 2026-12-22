# Business Adoption Guide — 20: Executive KPI & Revenue Digest

## Who Should Use This
- **Founders, CEOs & CFOs** receiving automated Monday morning revenue briefings
- **RevOps & Finance Teams** consolidating billing + CRM pipeline metrics
- **Non-Profit & Agency Directors** tracking weekly donations or retainer pipeline

## Configuration for Your Organization
1. **Billing Data**: Point `Fetch Revenue KPIs` to Stripe, Chargebee, Paddle, or your internal BI API.
2. **CRM Pipeline**: Point `Fetch CRM Pipeline` to HubSpot, Salesforce, or Pipedrive deals endpoint.
3. **Distribution**: Replace `YOUR_SLACK_WEBHOOK_URL` (`#leadership`) and `YOUR_LEADERSHIP_EMAIL`.
4. **Schedule**: Configure `Schedule Trigger` to run every Monday at `08:00` in your headquarters timezone.

## Governance & Controls
- Use read-only API keys for billing and CRM endpoints.
- Restrict `#leadership` Slack channel membership if revenue figures are confidential.
