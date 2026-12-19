# Change order check-change-1: ship as version 2.0.0

Change order check-change-1 (run 01a28df8-4db2-70b2-89d4-8b3011d4091d) at 2026-01-05T09:02:30Z.
Replaces version 1.0.0 from that time on; earlier requests keep it.

## Change text
From now on, post every refund in #approvals too.

## Approval after the change
{
 "required_when": "Every refund request",
 "threshold_cents": 0,
 "strictly_above": true,
 "channel": "approvals",
 "source": "From now on, post every refund in #approvals too. (order)",
 "changed_by": "change order",
 "default": true,
 "reason": "change order mentions approvals; limit unreadable, so the safest limit applies"
}
