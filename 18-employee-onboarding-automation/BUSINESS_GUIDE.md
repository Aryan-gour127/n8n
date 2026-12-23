# Business Guide — 18: Employee Onboarding Automation

## Best For
HR, People Ops, and IT teams automating new-hire checklists, IT requests, and welcome emails.

## How It Works
1. **Webhook** receives `POST /webhook/new-hire-onboarding` (`name`, `email`, `role`, `start_date`).
2. **AI Onboarding Planner** generates `welcome_email_subject`, `welcome_email_body`, `it_access_recommendations`, and `onboarding_checklist`.
3. In parallel, **Notify IT Provisioning** alerts IT on Slack and **Create HR Onboarding Tasks** sends the checklist.
4. **Send Welcome Email** sends the welcome email to `body.email`.

## Quick Setup
1. Attach your Chat Model credential to **AI Onboarding Planner**.
2. Replace `YOUR_IT_SLACK_WEBHOOK_URL`, `YOUR_PM_TASKS_WEBHOOK_URL`, and `YOUR_EMAIL_API_URL`.

## Test Payload
```json
{
  "name": "Jordan Lee",
  "email": "jordan.lee@yourcompany.com",
  "role": "Senior Backend Engineer",
  "start_date": "2027-01-11"
}
```
