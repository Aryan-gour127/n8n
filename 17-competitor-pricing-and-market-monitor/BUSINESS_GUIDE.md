# Business Adoption Guide — 17: Competitor Pricing & Market Monitor

## Who Should Use This
- **Product Marketing & Pricing Teams** tracking competitor tier changes
- **SaaS Founders & Strategy Leads** monitoring market positioning
- **E-Commerce Merchandisers** benchmarking catalog pricing

## Configuration for Your Organization
1. **Target URLs**: Replace `YOUR_COMPETITOR_PRICING_URL` (or use a `Split In Batches` node to monitor 5–10 competitors).
2. **HTML Selector**: Adjust the CSS selector in `Extract Pricing Text` if the target page renders pricing inside a specific container (e.g., `main` or `.pricing-table`).
3. **Historical Diffing**: Optionally store weekly JSON snapshots in Google Sheets or PostgreSQL to compare week-over-week price changes.

## Governance & Controls
- Respect target websites' `robots.txt` and Terms of Service.
- Avoid high-frequency polling; a weekly or daily schedule is sufficient for pricing intelligence.
