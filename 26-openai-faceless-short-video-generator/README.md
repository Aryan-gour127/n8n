# 26 - OpenAI Faceless Short Video Generator

Automated short-form AI video pipeline powered by **OpenAI** that writes a viral hook, narration script, and scene prompts, generates a voiceover with OpenAI TTS, and triggers your video renderer.

## Flow

1. **Webhook** — Receives `POST /webhook/openai-short-video` (`topic`, `niche`, `duration_seconds`).
2. **OpenAI Chat Model** — Provides `gpt-4o-mini` to the scriptwriter chain.
3. **OpenAI Script & Scene Writer** — Outputs `title`, `hook`, `narration_script`, `scenes` (with visual prompts), and `captions`.
4. **OpenAI TTS Voiceover** — Calls `https://api.openai.com/v1/audio/speech` (`tts-1`, voice `alloy`) to generate narration audio.
5. **Render Short Video** — Sends script, scenes, and audio metadata to your video renderer (Shotstack / Creatomate / FFmpeg).
6. **Response** — Returns the render job status and generated script.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **OpenAI API** credential to **OpenAI Chat Model**.
3. Replace `YOUR_OPENAI_API_KEY` in **OpenAI TTS Voiceover** and `YOUR_VIDEO_RENDER_WEBHOOK_URL` in **Render Short Video**.
4. Test with a sample topic payload before activating.
