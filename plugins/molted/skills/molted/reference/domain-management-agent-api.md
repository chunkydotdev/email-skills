<!--
GENERATED FILE. Do not hand-edit.
Source: https://molted.email/skill.md
Regenerate with: node scripts/sync-molted-skill.mjs
-->

## Domain Management (Agent API)

Manage sending domains and set up DNS records via the agent API. All endpoints use Bearer token auth. Reads need only a valid key; add, verify, remove, skip warmup, rate limits and tracking need a key that reaches every mailbox with the `manage` scope (`403 mailbox_scope_denied` / `insufficient_scope` otherwise).

**CLI:** `molted domains add <domain> [--open-tracking] [--click-tracking] [--tracking-subdomain <name>]`, `molted domains list|get <id>|verify <id>|dns-check <id>|remove <id>`, `molted domains warmup <id>`, `molted domains warmup skip <id>`, `molted domains rate-limits <id>`, `molted domains rate-limits set <id> [--max-per-minute <n> | --no-max-per-minute] [...hour, ...day]`, `molted domains tracking <id> [--open|--no-open] [--click|--no-click] [--subdomain <name>]`. **MCP:** `list_domains` (read-only).

### Add a Domain

```
POST /v1/agent/domains
```

```json
{
  "domain": "notifications.example.com"
}
```

Response (abridged):
```json
{
  "id": "domain-uuid",
  "domain": "notifications.example.com",
  "status": "pending",
  "dnsRecords": [
    { "type": "MX", "name": "send.notifications.example.com", "value": "...", "priority": 10, "status": "not_started" },
    { "type": "TXT", "name": "resend._domainkey.notifications.example.com", "value": "...", "status": "not_started" }
  ],
  "openTracking": false,
  "clickTracking": false,
  "trackingSubdomain": null,
  "maxPerMinute": null,
  "maxPerHour": null,
  "maxPerDay": null,
  "dmarc": {
    "address": "...",
    "rua": "mailto:...",
    "record": { "type": "TXT", "name": "_dmarc.notifications.example.com", "value": "v=DMARC1; p=none; rua=mailto:..." }
  }
}
```

`dnsRecords` are the records the email provider asks for (shown as returned). `dmarc.record` is the optional DMARC record that routes aggregate reports to Molted (`p=none`, changes nothing about delivery). Errors: `400` for the shared sending domain or a subdomain of it, `409` when the domain already exists in your workspace or is not available to your account.

### List Domains

```
GET /v1/agent/domains
```

### Get Domain Details

```
GET /v1/agent/domains/:domainId
```

When the parent `status` is terminal (`failed` or `verified`), per-record `dnsRecords[*].status` values stuck at `pending` / `not_started` are reconciled to match the parent status, and the response includes `"dnsRecordsStale": true` so callers know the per-record statuses were inferred from the cached snapshot rather than read live from the provider. To force a live re-check, call `POST /v1/agent/domains/:id/verify`.

### Check One-Click DNS Setup (Domain Connect)

Check if the user's DNS provider supports one-click setup via the [Domain Connect](https://www.domainconnect.org/) protocol. If supported, returns a redirect URL the user can click to approve the DNS records, plus what the link writes (`writes`), what it leaves as it is (`skipped`) and what is still to add by hand (`manualRecords`).

One-click only shows where the DNS provider holds Molted's Domain Connect template at version 2 or 3: Cloudflare holds version 2; Vercel holds an older copy (version 1) and GoDaddy holds none, so those get `supported: false`. A Domain Connect provider is not enough on its own. `templateVersion` in the answer says which version the link was built for.

```
GET /v1/agent/domains/:domainId/domain-connect
```

If supported:
```json
{
  "supported": true,
  "redirectUrl": "https://dash.cloudflare.com/cdn-cgi/access/domain-connect/v2/domainTemplates/...",
  "templateVersion": 3,
  "writes": [
    { "group": "send", "type": "TXT", "name": "resend._domainkey.post.example.se", "value": "p=MIGfMA0..." },
    { "group": "send", "type": "MX", "name": "send.post.example.se", "value": "feedback-smtp.us-east-1.amazonses.com" },
    { "group": "send", "type": "TXT", "name": "send.post.example.se", "value": "v=spf1 include:amazonses.com ~all" },
    { "group": "rsend", "type": "CNAME", "name": "rsend.post.example.se", "value": "send.forge.rmta.net" },
    { "group": "dmarc", "type": "TXT", "name": "_dmarc.post.example.se", "value": "v=DMARC1; p=none; rua=mailto:dmarc@agent.molted.email" }
  ],
  "skipped": [
    { "group": "receive", "code": "mx_exists", "reason": "post.example.se already has an MX record (smtp.google.com). The one-click link leaves it as it is, ...", "records": [ { "record": "Receiving", "type": "MX", "name": "post", "value": "receive.forge.rmta.net", "priority": 10, "status": "pending" } ] }
  ],
  "manualRecords": []
}
```

