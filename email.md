---
description: Transactional email from your app on Figala: turning it on, the SMTP variables, your sending domain with three CNAMEs and DMARC, the monthly limits, bounces and the log.
updated: 2026-12-23
nav: App email
---

# App email

Your app can send transactional email (sign-up confirmations, password resets, receipts, notifications) from your own
domain over SMTP. Figala takes the message, keeps it until it is delivered, and records bounces and complaints. There
are no mailboxes, no forwarding and no newsletters: app email is for messages one person gets because they did
something in your app.

## Turn it on

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Or `figala mail enable` and `figala mail domains add example.com`; with MCP: `mail_setup`. Every service of the project
then gets its own SMTP credential through these variables:

| Variable | Value |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS from the first byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | the service's credential |
| `SMTP_FROM` | `noreply@<your domain>` once a sending domain is active; before that, on the free plan `<name>@apps.figala.app`, on a paid plan the test sender |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Reference them in `figala.toml` as `${{mail.SMTP_URL}}`. The credential works only from that service's own
environment; an app elsewhere cannot use it.

## Your sending domain

The sender (`From`, and the envelope) must be on a sending domain of the project, or a subdomain of it. Add the root
(`example.com`); Figala gives three `CNAME` records, and a `DMARC` record if the domain has none:

| Type | Name | Points at |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | a name under `dk.figala.app` (from the output) |
| `CNAME` | `ahasend2._domainkey.example.com` | a name under `dk.figala.app` (from the output) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (bounces come back here) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, only if you have no DMARC yet (tightening it is up to you) |

Your existing mail (MX, SPF of your mailbox provider) does not change. `figala mail domains status example.com` (or
`mail_dns_status`) shows each record with what DNS answers now.

Until a domain is active:

- **On the free plan** there is no sending domain of your own (a custom domain needs a paid plan). The app sends from
  `<name>@apps.figala.app`, where `<name>` is the project's figala.app address, to any recipient. Replies go to the
  project's owner, unless the app sets its own `Reply-To`.
- **On a paid plan** the app can send test messages from `<project>@sandbox.figala.dev`, only to the verified addresses
  of the project's team (50 a day per project).

## Limits

- **Per month**, with the plan: free 200 (at most 50 a day), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  messages; more in packs of 10,000 (not on the free plan). At 80% you get a notice; at 100% the server refuses new messages (`550 [mail.quota]`) until the next
  month or a pack.
- **In a new project's first 14 days**: at most 100 messages a day on a paid plan (the free plan stays at 50 a day).
- **One recipient per message**, at most 10 MB.
- **Bulk sending is refused.** If the same message goes to many different addresses within an hour (20 for a new
  project), sending stops for the project: this is what a hijacked contact form looks like.
- A temporary refusal is `451`: retry later, as SMTP clients do by themselves.

## Bounces, complaints and the log

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

A hard bounce or a spam complaint puts the address on the project's suppression list: messages to it are refused with
`550`, so your sender reputation stays clean. If the address works again, remove it with
`figala mail suppressions remove <address>`. With MCP: `mail_log`, `mail_suppressions`.

## Outgoing SMTP to other providers

The servers do not allow outgoing connections on ports 25, 465 and 587 to the internet. To send through another
provider (a newsletter service, for example), use its HTTP API.
