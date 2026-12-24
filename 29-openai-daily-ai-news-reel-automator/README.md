# 29 - OpenAI Daily AI News Reel Automator

Automated daily video-news workflow powered by **OpenAI** that fetches industry news on a schedule, writes a 45-second news reel script, generates OpenAI TTS narration, and sends the package to your video renderer.

## Flow

1. **Schedule Trigger** — Runs daily (`daysInterval: 1`).
2. **Fetch Industry News** — Pulls top headlines from `YOUR_NEWS_API_URL`.
3. **OpenAI Chat Model** — Provides `gpt-4o-mini` to the news producer chain.
4. **OpenAI News Reel Producer** — Produces `reel_title`, `narration_script`, `lower_third_headlines`, and `b_roll_prompts`.
5. **OpenAI TTS Voiceover** — Calls `https://api.openai.com/v1/audio/speech` (`tts-1`, voice `onyx`).
6. **Render & Publish Reel** — Sends script, lower-thirds, and audio metadata to your video render/publish webhook.

## Setup

1. Import `workflow.json` into n8n.
2. Replace `YOUR_NEWS_API_URL` in **Fetch Industry News**.
3. Add your **OpenAI API** credential to **OpenAI Chat Model**.
4. Replace `YOUR_OPENAI_API_KEY` and `YOUR_VIDEO_RENDER_WEBHOOK_URL`.
5. Run manually once before enabling the daily schedule.
