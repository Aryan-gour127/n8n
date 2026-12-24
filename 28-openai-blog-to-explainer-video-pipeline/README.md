# 28 - OpenAI Blog-to-Explainer Video Pipeline

Automated content-to-video workflow powered by **OpenAI** that converts a blog post or help article into a structured 60-second explainer video script, generates an OpenAI HD voiceover, and dispatches the render job.

## Flow

1. **Webhook** — Receives `POST /webhook/openai-blog-to-video` (`article_title`, `article_text`).
2. **OpenAI Chat Model** — Provides `gpt-4o-mini` to the explainer scriptwriter.
3. **OpenAI Explainer Scriptwriter** — Produces `video_title`, `narration_script`, `key_takeaways`, and `slide_sections`.
4. **OpenAI HD Voiceover** — Calls `https://api.openai.com/v1/audio/speech` (`tts-1-hd`, voice `nova`).
5. **Render Explainer Video** — Sends slides and audio metadata to your video renderer webhook.
6. **Log to CMS** — Records the video job in your CMS/Notion webhook.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **OpenAI API** credential to **OpenAI Chat Model**.
3. Replace `YOUR_OPENAI_API_KEY`, `YOUR_VIDEO_RENDER_WEBHOOK_URL`, and `YOUR_CMS_WEBHOOK_URL`.
4. Test with a sample article payload before activating.
