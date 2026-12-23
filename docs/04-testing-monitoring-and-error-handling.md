# 04 — Testing & Error Handling

Quick checklist before turning on any workflow for live business use.

## 1. Test with Sample Data

1. Click **Execute Workflow** (or **Listen for Test Event** on a Webhook node).
2. Send a test `POST` request using `curl` or Postman with the sample JSON from that template's `BUSINESS_GUIDE.md`.
3. Check that each node outputs the expected fields before activating the workflow.

## 2. Turn On Retries

On every **HTTP Request** node:
- Enable **Retry On Fail** (3 tries, 3000 ms wait) so temporary network glitches do not drop orders, leads, or alerts.

## 3. Set Up an Error Alert

Create one small **Error Trigger** workflow in n8n:
1. Trigger: **Error Trigger**
2. Action: Send a Slack or email alert with the failed workflow name and error message.
3. In each production workflow, open **Settings → Error Workflow** and select it.
