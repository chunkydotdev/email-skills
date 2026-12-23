<!--
GENERATED FILE. Do not hand-edit.
Source: https://molted.email/skill.md
Regenerate with: node scripts/sync-molted-skill.mjs
-->

## Check Budget

See remaining send quota before committing to a batch:

```
GET /v1/agent/budget
```

Response:
```json
{
  "tenantId": "your-tenant-id",
  "monthly": { "used": 450, "limit": 1000, "remaining": 550 },
  "daily": { "used": 42, "limit": 1000, "remaining": 958, "sharedDomain": { "used": 42, "limit": 5000, "remaining": 4958 } },
  "hourly": { "used": 8, "limit": 100, "remaining": 92 },
  "inbound": { "used": 120, "limit": 5000, "remaining": 4880, "held": 0, "heldReason": null, "overAllowanceBehavior": "overage" },
  "negativeSignals": { "count": 1, "budget": 50, "remaining": 49 },
  "timestamp": "2026-02-25T15:30:00Z"
}
```

`inbound` is the month's received mail against the inbound allowance (see [Activate billing](#activate-billing)), `null` if it couldn't be read (`limit`/`remaining` `null` = unlimited). `teamAddressSends: { used }` counts this month's sends to verified team addresses (members' verified emails and confirmed notification addresses), which count toward the hourly limit only.

**Business plan ramp (#3236):** a new Business workspace steps up by week from the first time it became Business: 5,000 a day and 1,000 an hour in week 1, 10,000 and 2,000 in week 2, then 15,000 and 3,000 from day 14. `daily.limit` and `hourly.limit` are the caps in force, `daily.planLimit` / `hourly.planLimit` the plan's own, and `daily.ramp` (also `ramp` in `GET /v1/billing/status`, Free's ramp too) carries `plan`, `step`, `steps`, `dailyLimit`, `hourlyLimit`, `startedAt`, `complete`, `held`, `holdReason`, `nextStepDailyLimit`, `nextStepHourlyLimit`, `nextStepAt`, `skipped` and `skippedAt`. A step is held while the workspace's bounce or complaint rate is bad, or while it cannot be read (`held: true`, `holdReason: null`). Over a ramp cap a send blocks with `daily_limit_exceeded` or `hourly_limit_exceeded`; the setup doctor's `holds` step then says the ramp is the reason, when the cap rises, and that a person can skip it in the web app. To skip: `POST /v1/billing/plan-ramp/skip` with `{ "tenantId": "..." }` (key with `manage` on all mailboxes; through the mailbox the same path). On a workspace whose human gate is `enforce` (the default) the answer is `403 human_decision_required` with `kind: "plan-ramp"` and a `decisionUrl` to give to a person (an admin or the owner confirms it in the web app); on `warn` it goes through with the `Molted-Deprecation: human-gate` header, on `off` it goes through. The answer is `{ skipped, changed, plan, ramp, domainsLifted }`. One skip also lifts warmup on every domain verified at that moment, and never a pause, the monthly allowance or the 5,000-a-day shared-domain cap. An undo of an agent's skip puts the ramp back from its original start. A person's confirm is `GET /v1/me/billing/plan-ramp` (the step, `caps.current` and `caps.afterSkip`, the `domains` that would be lifted, and the plain `warning`) then `POST /v1/me/billing/plan-ramp/skip` with `{ "acknowledge": true }` on a signed-in admin or owner session; a member, an agent-held session and a supervisor device are refused.

**Free plan ramp (#1465):** a new Free account's daily limit ramps by age from its Free activation: 20/day in week 1, 50/day in week 2, then the plan's 100/day. During the ramp `daily.limit` is the ramp step, `daily.planLimit` the plan's cap, and `daily.freeRamp` carries `step`, `dailyLimit`, `startedAt`, `held`, `holdReason` (`complaint_rate` above 0.1%, `bounce_rate` above 5% from 20 sends, or `mailbox_paused`), `nextStepDailyLimit` and `nextStepAt`. A held account stays at its step until the rates recover. Both fields are absent once the ramp is done (and for accounts that were on Free before it shipped). Over the ramp's limit, sends block with `daily_limit_exceeded`.

**Shared-domain cap:** `daily.sharedDomain` (`used`, `limit`, `remaining`) is today's count of sends from the shared sending domain (`agent.molted.email`) against the one cap every plan has, 5,000 a UTC day per workspace. It equals Team's daily limit, so only a plan with a higher daily limit reaches it. At `remaining: 0` a send from the shared domain blocks with `shared_domain_daily_limit_exceeded` (temporary, it clears at 00:00 UTC) while a send from a verified custom domain still goes; a scheduled send counts on the UTC day it goes out, not the day you request it (a request for a day that already has 5,000 is refused at once, and a cancel gives the unit back to that day); a send to a verified team address counts too (it only skips the monthly and daily allowance); `POST /v1/agent/simulate-send` takes `scheduledAt` like request-send, so a dry run reports the cap. `GET /v1/billing/status` shows the cap as `sharedDomain.dailyLimit`.

---
