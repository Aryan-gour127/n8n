# Business Guide — 17: Competitor Pricing & Market Monitor

## Best For
Product marketing, strategy, and pricing teams tracking competitor plans weekly.

## How It Works
1. **Schedule Trigger** runs every week (`weeksInterval: 1`).
2. **Fetch Competitor Page** downloads `YOUR_COMPETITOR_PRICING_URL`.
3. **Extract Pricing Text** extracts the `body` text into `pricing_text`.
4. **AI Pricing Analyzer** outputs `competitor_url`, `plans`, and `positioning_summary`.
5. **Slack Market Alert** posts `positioning_summary` to Slack.

## Quick Setup
1. Replace `YOUR_COMPETITOR_PRICING_URL` in **Fetch Competitor Page**.
2. Attach your Chat Model credential to **AI Pricing Analyzer**.
3. Replace `YOUR_SLACK_WEBHOOK_URL` in **Slack Market Alert**.
4. Run manually once to check that the CSS selector (`body`) captures the pricing section cleanly.
