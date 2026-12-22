# Business Adoption Guide — 18: Employee Onboarding Automation

## Who Should Use This
- **HR & People Ops Teams** standardizing Day-1 readiness
- **IT & Security Admins** automating hardware/SaaS provisioning tickets
- **Engineering & Sales Managers** generating 30-60-90 day ramp plans

## Sample Input Payload (`POST /webhook/new-hire-onboarding`)
```json
{
  "name": "Jordan Lee",
  "email": "jordan.lee@yourcompany.com",
  "role": "Senior Backend Engineer",
  "department": "Engineering",
  "start_date": "2027-01-11"
}
```

## Configuration for Your Organization
1. **HRIS Trigger**: Connect webhooks from BambooHR, Gusto, Rippling, Workday, or HiBob.
2. **IT Provisioning**: Point `Notify IT Provisioning` to `#it-onboarding` or your Jira Service Management / Okta provisioning webhook.
3. **Welcome Email**: Replace `YOUR_EMAIL_API_URL` with your corporate Gmail / Microsoft 365 / SendGrid integration.

## Governance & Controls
- Never auto-provision admin privileges without IT manager sign-off.
- Keep employee personal details (home address, compensation) out of LLM prompts.
