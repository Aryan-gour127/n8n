# 04 — Testing, Monitoring & Error Handling

Before turning on any automation for live customers or financial records, follow this operational checklist.

---

## 1. Staging & Sample Payloads

1. Use n8n's **Listen for Test Event** on Webhook nodes and send a sample `POST` request using `curl` or Postman.
2. **Pin Data** on the trigger node while iterating on prompts and downstream mappings so you do not repeatedly hit external APIs.
3. Verify edge cases:
   - Missing optional fields (e.g., missing phone number or tax line)
   - Non-English text or unexpected currency formats
   - Oversized payloads or long transcripts

---

## 2. Retries & Rate Limits

On every **HTTP Request** node calling third-party APIs (CRM, Slack, GitHub, Accounting):
- Enable **Retry On Fail** (recommended: 3 tries, 2000–5000 ms wait).
- Configure **Timeout** (e.g., 15,000 ms) so hung external endpoints do not stall workers.

---

## 3. Global Error Workflow

Create a dedicated **Error Trigger** workflow in n8n:
1. Trigger: `Error Trigger`
2. Action: Send alert to `#ops-alerts` (Slack/Teams) or PagerDuty with:
   - Workflow name
   - Failed node name
   - Execution URL
   - Error message
3. Assign this Error Workflow in **Workflow Settings → Error Workflow** for every production template.

---

## 4. Measuring Business ROI

Track these operational metrics monthly:
- **Hours Saved**: Manual minutes per task × successful executions
- **SLA / Response Time**: Time from ticket/lead creation to triage or first response
- **Accuracy / Override Rate**: Percentage of AI outputs accepted without human edits
