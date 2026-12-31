---
description: Notifications from Figala by e-mail, webhook, Slack, Discord and Telegram: the events, the signed webhook request and how to verify it, retries for 24 hours, and how to connect each channel.
updated: 2026-12-26
nav: Notifications and webhooks
---

# Notifications and webhooks

Figala tells you when something needs your attention: a deployment failed, a domain went live, a limit is close, a
backup is failing. Each event can go to e-mail, to your own endpoint as a signed webhook, and to Slack, Discord or
Telegram. You choose per event on the **Notifications** page of your organization's settings, or with the
[API](/docs/api).

## Channels

| Channel | How to connect | What arrives |
|---|---|---|
| E-mail | always on | a message to every owner and admin with a verified address |
| Webhook | an https URL of yours | a signed JSON `POST` for each event |
| Slack | an incoming webhook URL (`https://hooks.slack.com/services/…`) | a short message with a link |
| Discord | a channel webhook URL (`https://discord.com/api/webhooks/…`) | a short message with a link; mentions are off |
| Telegram | a one-time link to the Figala bot, in a private chat or a group | a short message with a link |

An organization can have up to 10 channels. A new Slack, Discord or Telegram channel gets a test message right away.
Destinations are stored encrypted; the dashboard and the API show only the host and the last four characters.

## Events

| Event | When | E-mail by default |
|---|---|---|
| `deployment.failed` | a build or a start failed, in any environment | yes |
| `deployment.succeeded` | a new deployment is live in production | no |
| `deployment.rolled_back` | a rollback is live in production | no |
| `deployment.created` | a deployment was queued | no |
| `preview.approval_required` | a pull request from a fork waits for your approval | yes |
| `job.finished` | a one-off job finished or failed | no |
| `service.crashed` | a live service in production keeps restarting: 3 restarts within 10 minutes, or 4 within 30; `data.restarts` has the count and the window, `data.exit` the last exit code | yes |
| `service.oom` | a live service in production ran out of memory and was restarted; `data.memory.limit_mb` is its limit, `data.memory.plan_limit_mb` the app memory of the project under its plan, `data.memory.instances` the number of instances it runs in (they share that memory) | yes |
| `service.down` | a live app of a paid project stopped answering on its `figala.app` address (three checks in a row from outside: no connection or a 5xx); once per outage | yes |
| `service.recovered` | the app answers again after an outage; `data.outage.down_minutes` is the length | yes |
| `service.errors` | many requests to a live app of a paid project end with a server error: at least 10 responses with a 5xx within 5 minutes, and at least 20% of all; `data.errors` has the count, the number of requests and the percentage | yes |
| `domain.verified` | a custom domain is verified and its certificate is being issued | yes |
| `certificate.issued` | a custom domain is live over HTTPS | yes |
| `domain.failed` | a custom domain setup is stuck or its records are gone | yes |
| `domain.down` | a live custom domain stopped answering (three checks in a row from outside: no connection or a 5xx); once per outage | yes |
| `domain.recovered` | the domain answers again after an outage; `data.domain.down_minutes` is the length | yes |
| `certificate.expiring` | the certificate of a live custom domain expires within 7 days (renewal is stuck) | yes |
| `mail.domain_verified` | a sending domain for app email is ready | yes |
| `mail.domain_failed` | a sending domain cannot send (records gone, setup expired, paused) | yes |
| `mail.suspended` | app email sending was suspended, or the shared address was closed for the project (bounces or complaints over the threshold) | yes |
| `quota.warning` | a limit is at 80% | yes |
| `quota.reached` | a limit is reached | yes |
| `project.plan_changed` | a project moved to another plan, for example back to the free plan when a paid contract ended | yes |
| `project.paused` | a free project is paused after 7 days without real traffic | always |
| `project.deletion_warning` | a paused free project will be deleted in 30 or in 7 days; a fresh export of its data is being prepared, downloadable on the project page for 7 days once finished | always |
| `project.deleted` | a paused free project was deleted after six months | always |
| `project.first_live` | the first app of the organization is live; once per organization, `data.url` is its address | yes |
| `project.setup_stuck` | nothing is live yet, at least two deployments failed, and 30 minutes passed since the last one; once per organization, `data.failure` has the reason | yes |
| `project.first_steps` | an hour after sign-up there is no project yet; once per organization | yes |
| `project.empty` | an hour after the last project was created, nothing was ever added to it; once per organization | yes |
| `project.next_step` | two days after sign-up no agent is connected, or no app is live; once per organization, `data.state` is `none`, `connected` or `live` | yes |
| `billing.payment_failed` | a payment failed | always |
| `database.backup_failed` | continuous backup of a database is failing | yes |
| `database.restore_test_failed` | the monthly restore test of a database failed | yes |
| `database.restored` | a restore finished | no |
| `security.scan_findings` | the check before deploy found a secret in the code, a critical vulnerability or a committed `.env` | always |
| `maintenance.scheduled` | Figala announced maintenance of the platform: planned at least 5 days ahead, an urgent security fix with shorter notice; `data.maintenance` has the title, the kind, the start, the end and the affected components | always |
| `maintenance.reminder` | the announced maintenance starts in 24 hours | always |
| `maintenance.canceled` | the announced maintenance will not happen; `data.maintenance.cancel_reason` says why | always |

### Events of an agency

An organization that is registered with [Figala for Agencies](agencies.md) has seven more. They are about its clients, wherever the
project lives, and arrive in the agency's organization.

