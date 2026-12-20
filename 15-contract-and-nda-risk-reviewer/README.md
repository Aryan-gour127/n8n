# 15 - Contract & NDA Risk Reviewer

Automated commercial legal-ops workflow that extracts text from incoming contracts or NDAs, flags non-standard or high-risk clauses, and posts a structured review brief to your legal/operations Slack channel.

## Flow

1. **Webhook** — Receives contract text or document metadata via POST request.
2. **AI Contract Risk Analyzer** — Reviews indemnity, liability caps, auto-renewal, termination notice, governing law, and IP ownership clauses, returning `risk_level`, `red_flags`, and `redline_suggestions`.
3. **Slack Legal Alert** — Posts the risk summary to your legal/deals review channel.
4. **Response** — Returns the structured JSON risk report to the caller.

## Setup

1. Import `workflow.json` into n8n.
2. Attach your LLM credential to **AI Contract Risk Analyzer**.
3. Replace `YOUR_SLACK_WEBHOOK_URL` with your legal/deal-desk Slack webhook.
4. Test with a sample NDA or MSA excerpt before activating.

> Commercial starter template — AI review assists human legal counsel and does not constitute legal advice.
