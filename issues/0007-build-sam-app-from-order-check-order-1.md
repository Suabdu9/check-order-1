# Build sam app from order check-order-1

Order check-order-1 (run 01a28df8-4db2-70b2-89d4-8b3011d4091d), received 2026-01-05T09:00:00Z.

## Client's words
Build an app that refunds what each ticket asks for and tells the customer.

## Discovery: 20 questions, 0 document pages
## Rules
- D1: Refund what the customer asks for, up to what they paid. — Refund what the customer asks for, up to what they paid. (sam)
- D2: Tell the customer about the refund. — Build an app that refunds what each ticket asks for and tells the customer. (order)

## Defaults (no quote behind them)
- approval.threshold_cents

## Unknowns
- Specific dollar threshold for personal sign-off
- Product SKUs excluded from automated refund policy
- Data point for customer verification if email is missing
- Specific reply template or sign-off text
- Specific status names for ticket updates
