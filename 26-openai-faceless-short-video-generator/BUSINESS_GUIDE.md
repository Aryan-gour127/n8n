# Business Guide — 26: OpenAI Faceless Short Video Generator

## Best For
Content agencies, YouTube Shorts / Reels / TikTok brands, and media teams scaling faceless video production.

## How It Works
1. **Webhook** receives `POST /webhook/openai-short-video` with `body.topic`, `body.niche`, and `body.duration_seconds`.
2. **OpenAI Script & Scene Writer** (powered by **OpenAI Chat Model**, `gpt-4o-mini`) returns `title`, `hook`, `narration_script`, `scenes`, and `captions`.
3. **OpenAI TTS Voiceover** calls `https://api.openai.com/v1/audio/speech` using `tts-1`.
4. **Render Short Video** posts the script and voiceover data to `YOUR_VIDEO_RENDER_WEBHOOK_URL`, and **Response** returns the result.

## Quick Setup
1. Add your OpenAI credential to **OpenAI Chat Model**.
2. Replace `YOUR_OPENAI_API_KEY` in **OpenAI TTS Voiceover**.
3. Replace `YOUR_VIDEO_RENDER_WEBHOOK_URL` in **Render Short Video**.

## Test Payload
```json
{
  "topic": "3 AI Automations Saving Small Businesses 10 Hours a Week",
  "niche": "B2B Productivity",
  "duration_seconds": 45
}
```
