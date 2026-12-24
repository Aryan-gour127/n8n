# 27 - OpenAI Product Promo Video Creator

Automated commercial promo-video pipeline powered by **OpenAI** that turns product specs into a storyboard, generates hero visuals with OpenAI `dall-e-3`, triggers video assembly, and alerts your marketing Slack channel.

## Flow

1. **Webhook** — Receives `POST /webhook/openai-promo-video` (`product_name`, `features`, `target_audience`, `cta`).
2. **OpenAI Chat Model** — Provides `gpt-4o-mini` to the storyboarder.
3. **OpenAI Ad Storyboarder** — Creates `headline`, `voiceover_script`, `hero_image_prompt`, `storyboard_frames`, and `cta_overlay`.
4. **OpenAI Hero Image Generator** — Calls `https://api.openai.com/v1/images/generations` (`dall-e-3`) for the hero visual.
5. **Assemble Promo Video** — Sends storyboard + generated visual URL to your video renderer webhook.
6. **Slack Marketing Alert** — Notifies `#marketing-creative` that the promo render has started.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **OpenAI API** credential to **OpenAI Chat Model**.
3. Replace `YOUR_OPENAI_API_KEY`, `YOUR_VIDEO_RENDER_WEBHOOK_URL`, and `YOUR_SLACK_WEBHOOK_URL`.
4. Test with a sample product payload before activating.
