# 18 - Employee Onboarding Automation

Automated commercial HR & IT operations workflow that triggers on a new hire event, generates a role-specific 30-60-90 day onboarding plan and welcome email, notifies IT for provisioning, and creates onboarding tasks.

## Flow

1. **Webhook** — Receives new hire details (name, email, role, department, start_date, manager) from HRIS (BambooHR / Gusto / Rippling).
2. **AI Onboarding Planner** — Generates a personalized welcome email and a structured 30-60-90 day onboarding checklist tailored to the role.
3. **Notify IT Provisioning** — Sends an account & hardware provisioning request to your IT Slack channel.
4. **Create HR Onboarding Tasks** — Pushes the generated checklist to your project management / HR task system.
5. **Send Welcome Email** — Sends the personalized welcome email to the new employee.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Onboarding Planner**.
3. Replace `YOUR_IT_SLACK_WEBHOOK_URL`, `YOUR_PM_TASKS_WEBHOOK_URL`, and `YOUR_EMAIL_API_URL` placeholders.
4. Test with a sample new-hire payload before activating.

> Commercial starter template — verify IT access-control policies and HR data privacy before production use.
