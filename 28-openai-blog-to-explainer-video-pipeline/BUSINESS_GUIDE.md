# Business Guide — 28: OpenAI Blog-to-Explainer Video Pipeline

## Best For
Content marketing, customer education, and SaaS documentation teams turning articles into explainer videos.

## How It Works
1. **Webhook** receives `POST /webhook/openai-blog-to-video` with `body.article_title` and `body.article_text`.
2. **OpenAI Explainer Scriptwriter** (powered by **OpenAI Chat Model**, `gpt-4o-mini`) outputs `video_title`, `narration_script`, `key_takeaways`, and `slide_sections`.
3. **OpenAI HD Voiceover** calls `https://api.openai.com/v1/audio/speech` (`tts-1-hd`, voice `nova`).
4. **Render Explainer Video** triggers `YOUR_VIDEO_RENDER_WEBHOOK_URL`, and **Log to CMS** updates `YOUR_CMS_WEBHOOK_URL`.

## Quick Setup
1. Add your OpenAI credential to **OpenAI Chat Model**.
2. Replace `YOUR_OPENAI_API_KEY` in **OpenAI HD Voiceover**.
3. Replace `YOUR_VIDEO_RENDER_WEBHOOK_URL` and `YOUR_CMS_WEBHOOK_URL`.

## Test Payload
```json
{
  "article_title": "How Automated Invoice Triage Cuts Close Time",
  "article_text": "Finance teams spend hours manually keying vendor bills. By routing invoices through AI extraction and threshold checks..."
}
```
