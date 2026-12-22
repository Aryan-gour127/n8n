# Business Adoption Guide — 14: B2B Sales CRM Enrichment & Outreach

## Who Should Use This
- **B2B SaaS Sales & SDR Teams** automating inbound lead research
- **Agencies & Consultancies** qualifying inbound RFP/contact form leads
- **RevOps Teams** keeping CRM firmographics clean

## Sample Input Payload (`POST /webhook/b2b-lead-enrichment`)
```json
{
  "name": "Alex Rivera",
  "email": "alex@northstarlogistics.io",
  "domain": "northstarlogistics.io",
  "source": "pricing_page_form"
}
```

## Configuration for Your Organization
1. **Enrichment Provider**: Replace `YOUR_ENRICHMENT_API_URL` with Clearbit, Apollo.io, People Data Labs, or HubSpot Breeze.
2. **ICP Scoring**: Update the `AI Outreach Drafter` prompt with your target industries, employee headcount, and value proposition.
3. **CRM & Slack**: Wire `Update CRM` to Salesforce/HubSpot/Pipedrive and `Slack Sales Alert` to `#inbound-leads`.

## Governance & Controls
- Route generated outreach to Slack for SDR approval before sending automated emails.
- Respect regional B2B outreach regulations (GDPR legitimate interest / CAN-SPAM).
