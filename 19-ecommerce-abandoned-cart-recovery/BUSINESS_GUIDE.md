# Business Adoption Guide — 19: E-Commerce Abandoned Cart Recovery

## Who Should Use This
- **Online Retailers & Shopify/WooCommerce Stores** recovering lost checkout revenue
- **Digital Product & Course Creators** converting hesitant buyers
- **Growth Marketing Teams** testing dynamic VIP incentive tiers

## Sample Input Payload (`POST /webhook/abandoned-cart`)
```json
{
  "customer_email": "shopper@example.com",
  "cart_total": 145.00,
  "items": [
    { "name": "Mechanical Keyboard", "price": 145.00 }
  ],
  "checkout_url": "https://store.example.com/checkout/abc123"
}
```

## Configuration for Your Organization
1. **Discount Threshold**: Adjust `100` in `High Value Cart Check` to match your Average Order Value (AOV) and margin targets.
2. **Offer Codes**: Update `VIP_10_PERCENT_OFF` to your actual active coupon code or dynamically generate single-use codes via Shopify API.
3. **Timing**: Add a **Wait** node (e.g., 1–2 hours) before sending so you don't email customers who are still completing payment.

## Governance & Controls
- Exclude customers who already completed purchase between cart abandonment and email dispatch.
- Include unsubscribe links and honor marketing consent flags.
