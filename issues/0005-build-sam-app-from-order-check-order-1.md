# Build sam app from order check-order-1

Order check-order-1 (run 01a28a8a-fb20-72fa-a65d-e767fde0ede0), received 2026-01-05T09:00:00Z.

## Client's words
Build an app that refunds what each ticket asks for and tells the customer.

## Discovery: 21 questions, 0 document pages
## Rules
- D1: Refund what the customer asks for, up to what they paid. — Refund what the customer asks for, up to what they paid. (sam)

## Defaults (no quote behind them)
- approval.threshold_cents

## Unknowns
- Specific notification channel for customers
- Maximum dollar amount for automatic refund without manual approval
- Product SKUs or categories ineligible for automated refunds
- Communication channel for high-value refund alerts
- Handling of duplicate requests
- Handling of order changes
- Handling of scheduled jobs
- Handling of failed payments
