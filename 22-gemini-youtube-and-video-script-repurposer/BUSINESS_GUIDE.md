# Business Guide — 22: Gemini YouTube & Video Script Repurposer

## Best For
Marketing teams, agencies, and creators turning video transcripts into multi-platform posts.

## How It Works
1. **Webhook** receives `POST /webhook/gemini-video-repurpose` with `body.title` and `body.transcript`.
2. **Gemini Content Repurposer** (powered by **Google Gemini Chat Model**, `models/gemini-2.5-flash`) generates `linkedin_post`, `x_thread`, `newsletter_blurb`, and `short_video_hook`.
3. **Send to Social Scheduler** pushes the drafts to your scheduler, and **Response** returns the assets.

## Quick Setup
1. Add your Google Gemini API key to **Google Gemini Chat Model**.
2. Replace `YOUR_SOCIAL_SCHEDULER_WEBHOOK_URL` in **Send to Social Scheduler**.

## Test Payload
```json
{
  "title": "Q1 Product Launch",
  "transcript": "Today we are launching automated invoice reconciliation, cutting month-end close time by 60%."
}
```
