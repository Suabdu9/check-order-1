# Mold for check-order-1

## Version 1.0.0 — effective from 1970-01-01T00:00:00Z (order check-order-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: Refund what the customer asks for, up to what they paid. (sam)_

- **Approval**: above 0 cents (strictly above) in `None` **[default]** no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy  
  _source: no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy_

Defaults (no quote behind them): approval.threshold_cents

Unknowns:
- Specific notification channel for customers
- Maximum dollar amount for automatic refund without manual approval
- Product SKUs or categories ineligible for automated refunds
- Communication channel for high-value refund alerts
- Handling of duplicate requests
- Handling of order changes
- Handling of scheduled jobs
- Handling of failed payments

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

## Version 4.0.0 — effective from 2026-01-05T09:02:30Z (order check-change-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: sam: Refund what the customer asks for, up to what they paid._
- **D2** Post every refund in #approvals.  
  _source: order: From now on, post every refund in #approvals too._

- **Approval**: above 0 cents (at or above) in `approvals` **[default]** change order mentions approvals; limit unreadable, so the safest limit applies  
  _source: order: From now on, post every refund in #approvals too._

Defaults (no quote behind them): change: change mentions approvals but no limit could be read: every money move needs approval

Unknowns:
- exact status when refund request is received/processing
- error message when ticket ID is not found
