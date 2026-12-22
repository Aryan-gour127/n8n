# Business Adoption Guide — 23: Gemini Customer Feedback Sentiment & Theme Miner

## Who Should Use This
- **Product Management Teams** prioritizing roadmap items from user reviews
- **Customer Success & CX Leaders** spotting early churn signals in NPS surveys
- **Multi-Location Retail & Hospitality** aggregating daily customer reviews

## Configuration for Your Organization
1. **Feedback Source**: Point `Fetch Customer Feedback` to Typeform, Delighted, Trustpilot, G2, or your internal survey database.
2. **Gemini Credential**: Attach your Google Gemini API key to `Google Gemini Chat Model`.
3. **Batch Size**: If you receive >500 reviews/day, add a `Split In Batches` node before `Gemini Feedback Miner`.
4. **Slack Digest**: Route `Slack Product Digest` to `#product-feedback` or `#cx-insights`.

## Governance & Controls
- Anonymize customer names and emails before sending survey text to Gemini.
- Archive daily JSON outputs to a warehouse (BigQuery/Snowflake/PostgreSQL) for quarterly trend charts.
