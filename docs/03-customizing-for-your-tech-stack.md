# 03 — Customizing for Your Tools

Every template uses standard n8n nodes so you can connect your company's existing apps in minutes.

## 1. Swap Placeholder URLs

| Placeholder | Replace With |
|---|---|
| `YOUR_SLACK_WEBHOOK_URL` | Your Slack Incoming Webhook or Microsoft Teams webhook |
| `YOUR_EMAIL_API_URL` | SendGrid, Postmark, Resend, or replace with n8n's **Gmail** / **Outlook** node |
| `YOUR_CRM_API_URL` | HubSpot, Salesforce, Pipedrive, or Zoho CRM |
| `YOUR_ACCOUNTING_API_URL` | QuickBooks, Xero, Zoho Books, or Google Sheets |
| `YOUR_HELPDESK_API_URL` | Zendesk, Intercom, Freshdesk, or Jira Service Management |
| `YOUR_PM_TASKS_WEBHOOK_URL` | Linear, Jira, Asana, ClickUp, or Notion |

## 2. Choose Your AI Model

- **Templates `11`–`20`**: Attach any Chat Model sub-node (OpenAI, Google Gemini, Anthropic Claude, or Ollama) to the `chainLlm` node.
- **Templates `21`–`25`**: Already wired to **Google Gemini Chat Model** (`models/gemini-2.5-flash`). You only need to add your Google Gemini API key.
