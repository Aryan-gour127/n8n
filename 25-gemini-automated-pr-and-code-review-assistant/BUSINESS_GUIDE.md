# Business Adoption Guide — 25: Gemini Automated PR & Code Review Assistant

## Who Should Use This
- **Engineering Teams & Startups** accelerating first-pass Pull Request reviews
- **Security & Platform Teams** flagging risky patterns before human review
- **Software Consultancies** enforcing consistent code quality across client repos

## Sample Input Payload (`POST /webhook/gemini-pr-review`)
```json
{
  "repo": "your-org/your-service",
  "pr_number": 142,
  "diff": "diff --git a/auth.py b/auth.py\n+token = request.args.get('token')\n+eval(token)"
}
```

## Configuration for Your Organization
1. **Gemini Credential**: Attach your Google Gemini API key to `Google Gemini Chat Model` (consider `models/gemini-2.5-pro` for large/complex diffs).
2. **GitHub Auth**: Replace `YOUR_GITHUB_TOKEN` in `Post GitHub PR Comment` with a fine-grained PAT or GitHub App installation token stored in n8n Credentials.
3. **Coding Standards**: Customize the `Gemini PR Reviewer` prompt with your team's language-specific style and security rules.

## Governance & Controls
- Require at least one human maintainer approval for merges; treat Gemini reviews as advisory.
- Exclude lockfiles and binary diffs before sending payloads to the LLM.
