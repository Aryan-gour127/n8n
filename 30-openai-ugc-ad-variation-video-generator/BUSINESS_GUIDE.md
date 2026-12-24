# Business Guide — 30: OpenAI UGC Ad Variation Video Generator

## Best For
Performance marketing teams, DTC brands, and ad agencies A/B testing UGC video hooks on Meta, TikTok, and YouTube Shorts.

## How It Works
1. **Webhook** receives `POST /webhook/openai-ugc-ad-variations` with `body.product_brief`, `body.pain_point`, and `body.offer`.
2. **OpenAI UGC Script Matrix** (powered by **OpenAI Chat Model**, `gpt-4o-mini`) outputs 3 `variations` (`hook`, `body_script`, `b_roll_shot_list`, `cta`) and `primary_voiceover_text`.
3. **OpenAI TTS Voiceover** calls `https://api.openai.com/v1/audio/speech` (`tts-1`, voice `shimmer`).
4. **Render Ad Variations** posts the variations to `YOUR_VIDEO_RENDER_WEBHOOK_URL`, and **Response** returns the JSON matrix.

## Quick Setup
1. Add your OpenAI credential to **OpenAI Chat Model**.
2. Replace `YOUR_OPENAI_API_KEY` in **OpenAI TTS Voiceover**.
3. Replace `YOUR_VIDEO_RENDER_WEBHOOK_URL` in **Render Ad Variations**.

## Test Payload
```json
{
  "product_brief": "PostureFix Smart Shirt for remote workers",
  "pain_point": "Lower back and neck stiffness after 8 hours at a laptop",
  "offer": "20% off first order + 30-day trial"
}
```
