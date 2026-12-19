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

## Version 2.0.0 — effective from 2026-01-05T09:02:30Z (order check-change-1)

- **D1** Refund what the customer asks for, up to what they paid.  
  _source: Refund what the customer asks for, up to what they paid. (sam)_
- **D2** Tell the customer about the refund.  
  _source: Build an app that refunds what each ticket asks for and tells the customer. (order)_
- **D3** Post every refund in #approvals.  
  _source: From now on, post every refund in #approvals too. (order)_

- **Approval**: above 0 cents (strictly above) in `approvals` **[default]** change order mentions approvals; limit unreadable, so the safest limit applies  
  _source: From now on, post every refund in #approvals too. (order)_

Defaults (no quote behind them): change: change mentions approvals but no limit could be read: every money move needs approval

Unknowns:
- Specific dollar threshold for personal sign-off
- Product SKUs excluded from automated refund policy
- Data point for customer verification if email is missing
- Specific reply template or sign-off text
- Specific status names for ticket updates
