# Business Guide — 19: E-Commerce Abandoned Cart Recovery

## Best For
Online stores recovering abandoned checkouts with tiered offers.

## How It Works
1. **Webhook** receives `POST /webhook/abandoned-cart` (`customer_email`, `cart_total`, `items`).
2. **High Value Cart Check** checks if `cart_total > 100`:
   - **True**: **Assign VIP Offer** sets `offer_tier = "VIP_10_PERCENT_OFF"`.
   - **False**: **Assign Standard Reminder** sets `offer_tier = "STANDARD_REMINDER"`.
3. **AI Recovery Copywriter** writes `subject` and `body`.
4. **Send Recovery Email** sends the email, and **Log Recovery Event** logs it to analytics.

## Quick Setup
1. Attach your Chat Model credential to **AI Recovery Copywriter**.
2. Replace `YOUR_EMAIL_API_URL` and `YOUR_ANALYTICS_WEBHOOK_URL`.
3. Adjust `100` in **High Value Cart Check** to match your store's VIP cart threshold.

## Test Payload
```json
{
  "customer_email": "shopper@example.com",
  "cart_total": 145.00,
  "items": [{ "name": "Mechanical Keyboard", "price": 145.00 }]
}
```
