# 23 - Gemini Customer Feedback Sentiment & Theme Miner

Automated Voice-of-Customer (VoC) analytics workflow powered by **Google Gemini** that fetches daily product reviews or NPS responses, extracts sentiment, feature requests, and bug clusters, and alerts your product team on Slack.

## Flow

1. **Schedule Trigger** — Runs daily to collect recent customer feedback.
2. **Fetch Customer Feedback** — Pulls recent reviews/NPS entries from your feedback API (Typeform / Delighted / G2 / App Store).
3. **Google Gemini Chat Model** — Provides `gemini-2.5-flash` to the feedback miner.
4. **Gemini Feedback Miner** — Aggregates `overall_sentiment`, `top_feature_requests`, `bug_clusters`, and `churn_risk_quotes` as JSON.
5. **Slack Product Digest** — Posts the daily VoC intelligence brief to `#product-feedback`.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **Google Gemini (PaLM) API** credential on **Google Gemini Chat Model**.
3. Replace `YOUR_FEEDBACK_API_URL` and `YOUR_SLACK_WEBHOOK_URL` placeholders.
4. Run manually to verify output format before enabling the daily schedule.

> Gemini starter template — anonymize PII before sending customer feedback to external APIs.
