# Business Guide — 27: OpenAI Product Promo Video Creator

## Best For
E-commerce brands, SaaS product marketing teams, and performance ad agencies creating product launch videos.

## How It Works
1. **Webhook** receives `POST /webhook/openai-promo-video` with `body.product_name`, `body.features`, `body.target_audience`, and `body.cta`.
2. **OpenAI Ad Storyboarder** (powered by **OpenAI Chat Model**, `gpt-4o-mini`) outputs `headline`, `voiceover_script`, `hero_image_prompt`, `storyboard_frames`, and `cta_overlay`.
3. **OpenAI Hero Image Generator** calls `https://api.openai.com/v1/images/generations` (`dall-e-3`).
4. **Assemble Promo Video** sends the storyboard and image to `YOUR_VIDEO_RENDER_WEBHOOK_URL`, then **Slack Marketing Alert** notifies your team.

## Quick Setup
1. Add your OpenAI credential to **OpenAI Chat Model**.
2. Replace `YOUR_OPENAI_API_KEY` in **OpenAI Hero Image Generator**.
3. Replace `YOUR_VIDEO_RENDER_WEBHOOK_URL` and `YOUR_SLACK_WEBHOOK_URL`.

## Test Payload
```json
{
  "product_name": "AeroDesk Pro",
  "features": ["Whisper-quiet dual motors", "Solid walnut top", "Memory presets"],
  "target_audience": "Remote software engineers",
  "cta": "Shop now for 15% off"
}
```
