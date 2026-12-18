# Change order check-change-1: ship as version 2.0.0

Change order check-change-1 (run 01a2884d-5bf3-74bd-95e6-b8f69c4ba6ee) at 2026-01-05T09:02:30Z.
Replaces version 1.0.0 from that time on; earlier requests keep it.

## Change text
From now on, post every refund in #approvals too.

## Approval after the change
{
 "required_when": "every refund",
 "threshold_cents": 0,
 "strictly_above": true,
 "channel": "approvals",
 "source": "order: From now on, post every refund in #approvals too.",
 "changed_by": "change order",
 "default": true,
 "reason": "change order mentions approvals; limit unreadable, so the safest limit applies"
}
