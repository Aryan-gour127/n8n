# 21 - Gemini Multimodal Image & Receipt OCR

Automated expense & receipt processing workflow powered by **Google Gemini**, extracting structured merchant, tax, and line-item data from receipt payloads and syncing them to your expense tracker.

## Flow

1. **Webhook** — Receives receipt image URL or OCR payload via POST request.
2. **Google Gemini Chat Model** — Provides `gemini-2.5-flash` (configurable) to the LLM chain.
3. **Gemini Receipt Extractor** — Parses merchant name, date, currency, category, subtotal, tax, total, and line items as JSON.
4. **Sync Expense Tracker** — Sends the structured expense record to your Google Sheets / ERP / Expensify webhook.
5. **Response** — Returns the extracted receipt JSON to the caller.

## Setup

1. Import `workflow.json` into n8n.
2. Add your **Google Gemini (PaLM) API** credential on the **Google Gemini Chat Model** node.
3. Replace `YOUR_EXPENSE_TRACKER_WEBHOOK_URL` with your target endpoint.
4. Test with a sample receipt payload before activating.

> Gemini starter template — verify tax and currency rounding rules before production use.
