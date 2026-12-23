# Business Guide — 25: Gemini Automated PR & Code Review Assistant

## Best For
Engineering teams automating first-pass Pull Request reviews for bugs and security risks.

## How It Works
1. **Webhook** receives `POST /webhook/gemini-pr-review` with `body.repo`, `body.pr_number`, and `body.diff`.
2. **Gemini PR Reviewer** (powered by **Google Gemini Chat Model**, `models/gemini-2.5-flash`) returns `risk_level`, `review_summary`, `security_findings`, `bug_risks`, and `suggestions`.
3. **Post GitHub PR Comment** posts the summary comment to GitHub (`repos/{repo}/issues/{pr_number}/comments`).
4. **Slack Engineering Alert** notifies your engineering channel.

## Quick Setup
1. Add your Google Gemini API key to **Google Gemini Chat Model**.
2. Replace `YOUR_GITHUB_TOKEN` in **Post GitHub PR Comment**.
3. Replace `YOUR_SLACK_WEBHOOK_URL` in **Slack Engineering Alert**.

## Test Payload
```json
{
  "repo": "your-org/your-service",
  "pr_number": 142,
  "diff": "diff --git a/auth.py b/auth.py\n+token = request.args.get('token')\n+eval(token)"
}
```
