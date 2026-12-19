# Mold for check-order-1

## Version 1.0.0 — effective from 1970-01-01T00:00:00Z (order check-order-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: Refund what the customer asks for, up to what they paid. (sam)_
- **D2** Tell the customer about the refund.  
  _source: Build an app that refunds what each ticket asks for and tells the customer. (order)_

- **Approval**: above 0 cents (strictly above) in `None` **[default]** no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy  
  _source: no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy_

Defaults (no quote behind them): approval.threshold_cents

Unknowns:
- Specific dollar threshold for personal sign-off
- Product SKUs excluded from automated refund policy
- Data point for customer verification if email is missing
- Specific reply template or sign-off text
- Specific status names for ticket updates