| Event | When | E-mail by default |
|---|---|---|
| `agency.lead_created` | somebody filled in your lead form; `data.client` is the new card, `data.message` the text | yes |
| `agency.comment` | a client wrote a comment on a version, or asked for changes (`data.comment.changes_requested`) | yes |
| `agency.version_approved` | a client approved a version; `data.version` has its number and name | yes |
| `agency.request_created` | a client sent a request from the client room | yes |
| `agency.document_signed` | a client signed, accepted or declined a document; `data.document.status` says which | yes |
| `agency.client_launched` | a client took over their project and the plan is paid; `data.commission` is `false` when no share is due | yes |
| `agency.client_payment_failed` | the payment of a connected client failed | yes |

`service.crashed`, `service.oom` and `service.errors` come at most once an hour per service, and each of them at most once a
day for the same deployment; they stay silent while the service sleeps or is stopped. While the service deploys, only
`service.oom` of the running version is sent: a crash of the new version comes as `deployment.failed`. Every single restart is in
`figala status` and, as a line from Figala, in the [log](cli.md#figala-logs).

The uptime check is one `GET /` a minute from a machine in Helsinki, outside the platform. An app with a live custom domain is
checked on that domain (`domain.down`, `domain.recovered`), every other app of a paid project on its `figala.app` address. Any
answer below 500 counts as up, a login page or a 404 too. Apps of free projects are not checked: the requests would keep them
awake.

E-mail cannot be turned off for `billing.payment_failed`, `security.scan_findings`, the free project events
(`project.paused`, `project.deletion_warning`, `project.deleted`) and platform maintenance (`maintenance.*`; the live
status and every incident are on https://status.getfigala.com). A new webhook, Slack, Discord or Telegram channel gets
the failed and live deployments, outages, server errors, crashes and out-of-memory restarts in production, previews waiting for approval,
domains, the free project events, failing backups and restore tests, security findings, and platform maintenance; you can change this per
event.

## The webhook request

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: Figala-Webhooks/1 (+https://figala.dev/docs/webhooks)
Figala-Event: deployment.failed
Figala-Event-Id: evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB
Figala-Delivery: 01JD7Q2X6B8N4P2R7S5T3V9W1X
Figala-Signature: t=1763812345,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd

{"id":"evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB","type":"deployment.failed","created_at":"2026-11-22T10:12:25.000Z",
 "org":{"id":"…","slug":"acme"},"project":{"id":"…","name":"shop"},
 "data":{"deployment":{"id":"…","status":"failed","trigger":"build","reason":"deploy.predeploy_failed: …",
                       "cause":"The app needs a variable it did not get: DATABASE_URL.",
                       "fix":"Create a database for the project: figala db create. …"},
         "service":{"id":"…","name":"web"},"environment":{"id":"…","name":"production","kind":"production"}}}
```

- `id` is the same on every retry of the same event: process each `id` once.
- `deployment.cause` and `deployment.fix` say what the log shows and the first step; both are null when the cause is not known. The
  e-mail says the same.
- `ping` is the test event (from **Send test** on the page, or `POST /v1/webhooks/{id}/test`).
- Answer with any `2xx` within 10 seconds. Redirects are not followed.

## Verify the signature

The signing secret (`fgl_whsec_…`) is shown once, when you create the webhook or rotate its secret. The signature is
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Compute it over the raw body, before parsing the JSON, and reject a
`t` more than 5 minutes away from your clock.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyFigala(header, rawBody, secret, toleranceSeconds = 300) {
  const parts = Object.groupBy(header.split(","), (p) => p.slice(0, p.indexOf("=")));
  const t = Number(parts.t?.[0]?.slice(2));
  if (!Number.isInteger(t) || Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest();
  return (parts.v1 ?? []).some((p) => {
    const got = Buffer.from(p.slice(3), "hex");
    return got.length === expected.length && timingSafeEqual(got, expected);
  });
}
```

After a secret rotation, every request carries two `v1` values for 24 hours, one with the new and one with the
previous secret, so you can switch without missing an event.

## Retries

A delivery that does not get a `2xx` is retried at about 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours, 12 hours
and 24 hours after the event (8 attempts). A `429` with `Retry-After` is respected. After 10 failed deliveries in a row
the channel is disabled and the owners get an e-mail; enable it again on the page. Slack and Discord channels are
disabled at once when the destination is gone (the channel was archived or the webhook deleted), Telegram when the bot
was blocked or removed from the group. The last 50 deliveries of a channel, with the response code, are on the page
and at `GET /v1/notification-channels/{id}/deliveries`; a failed one can be sent again.

## Webhook addresses

The URL must start with `https://`, contain no user name or password, use port 443 or 1024-65535, and resolve to public
addresses only. This is checked when you add the webhook and again before every request, and the request goes to the
address that was checked.

## Connect Slack, Discord or Telegram

- **Slack:** in Slack, create an incoming webhook for the channel (an app with Incoming Webhooks turned on), copy its
  URL, and paste it on the page under **Slack**.
- **Discord:** in the channel settings, **Integrations**, **Webhooks**, create a webhook, copy its URL, and paste it under
  **Discord**.
- **Telegram:** choose **Connect** under **Telegram**. The link opens the Figala bot; press **Start** (or pick a group to
  add the bot to). The link is valid for 30 minutes and works once.