Before the user clicks, tell them what the link does, from these three fields:

- `writes`: every record the link asks the provider to write, by full DNS name, each with its `group` (`send`, `rsend`, `dmarc`, `receive`).
- `skipped` (template version 3 only, `[]` otherwise): each group the link leaves out, with a `code`, a `reason` written for the user (pass it on as it is), and in `records` the domain's records that stay unwritten because of it. Codes: `dmarc_exists` (the domain has a DMARC record with a stricter policy than `none` or its own report address, kept), `dmarc_inherited` (a parent domain's DMARC record gives it a stricter policy than `none` or already sends reports somewhere, kept, no record added on the subdomain), `name_in_use` (something else is on `_dmarc` or `rsend`, or the domain itself is a CNAME, kept), `mx_exists` (the domain already receives mail elsewhere, kept, Molted does not receive on this domain), `no_inbound_record`, `dns_unchecked` (the name could not be looked up, try again), `not_configured`.
- `manualRecords`: records the link does not write and that are safe to add by hand, in the same shape as in `dnsRecords`. Tell the user to add each one. Each entry carries its `status`, and one that is already `verified` needs nothing. While one is missing, the domain's status stays `partially_verified`. `[]` when there is nothing to add.

A record inside a `skipped` entry is never in `manualRecords`. Never tell the user to add or replace an MX record on a domain that came back with `mx_exists`: their mail would stop arriving where it does today. If they want Molted to receive mail, suggest a subdomain that has no mail of its own. For `dmarc_exists` and `dmarc_inherited`, the fix is to add the `dmarc.rua` address to the existing record's `rua=` tag, never a second record.

If not supported:
```json
{
  "supported": false,
  "reason": "DNS provider does not support Domain Connect"
}
```

Other `reason` values: `Domain is already verified`, `Domain Connect is not configured`, `Could not fetch provider settings`; the provider does not have Molted's one-click template, or has an out-of-date copy (below version 2) or a newer one than Molted can call yet (above version 3); we could not check whether the provider has the template (the query failed, timed out or was not readable); and `The one-click link is not offered because ...`, which names what the domain's records lack or have in a shape the template cannot write: a missing DKIM, SPF `include`, outbound MX or inbound MX, an SPF that is a CNAME, a DKIM that is not a TXT, a record not on its fixed name (`resend._domainkey`, `send`, the domain itself), or an MX host Molted does not recognise (`inbound-smtp.<region>.amazonaws.com`, `receive.forge.rmta.net` and regional forms like `receive-euw1.forge.rmta.net`). Add the records by hand in each case.

