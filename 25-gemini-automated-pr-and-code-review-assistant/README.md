# 25 - Gemini Automated PR & Code Review Assistant

Automated engineering workflow powered by **Google Gemini** that reviews incoming GitHub Pull Request diffs for bugs, security risks, and performance issues, posts a structured review comment back to the PR, and notifies your engineering Slack channel.

## Flow

1. **Webhook** — Receives GitHub PR event payload (`repo`, `pr_number`, `diff`, `author`).
2. **Google Gemini Chat Model** — Provides `gemini-2.5-flash` for fast, thorough diff analysis.
3. **Gemini PR Reviewer** — Evaluates `risk_level`, `security_findings`, `bug_risks`, `suggestions`, and `review_summary` as JSON.
4. **Post GitHub PR Comment** — Posts the structured AI review comment to the GitHub PR API.
5. **Slack Engineering Alert** — Notifies `#eng-reviews` when a review is posted.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **Google Gemini (PaLM) API** credential on **Google Gemini Chat Model**.
3. Configure your GitHub token header/auth on **Post GitHub PR Comment** and replace `YOUR_GITHUB_TOKEN` & `YOUR_SLACK_WEBHOOK_URL`.
4. Test with a sample PR diff payload before activating.

> Gemini starter template — AI reviews assist human maintainers and should not bypass branch protection checks.
