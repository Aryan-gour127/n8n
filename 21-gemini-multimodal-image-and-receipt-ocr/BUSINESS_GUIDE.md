# Business Guide — 21: Gemini Multimodal Image & Receipt OCR

## Best For
Finance, operations, and travel teams extracting structured expense data from receipts using Google Gemini.

## How It Works
1. **Webhook** receives `POST /webhook/gemini-receipt-ocr`.
2. **Gemini Receipt Extractor** (powered by **Google Gemini Chat Model**, `models/gemini-2.5-flash`) extracts `merchant_name`, `receipt_date`, `currency`, `category`, `subtotal`, `tax_amount`, `total_amount`, and `line_items`.
3. **Sync Expense Tracker** posts the JSON to your expense system, and **Response** returns the result.

## Quick Setup
1. Add your Google Gemini API key to **Google Gemini Chat Model**.
2. Replace `YOUR_EXPENSE_TRACKER_WEBHOOK_URL` in **Sync Expense Tracker**.

## Test Payload
```json
{
  "employee_id": "EMP-204",
  "receipt_text": "CloudCafe | 2026-12-18 | Espresso $4.50, Sandwich $12.00 | Tax $1.32 | Total $17.82"
}
```
