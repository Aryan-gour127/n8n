# 16 - Meeting Transcript to CRM & Action Items

Automated commercial productivity workflow that turns sales or client meeting transcripts into executive summaries, CRM deal notes, and tracked action items in Slack and your project management tool.

## Flow

1. **Webhook** — Receives meeting transcript payload from Zoom, Google Meet, Gong, or Fireflies.
2. **AI Meeting Summarizer** — Extracts `executive_summary`, `client_objections`, `decisions`, `action_items` (with owner & due date), and `deal_sentiment`.
3. **Update CRM Deal Notes** — Logs the structured summary and sentiment on the associated CRM deal.
4. **Create PM Tasks** — Sends extracted action items to your project management webhook (Linear / Jira / Asana).
5. **Slack Recap** — Posts the meeting recap to the account team channel.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Meeting Summarizer**.
3. Replace `YOUR_CRM_DEAL_API_URL`, `YOUR_PM_TASKS_WEBHOOK_URL`, and `YOUR_SLACK_WEBHOOK_URL` placeholders.
4. Test with a sample transcript payload before activating.

> Commercial starter template — review sensitive client recording policies before production use.
