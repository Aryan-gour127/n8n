# 03 — Customizing Templates for Your Organization's Tech Stack

Every organization uses a different mix of CRM, ERP, helpdesk, and messaging tools. These templates use standard HTTP Request and LangChain nodes so you can swap integrations in minutes.

---

## 1. Replacing Placeholder Webhooks & APIs

| Placeholder in Templates | Common Business Replacements |
|---|---|
| `YOUR_SLACK_WEBHOOK_URL` | Slack Incoming Webhook, Microsoft Teams Workflow Webhook, Discord Webhook |
| `YOUR_EMAIL_API_URL` | SendGrid, Postmark, Amazon SES, Resend, or native Gmail / Microsoft Outlook nodes |
| `YOUR_CRM_API_URL` | HubSpot, Salesforce, Pipedrive, Zoho CRM, Attio |
| `YOUR_ACCOUNTING_API_URL` | QuickBooks Online, Xero, NetSuite, Zoho Books, Google Sheets |
| `YOUR_HELPDESK_API_URL` | Zendesk, Intercom, Freshdesk, Help Scout, Jira Service Management |
| `YOUR_PM_TASKS_WEBHOOK_URL` | Linear, Jira, Asana, ClickUp, Monday.com, Notion |

---

## 2. Swapping the AI / LLM Provider

- Templates `11`–`20` use `chainLlm` nodes where you can attach **any** Chat Model sub-node (OpenAI, Anthropic Claude, Google Gemini, Azure OpenAI, or Ollama for on-premise air-gapped environments).
- Templates `21`–`25` come pre-wired with **Google Gemini Chat Model** (`models/gemini-2.5-flash`). You can switch the model name to `models/gemini-2.5-pro` for complex reasoning tasks (e.g., legal or code review).

---

## 3. Adapting Prompts to Company Policies

Every AI node contains a clear system/user prompt. Customize it to reflect your organization:
- Add your **brand voice** and tone guidelines (support & marketing templates).
- Add your **chart of accounts** or **cost centers** (invoice & receipt templates).
- Add your **legal playbook** and **acceptable liability thresholds** (contract reviewer template).
- Add your **ICP (Ideal Customer Profile)** scoring rubric (B2B sales enrichment template).
