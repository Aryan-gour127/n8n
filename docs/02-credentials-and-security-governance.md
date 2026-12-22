# 02 — Credentials, Security & Governance

Commercial automation often processes invoices, customer PII, contracts, and internal metrics. Follow these security practices before activating any template in production.

---

## 1. Never Hardcode Secrets in `workflow.json`

All templates in this repository use placeholders such as:
- `YOUR_SLACK_WEBHOOK_URL`
- `YOUR_GITHUB_TOKEN`
- `YOUR_CRM_API_URL`

In production:
1. Store API keys and OAuth tokens inside **n8n Credentials** (encrypted at rest using `N8N_ENCRYPTION_KEY`).
2. Never commit exported workflows containing real tokens or webhook URLs back into public repositories.

---

## 2. Securing Webhook Triggers

Many business templates (`11`, `12`, `13`, `14`, `15`, `16`, `18`, `19`, `21`, `22`, `24`, `25`) use **Webhook** triggers.

To prevent unauthorized callers from triggering workflows:
- Enable **Header Auth** or **Basic Auth** on the n8n Webhook node.
- For GitHub, Stripe, or Shopify webhooks, verify the **HMAC signature** header before processing.
- Restrict webhook ingress at your reverse proxy / WAF by IP allowlist where possible.

---

## 3. Data Privacy, PII & LLM Usage

- **Data Minimization**: Only send fields required for the AI task (e.g., strip SSNs, card numbers, or raw passwords before calling an LLM).
- **Enterprise LLM Agreements**: Use enterprise API tiers (Google Cloud Vertex AI / Gemini API paid tier, OpenAI Enterprise, or self-hosted models) so customer data is not used for model training.
- **Legal & Compliance**: For templates like `15 - Contract & NDA Risk Reviewer` or `18 - Employee Onboarding Automation`, ensure human-in-the-loop review before final actions.

---

## 4. Role-Based Access & Auditability

- Separate **Staging** and **Production** n8n instances or projects.
- Restrict credential edit permissions to DevOps/IT admins.
- Enable n8n execution logging and forward logs to your SIEM/monitoring stack if required by SOC 2 / ISO 27001 policies.
