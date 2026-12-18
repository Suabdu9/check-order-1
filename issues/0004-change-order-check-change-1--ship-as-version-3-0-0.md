# Change order check-change-1: ship as version 3.0.0

Change order check-change-1 (run 01a289f7-3052-7336-8045-7e885d1b29cf) at 2026-01-05T09:02:30Z.
Replaces version 2.0.0 from that time on; earlier requests keep it.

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
