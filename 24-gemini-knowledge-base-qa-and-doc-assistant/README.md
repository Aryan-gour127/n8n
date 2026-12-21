# 24 - Gemini Knowledge Base Q&A & Doc Assistant

Automated internal or customer-facing Q&A workflow powered by **Google Gemini** that answers questions strictly from provided knowledge-base excerpts, scores confidence, and escalates low-confidence queries to a human Slack channel.

## Flow

1. **Webhook** — Receives user `question` and retrieved `context_docs` via POST request.
2. **Google Gemini Chat Model** — Provides `gemini-2.5-flash` with low temperature for grounded answers.
3. **Gemini Grounded QA** — Produces `answer`, `citations`, and `confidence` (`high|medium|low`) as JSON.
4. **Low Confidence Check** — Checks if `confidence` equals `low`.
5. **Slack Human Escalation** — Routes unanswered or low-confidence questions to `#ask-ops`.
6. **Response** — Returns the grounded answer and confidence metadata.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **Google Gemini (PaLM) API** credential on **Google Gemini Chat Model**.
3. Replace `YOUR_SLACK_WEBHOOK_URL` with your support/ops Slack webhook.
4. Test with sample questions and doc snippets before activating.

> Gemini starter template — pair with your vector store or Notion/Confluence search node for full RAG.
