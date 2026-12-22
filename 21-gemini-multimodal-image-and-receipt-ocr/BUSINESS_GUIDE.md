# Business Adoption Guide — 21: Gemini Multimodal Image & Receipt OCR

## Who Should Use This
- **Finance & Travel Expense Teams** automating employee receipt capture
- **Field Service & Logistics Companies** digitizing fuel, toll, and supply receipts
- **Accounting Practices** standardizing client expense intake via Google Gemini

## Sample Input Payload (`POST /webhook/gemini-receipt-ocr`)
```json
{
  "employee_id": "EMP-204",
  "receipt_text_or_url": "CloudCafé | 2026-12-18 | Espresso $4.50, Sandwich $12.00 | Tax $1.32 | Total $17.82"
}
```

## Configuration for Your Organization
1. **Gemini Credential**: Add your Google Gemini API key in n8n Credentials and select it on `Google Gemini Chat Model`.
2. **Model Choice**: Default is `models/gemini-2.5-flash` for low-latency, low-cost extraction.
3. **Expense Sync**: Point `Sync Expense Tracker` to Expensify, Ramp, Brex, QuickBooks, or Google Sheets.

## Governance & Controls
- Validate `total_amount == subtotal + tax_amount` downstream before auto-reimbursement.
- Retain original receipt images for statutory tax retention periods.