**What the link writes, per template version.** With version 3 the records are in four groups and the signed link names the ones it applies: `send` (DKIM on `resend._domainkey`, the SPF record and an MX on `send`; always), `rsend` (the CNAME on `rsend`, when the domain has one and the name is free), `dmarc` (`v=DMARC1; p=none; rua=mailto:<the dmarc.rua address>` on `_dmarc`, only when that adds reporting and changes nothing else, which is when the domain and its parent domains have no DMARC record or only one with a policy of `none` and no report address; such a record on the domain itself is replaced and shown in that write's `replaces`; this also turns on DMARC reports) and `receive` (the inbound MX on the domain itself, only when the domain has no MX of its own). A group that would overwrite something is left out and reported in `skipped`; the link is still offered for the rest. A TXT already on `resend._domainkey` and an MX already on `send` are replaced, nothing else is. A version 3 link is refused outright only when the `send` records are missing or in a shape the template cannot write, or when `send.<domain>` or `resend._domainkey.<domain>` is already a CNAME or could not be looked up (`existingRecords: true`, the `reason` names it).

**Version 2, and when it is refused.** With version 2 there are no groups: the provider writes five records, DKIM, SPF and an MX on `send`, a DMARC record (`v=DMARC1; p=none;`, no report address) on `_dmarc`, and the inbound MX on the domain itself, and the CNAME on `rsend` comes back in `manualRecords`. Any TXT already on `_dmarc` and any MX already on the domain would be replaced, and a provider may not warn first. So for a version 2 provider we look at the domain's DNS before offering the link and answer `supported: false`, with `existingRecords: true` and a `reason` naming the record, when `_dmarc.<domain>` already has a TXT record or CNAME, when the domain has an MX that is not Molted's inbound host, or when the domain is a subdomain where any parent domain (up to the organisational domain) publishes a DMARC record whose policy for subdomains is `quarantine` or `reject` (a `p=none` record on the subdomain would override it; do not publish one there, add the `dmarc.rua` address to the parent's `rua=` tag). If we cannot look the records up, the answer is also `supported: false`. In every one of these cases add the sending records by hand, leave an existing MX on the domain alone, and keep an existing DMARC record: add the `dmarc.rua` address to its `rua=` tag instead of publishing a second record (the `dmarc.ifRecordExists` field says the same).

**Recommended flow:** If `supported` is `true`, send the `redirectUrl` to the user together with what it writes and each `skipped` reason, so they approve DNS changes knowing what stays as it is. After they approve, call the verify endpoint. If `supported` is `false`, share the DNS records from the domain details and guide the user through manual setup.

**Workspaces whose domains Molted sets up.** In such a workspace `POST /v1/agent/domains`, the verify and tracking routes and the Domain Connect check answer `409` with `error: "domain_set_up_by_molted"`: nothing is created or changed, and repeating the request will not help. Tell the user to contact support. Listing and reading domains still work.

### Verify Domain

After the user has configured DNS records (via Domain Connect or manually), trigger verification:

```
POST /v1/agent/domains/:domainId/verify
Content-Type: application/json

{}
```

Once the response shows `"status": "verified"`, the domain is ready to send from.

### Remove Domain

```
DELETE /v1/agent/domains/:domainId
```

Response: `{ "deleted": true }`.

Removing a domain stops all sending on it, so it is a person's decision. In a workspace in `enforce` mode an agent key gets `403 human_decision_required` with `kind: "domain-delete"` and nothing is removed: ask a person to remove it in the portal under Settings > Domains. In `warn` mode it goes through with a `Molted-Deprecation: human-gate` header; with the gate `off` it works.

### Get Domain Warmup Status

Check the warmup progress for a domain. New domains have daily send limits that gradually increase over ~28 days to build sender reputation.

```
GET /v1/agent/domains/:domainId/warmup
Authorization: Bearer <api-key>
```

Response:
```json
{
  "domainId": "domain-uuid",
  "domain": "notifications.example.com",
  "warmupActive": true,
  "skipped": false,
  "firstSendAt": "2026-03-10T12:00:00.000Z",
  "currentDay": 13,
  "dailyLimit": 500,
  "sendsToday": 142
}
```

Warmup schedule: day 0-6 → 100/day, day 7-13 → 500/day, day 14-27 → 2,000/day, day 28+ → 10,000/day. If `skipped` is `true`, warmup limits are bypassed.

If the domain isn't verified yet (or is otherwise not usable as a sender), `warmupActive` is `false` and the response adds a `reason` field, e.g. `"reason": "domain_not_verified"` — there's no real warmup to report because no send can go out from the domain yet. Verify the domain first (`POST /v1/agent/domains/:domainId/verify`), then check warmup again.

#### Deferring over-limit sends (`deferOnWarmup`)

When a marketing send would exceed today's warmup cap, the API schedules it to the earliest future day that still has capacity instead of blocking, returning `status: 'scheduled'` with `reason: 'warmup_defer'` (`warmup_defer`). Transactional sends (template id starts with `_`, or `templates.type = 'transactional'`) are still hard-rejected with `warmup_limit` so they don't get silently delayed.

- The rule is fixed by the template type today: marketing defers, transactional blocks, on `POST /v1/agent/request-send` and on every item of `POST /v1/agent/batch/request-send`.
- `deferOnWarmup` on `POST /v1/agent/request-send` overrides that rule for one send: `true` forces deferral (even for a transactional template), `false` forces a hard reject with `warmup_limit`. It must be a boolean (`400` otherwise). Omit it to get the template-type default. A batch has no such field: every item follows the template-type rule.
- If the caller also passes `scheduledAt`, the explicit schedule wins and the send is still hard-rejected on over-limit (we don't auto-shift explicit schedules).

Deferred responses look like:
```json
{
  "requestId": "req_...",
  "status": "scheduled",
  "scheduledAt": "2026-04-18T09:00:00.000Z",
  "reason": "warmup_defer"
}
```

If the reservation would land more than 30 days out, the API returns a block instead:
```json
{
  "requestId": "req_...",
  "status": "blocked",
  "reason": "warmup_horizon_exceeded",
  "projectedDate": "2026-05-16"
}
```

Use `/v1/agent/simulate-send` or `/v1/agent/simulate-batch` to preview the projected slot before committing; they return `wouldDefer: true` and `scheduledFor: "YYYY-MM-DD"` for over-cap recipients.

### Skip Domain Warmup

Skip the warmup schedule for an established domain. This immediately removes daily send limits imposed by the warmup system, and can't be undone -- a loosening, gated per [Agents may tighten, never loosen](#agents-may-tighten-never-loosen) (`kind: "domain-warmup"`, `id`: the domain id).

```
POST /v1/agent/domains/:domainId/warmup/skip
Authorization: Bearer <api-key>
Content-Type: application/json

{}
```

Response:
```json
{
  "domainId": "domain-uuid",
  "domain": "notifications.example.com",
  "warmupSkipped": true
}
```

### Get Domain Rate Limits

View the current rate limit configuration and usage for a specific domain. All fields are `null` if no custom limits have been set (the global tenant limits apply instead).

```
GET /v1/agent/domains/:domainId/rate-limits
Authorization: Bearer mm_live_...
```

Response:
```json
{
  "maxPerMinute": 100,
  "maxPerHour": 1000,
  "maxPerDay": 10000,
  "perMinute": { "used": 12, "limit": 100, "remaining": 88 },
  "perHour": { "used": 340, "limit": 1000, "remaining": 660 },
  "perDay": { "used": 1200, "limit": 10000, "remaining": 8800 }
}
```

The top-level `maxPerMinute|maxPerHour|maxPerDay` fields mirror the configuration returned by `PATCH /rate-limits` so the same field name works whether you're configuring a limit or observing usage. The per-window object is `null` when no custom limit is configured for that window.

### Update Domain Rate Limits

Set per-domain sending rate limits. Pass `null` to remove a custom limit and fall back to the global tenant default. All fields are optional — only provided fields are updated. Raising a limit, or clearing one to unlimited (`null`) where one was set, is a loosening, gated per [Agents may tighten, never loosen](#agents-may-tighten-never-loosen) (`kind: "domain-rate-limits"`, `id`: the domain id); lowering a limit, or setting one where none existed, always works. A single request touching several fields is a loosening if any one of them loosens.

```
PATCH /v1/agent/domains/:domainId/rate-limits
Authorization: Bearer mm_live_...
Content-Type: application/json

{
  "maxPerMinute": 100,
  "maxPerHour": 1000,
  "maxPerDay": null
}
```

Response:
```json
{
  "id": "domain-uuid",
  "domain": "notifications.example.com",
  "maxPerMinute": 100,
  "maxPerHour": 1000,
  "maxPerDay": null
}
```

### Update Domain Tracking

Enable or disable open and click tracking for a domain. Both are **off by default**. All fields are optional — only provided fields are updated.

Tracking only becomes active once a tracking subdomain CNAME (e.g. `links.example.com`) is added to DNS and verified. When you enable tracking without specifying `trackingSubdomain`, it defaults to `links`. The refreshed `dnsRecords` in the response will include the new `Tracking` CNAME you need to add — verify it with `POST /v1/agent/domains/:domainId/verify`.

```
PATCH /v1/agent/domains/:domainId/tracking
Authorization: Bearer mm_live_...
Content-Type: application/json

{
  "openTracking": true,
  "clickTracking": true,
  "trackingSubdomain": "links"
}
```

Response:
```json
{
  "id": "domain-uuid",
  "domain": "notifications.example.com",
  "status": "pending",
  "openTracking": true,
  "clickTracking": true,
  "trackingSubdomain": "links",
  "dnsRecords": [
    { "type": "CNAME", "name": "links.notifications.example.com", "value": "links1.resend-dns.com", "status": "not_started" }
  ]
}
```

Tracking can also be enabled at creation time by passing `openTracking`, `clickTracking`, and/or `trackingSubdomain` to `POST /v1/agent/domains`.

A request that changes nothing returns the domain as it is (`200`) without contacting the mail provider, so repeating it is safe. Two errors are specific to this route. `409 domain_tracking_refused` means the provider refused the change: `providerStatus` is its HTTP status and `providerMessage` its own reason, and sending the same body again will not help. `502 domain_provider_unavailable` means the provider failed or could not be reached: nothing changed, so retry later.

> **Note:** Click tracking rewrites every link in your emails to redirect through your tracking subdomain, which can affect deliverability — leave it off for purely transactional mail unless you need click metrics. A tracking subdomain can be changed but never removed once set, and Resend limits changes to once per 24 hours.

---
