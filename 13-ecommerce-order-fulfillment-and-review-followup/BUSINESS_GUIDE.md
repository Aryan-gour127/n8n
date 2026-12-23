# Business Guide — 13: E-Commerce Order Fulfillment & Review Follow-Up

## Best For
Online stores sending personalized thank-you and review request emails after fulfillment.

## How It Works
1. **Webhook** receives `POST /webhook/order-fulfilled`.
2. **Format Order Data** reads `customer_name`, `customer_email`, `order_id`, and `items` from `$json.body`.
3. **AI Personalized Follow-Up** writes a JSON email (`subject`, `body`).
4. **Send Email** sends the email, and **Log to CRM** records `review_followup_sent`.

## Quick Setup
1. Attach your Chat Model credential to **AI Personalized Follow-Up**.
2. Replace `YOUR_EMAIL_API_URL` in **Send Email**.
3. Replace `YOUR_CRM_WEBHOOK_URL` in **Log to CRM**.
4. *(Optional)* Add a **Wait** node after **Webhook** if you want to delay the email until delivery.

## Test Payload
```json
{
  "customer_name": "Priya Sharma",
  "customer_email": "priya@example.com",
  "order_id": "ORD-90214",
  "items": [{ "name": "Ergonomic Desk Lamp", "qty": 1 }]
}
```
