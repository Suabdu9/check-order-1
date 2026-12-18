# Build sam app from order check-order-1

Order check-order-1 (run 01a289f7-3052-7336-8045-7e885d1b29cf), received 2026-01-05T09:00:00Z.

## Client's words
Build an app that refunds what each ticket asks for and tells the customer.

## Discovery: 22 questions, 0 document pages
## Rules
- D1: Refund what the customer asks for, up to what they paid. — Refund what the customer asks for, up to what they paid. (sam)
- D2: Tell the customer about the refund. — Build an app that refunds what each ticket asks for and tells the customer. (order)

## Defaults (no quote behind them)
- approval.threshold_cents

## Unknowns
- Payment limits
- Store credit handling
- Manager approval thresholds
- Duplicate ticket handling
- Scheduled job specifics
- Manual review criteria
- Payment error handling
- Ticket status labels
- Merging tickets logic
- VIP handling
- Reply templates
- Retry logic
- Transaction ID lookup logic
