# Business Adoption Guide — 16: Meeting Transcript to CRM & Action Items

## Who Should Use This
- **Account Executives & Customer Success Managers** eliminating manual CRM note-taking
- **Project & Delivery Managers** turning client calls into tracked tasks
- **Consulting Firms** standardizing post-meeting recaps

## Sample Input Payload (`POST /webhook/meeting-transcript-sync`)
```json
{
  "deal_id": "DEAL-4491",
  "transcript": "AE: Thanks for joining. Client: We need SSO and SOC 2 before Q1. Let's schedule a security review with our CISO next Tuesday."
}
```

## Configuration for Your Organization
1. **Transcript Source**: Connect webhooks from Zoom, Google Meet, Microsoft Teams, Gong, or Fireflies.ai.
2. **CRM Deal Update**: Replace `YOUR_CRM_DEAL_API_URL` with HubSpot Deals, Salesforce Opportunities, or Pipedrive.
3. **Task Management**: Point `Create PM Tasks` to Linear, Jira, Asana, or ClickUp.

## Governance & Controls
- Ensure meeting participants are notified when calls are recorded and transcribed.
- Restrict access to sensitive deal-risk alerts in Slack.
