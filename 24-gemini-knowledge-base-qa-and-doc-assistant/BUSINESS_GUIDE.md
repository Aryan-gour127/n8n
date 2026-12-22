# Business Adoption Guide — 24: Gemini Knowledge Base Q&A & Doc Assistant

## Who Should Use This
- **Internal IT, HR & Ops Helpdesks** answering employee policy questions
- **SaaS Support Teams** deflecting repetitive Tier-1 documentation questions
- **Universities, Non-Profits & Member Organizations** powering grounded FAQ bots

## Sample Input Payload (`POST /webhook/gemini-kb-qa`)
```json
{
  "question": "What is our travel meal per-diem limit?",
  "context_docs": [
    { "title": "Travel Policy v3", "content": "Employees may expense up to $75/day for meals during business travel." }
  ]
}
```

## Configuration for Your Organization
1. **Gemini Credential**: Attach your Google Gemini API credential to `Google Gemini Chat Model`.
2. **Retrieval Step**: Before `Gemini Grounded QA`, add a Notion, Confluence, Google Drive, or Vector Store search node to populate `context_docs`.
3. **Escalation Channel**: Point `Slack Human Escalation` to `#ask-ops` or `#it-help`.

## Governance & Controls
- Keep `temperature` at `0.1` to prevent hallucinated policies.
- Monitor low-confidence escalations weekly to identify missing documentation.
