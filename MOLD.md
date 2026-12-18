# Mold for check-order-1

## Version 1.0.0 — effective from 1970-01-01T00:00:00Z (order check-order-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: sam: Refund what the customer asks for, up to what they paid._

- **Approval**: above 0 cents (strictly above) in `None` **[default]** no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy  
  _source: no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy_

Defaults (no quote behind them): approval.threshold_cents

Unknowns:
- exact status when refund request is received/processing
- error message when ticket ID is not found
