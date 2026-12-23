# 02 — Credentials & Security

Simple rules to keep your business data safe when using these templates.

## 1. Replace All Placeholders Safely

Templates use placeholders like `YOUR_SLACK_WEBHOOK_URL` or `YOUR_GITHUB_TOKEN`.
- Put real API keys and tokens in **n8n Credentials** (never commit real keys to Git).

## 2. Protect Webhook URLs

Templates `11`–`16`, `18`, `19`, `21`, `22`, `24`, and `25` use **Webhook** triggers.
- Turn on **Header Auth** or **Basic Auth** on the **Webhook** node before going live so random callers cannot trigger your workflow.

## 3. Keep Sensitive Data Out of Prompts

- Do not send passwords, credit card numbers, or unnecessary personal data (PII) to an AI node.
- For legal, HR, or financial workflows (`11`, `15`, `18`), use an enterprise LLM plan (e.g., Google Gemini paid/Vertex AI, OpenAI Enterprise) that does not train on your data.

## 4. Keep a Human in the Loop

- Use AI outputs as drafts or triage suggestions first (for example in `12` Support Triage, `14` Sales Outreach, `15` Contract Review, and `25` PR Review) before auto-sending or auto-approving.
