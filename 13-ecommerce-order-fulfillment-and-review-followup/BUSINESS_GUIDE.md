# Business Adoption Guide — 13: E-Commerce Order Fulfillment & Review Follow-Up

## Who Should Use This
- **DTC & Shopify Brands** increasing verified product reviews
- **Wholesale & B2B Distributors** confirming delivery satisfaction
- **Subscription Box Businesses** reducing early churn

## Sample Input Payload (`POST /webhook/order-fulfilled`)
```json
{
  "customer_name": "Priya Sharma",
  "customer_email": "priya@example.com",
  "order_id": "ORD-90214",
  "items": [
    { "name": "Ergonomic Desk Lamp", "qty": 1 }
  ]
}
```

## Configuration for Your Organization
1. **Delay Window**: Insert an n8n **Wait** node (e.g., 3–5 days) after `Webhook` if your fulfillment event fires at shipment rather than delivery.
2. **Email Provider**: Point `Send Email` to Postmark, SendGrid, Klaviyo, or Gmail/SMTP.
3. **CRM Logging**: Connect `Log to CRM` to HubSpot, Klaviyo, or Shopify customer metafields.

## Governance & Controls
- Check customer marketing opt-in status before sending promotional review incentives.
- Include a one-click unsubscribe link in the email footer for CAN-SPAM / GDPR compliance.
