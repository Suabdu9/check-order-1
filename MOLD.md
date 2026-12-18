# Mold for check-order-1

## Version 1.0.0 — effective from 1970-01-01T00:00:00Z (order check-order-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: Refund what the customer asks for, up to what they paid. (sam)_
- **D2** Tell the customer about the refund.  
  _source: Build an app that refunds what each ticket asks for and tells the customer. (order)_

- **Approval**: above 0 cents (strictly above) in `None` **[default]** no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy  
  _source: no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy_
- **daily_order_volume** = handful orders — _The test shop gets a handful of orders a day. (sam)_
- **order_change_time** = 09:00 time — _At 09:00: The test shop gets a handful of orders a day. (sam)_

Defaults (no quote behind them): approval.threshold_cents

Unknowns:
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

## Version 2.0.0 — effective from 2026-01-05T09:02:30Z (order check-change-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: sam: Refund what the customer asks for, up to what they paid._

- **Approval**: above 0 cents (strictly above) in `approvals` **[default]** change order mentions approvals; limit unreadable, so the safest limit applies  
  _source: order: From now on, post every refund in #approvals too._

Defaults (no quote behind them): change: change mentions approvals but no limit could be read: every money move needs approval

Unknowns:
- exact status when refund request is received/processing
- error message when ticket ID is not found

## Version 3.0.0 — effective from 2026-01-05T09:02:30Z (order check-change-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: sam: Refund what the customer asks for, up to what they paid._

- **Approval**: above 0 cents (strictly above) in `approvals` **[default]** change order mentions approvals; limit unreadable, so the safest limit applies  
  _source: order: From now on, post every refund in #approvals too._

Defaults (no quote behind them): change: change mentions approvals but no limit could be read: every money move needs approval

Unknowns:
- exact status when refund request is received/processing
- error message when ticket ID is not found
