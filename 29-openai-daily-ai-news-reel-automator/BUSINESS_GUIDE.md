# Business Guide — 29: OpenAI Daily AI News Reel Automator

## Best For
Media brands, newsletter operators, and B2B industry channels publishing daily short-form news reels.

## How It Works
1. **Schedule Trigger** runs daily (`daysInterval: 1`).
2. **Fetch Industry News** pulls headlines from `YOUR_NEWS_API_URL`.
3. **OpenAI News Reel Producer** (powered by **OpenAI Chat Model**, `gpt-4o-mini`) outputs `reel_title`, `narration_script`, `lower_third_headlines`, and `b_roll_prompts`.
4. **OpenAI TTS Voiceover** calls `https://api.openai.com/v1/audio/speech` (`tts-1`, voice `onyx`).
5. **Render & Publish Reel** sends the news reel package to `YOUR_VIDEO_RENDER_WEBHOOK_URL`.

## Quick Setup
1. Replace `YOUR_NEWS_API_URL` in **Fetch Industry News**.
2. Add your OpenAI credential to **OpenAI Chat Model**.
3. Replace `YOUR_OPENAI_API_KEY` in **OpenAI TTS Voiceover**.
4. Replace `YOUR_VIDEO_RENDER_WEBHOOK_URL` in **Render & Publish Reel**.
