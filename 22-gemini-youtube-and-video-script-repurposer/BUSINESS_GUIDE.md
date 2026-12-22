# Business Adoption Guide — 22: Gemini YouTube & Video Script Repurposer

## Who Should Use This
- **B2B Marketing & Demand-Gen Teams** turning webinars into social campaigns
- **Media Companies & Agencies** scaling multi-channel client content
- **Developer Relations & Founder-Led Brands** repurposing product demos

## Sample Input Payload (`POST /webhook/gemini-video-repurpose`)
```json
{
  "title": "Q1 Product Launch Walkthrough",
  "transcript": "Today we are launching automated invoice reconciliation, cutting month-end close time by 60%..."
}
```

## Configuration for Your Organization
1. **Gemini Credential**: Configure your Google Gemini API credential on `Google Gemini Chat Model`.
2. **Brand Voice**: Add your company's tone, forbidden buzzwords, and CTA links to `Gemini Content Repurposer`.
3. **Publishing**: Connect `Send to Social Scheduler` to Buffer, Hootsuite, Typefully, or Sprout Social.

## Governance & Controls
- Route generated posts to a marketing review queue before auto-publishing on official company accounts.
- Verify any statistics or customer claims mentioned in the generated copy.
