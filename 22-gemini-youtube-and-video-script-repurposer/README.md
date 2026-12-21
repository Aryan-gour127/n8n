# 22 - Gemini YouTube & Video Script Repurposer

Automated content-repurposing workflow powered by **Google Gemini** that transforms a video transcript or long-form script into a LinkedIn post, X/Twitter thread, newsletter blurb, and short-form video hook.

## Flow

1. **Webhook** — Receives video title, URL, and transcript/script via POST request.
2. **Google Gemini Chat Model** — Provides `gemini-2.5-flash` to the repurposing chain.
3. **Gemini Content Repurposer** — Generates platform-specific drafts (`linkedin_post`, `x_thread`, `newsletter_blurb`, `short_video_hook`) as JSON.
4. **Send to Social Scheduler** — Pushes generated drafts to your Buffer / Hootsuite / Typefully webhook.
5. **Response** — Returns the repurposed content bundle.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **Google Gemini (PaLM) API** credential on **Google Gemini Chat Model**.
3. Replace `YOUR_SOCIAL_SCHEDULER_WEBHOOK_URL` with your scheduling endpoint.
4. Test with a sample transcript payload before activating.

> Gemini starter template — review brand voice and platform character limits before publishing.
