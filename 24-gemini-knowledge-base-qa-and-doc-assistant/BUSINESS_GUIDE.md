# Business Guide — 24: Gemini Knowledge Base Q&A & Doc Assistant

## Best For
Internal IT/HR helpdesks and customer support teams answering questions strictly from company docs.

## How It Works
1. **Webhook** receives `POST /webhook/gemini-kb-qa` with `body.question` and `body.context_docs`.
2. **Gemini Grounded QA** (powered by **Google Gemini Chat Model**, `models/gemini-2.5-flash`) returns `answer`, `citations`, and `confidence` (`high|medium|low`).
3. **Low Confidence Check** checks if `confidence == "low"`:
   - **True**: Sends **Slack Human Escalation** → **Response**.
   - **False**: Goes directly to **Response**.

## Quick Setup
1. Add your Google Gemini API key to **Google Gemini Chat Model**.
2. Replace `YOUR_SLACK_WEBHOOK_URL` in **Slack Human Escalation**.

## Test Payload
```json
{
  "question": "What is our travel meal per-diem limit?",
  "context_docs": [
    { "title": "Travel Policy v3", "content": "Employees may expense up to $75/day for meals during business travel." }
  ]
}
```
