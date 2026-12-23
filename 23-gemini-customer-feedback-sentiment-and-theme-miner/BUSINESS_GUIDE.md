# Business Guide — 23: Gemini Customer Feedback Sentiment & Theme Miner

## Best For
Product and CX teams summarizing daily customer reviews, NPS responses, and feature requests.

## How It Works
1. **Schedule Trigger** runs daily (`daysInterval: 1`).
2. **Fetch Customer Feedback** pulls recent feedback from `YOUR_FEEDBACK_API_URL`.
3. **Gemini Feedback Miner** (powered by **Google Gemini Chat Model**, `models/gemini-2.5-flash`) extracts `overall_sentiment`, `sentiment_breakdown`, `top_feature_requests`, `bug_clusters`, and `urgent_churn_signals`.
4. **Slack Product Digest** posts the sentiment summary to Slack.

## Quick Setup
1. Replace `YOUR_FEEDBACK_API_URL` in **Fetch Customer Feedback**.
2. Add your Google Gemini API key to **Google Gemini Chat Model**.
3. Replace `YOUR_SLACK_WEBHOOK_URL` in **Slack Product Digest**.
4. Remove or mask customer names and emails before sending feedback to Gemini.
