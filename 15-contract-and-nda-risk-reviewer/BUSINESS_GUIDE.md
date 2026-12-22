# Business Adoption Guide — 15: Contract & NDA Risk Reviewer

## Who Should Use This
- **Deal-Desk & Procurement Teams** pre-screening vendor MSAs and NDAs
- **Legal Ops & General Counsel** accelerating first-pass redline triage
- **Founders & Agencies** reviewing client service agreements

## Sample Input Payload (`POST /webhook/contract-risk-review`)
```json
{
  "counterparty": "GlobalTech Corp",
  "contract_text": "This Agreement shall automatically renew for successive 12-month terms unless notice is given 90 days prior. Vendor liability shall be uncapped for all claims..."
}
```

## Configuration for Your Organization
1. **Legal Playbook**: Update the `AI Contract Risk Analyzer` prompt with your company's approved governing law, liability cap (e.g., 12 months of fees), and auto-renewal policy.
2. **PDF Intake**: Optionally prepend an `Extract from File` (PDF) node if uploading raw contract PDFs.
3. **Slack Escalation**: Point `Slack Legal Alert` to `#legal-review` or `#deal-desk`.

## Governance & Controls
- **Zero Data Retention**: Use an enterprise LLM endpoint with zero-data-retention guarantees for confidential contracts.
- **Human Sign-Off**: Treat AI output as a triage aid; final approval must come from qualified legal counsel.
