# Change order check-change-1: ship as version 4.0.0

Change order check-change-1 (run 01a28a8a-fb20-72fa-a65d-e767fde0ede0) at 2026-01-05T09:02:30Z.
Replaces version 3.0.0 from that time on; earlier requests keep it.

## Change text
From now on, post every refund in #approvals too.

## Approval after the change
{
 "required_when": "every refund",
 "threshold_cents": 0,
 "strictly_above": false,
 "channel": "approvals",
 "source": "order: From now on, post every refund in #approvals too.",
 "default": true,
 "reason": "change order mentions approvals; limit unreadable, so the safest limit applies"
}
