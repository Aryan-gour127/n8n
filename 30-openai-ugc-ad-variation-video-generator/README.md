# 30 - OpenAI UGC Ad Variation Video Generator

Automated paid-social creative workflow powered by **OpenAI** that generates 3 distinct UGC ad hook variations and scripts from a single product brief, synthesizes voiceover audio via OpenAI TTS, and dispatches a batch video render job.

## Flow

1. **Webhook** — Receives `POST /webhook/openai-ugc-ad-variations` (`product_brief`, `pain_point`, `offer`).
2. **OpenAI Chat Model** — Provides `gpt-4o-mini` to the UGC script matrix chain.
3. **OpenAI UGC Script Matrix** — Outputs 3 ad `variations` (`hook`, `body_script`, `b_roll_shot_list`, `cta`) and `primary_voiceover_text`.
4. **OpenAI TTS Voiceover** — Calls `https://api.openai.com/v1/audio/speech` (`tts-1`, voice `shimmer`).
5. **Render Ad Variations** — Sends the 3 variations and audio metadata to your video render batch webhook.
6. **Response** — Returns the generated ad matrix and render status.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **OpenAI API** credential to **OpenAI Chat Model**.
3. Replace `YOUR_OPENAI_API_KEY` and `YOUR_VIDEO_RENDER_WEBHOOK_URL`.
4. Test with a sample product brief before activating.
