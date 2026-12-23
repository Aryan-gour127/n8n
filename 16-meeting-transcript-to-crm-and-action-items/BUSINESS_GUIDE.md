# Business Guide — 16: Meeting Transcript to CRM & Action Items

## Best For
Sales, account management, and delivery teams turning call transcripts into CRM notes and tasks.

## How It Works
1. **Webhook** receives `POST /webhook/meeting-transcript-sync` with `body.deal_id` and `body.transcript`.
2. **AI Meeting Summarizer** extracts `executive_summary`, `deal_sentiment`, `client_objections`, `decisions`, and `action_items`.
3. In parallel, **Update CRM Deal Notes** logs the summary/sentiment and **Create PM Tasks** sends `action_items`.
4. **Slack Recap** posts the summary to Slack.

## Quick Setup
1. Attach your Chat Model credential to **AI Meeting Summarizer**.
2. Replace `YOUR_CRM_DEAL_API_URL`, `YOUR_PM_TASKS_WEBHOOK_URL`, and `YOUR_SLACK_WEBHOOK_URL`.

## Test Payload
```json
{
  "deal_id": "DEAL-4491",
  "transcript": "Client: We need SSO before Q1. Let's schedule a security review next Tuesday."
}
```
