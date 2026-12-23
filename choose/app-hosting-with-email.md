---
description: Which app hosting platforms can send your app's email (sign-in links, receipts), what it costs, and which ones block the SMTP ports 25, 465 and 587.
updated: 2026-12-23
nav: Hosting that sends email
---

# App hosting that can send email

**Short answer.** Most app platforms do not send email, and several block the SMTP ports, so your app needs a second provider with
an HTTP API. Email from the app is part of the plan at Figala and Upsun. Nodion and Scaleway have their own service with a price per
message, Cloudflare includes 3,000 messages in Workers Paid, Heroku and Clever Cloud offer it as an add-on.

This page is written by Figala. The facts about the others come from their own pages, read on 23 December 2026 and listed
under [Sources](sources.md#hosting-that-sends-email). It is about **transactional** email: a sign-in link, a receipt, a notification. Newsletters need a
newsletter service on every platform.

## Is email in the plan?

| Platform | Email from the app | Price |
|---|---|---|
| **Figala** | in every plan, over SMTP, from your own domain on the paid ones | 200 messages a month on Free, 2,500 on Pro, 5,000 on Business |
| **Upsun** | in the plan, a relay through SendGrid; no delivery guarantee | included |
| **Nodion** | its own SMTP relay | 0.00025 € a delivered message |
| **Scaleway** | its own service, a separate product | 300 messages free, then 0.25 € per 1,000 |
| **Cloudflare** | its own service with Workers Paid, over an API or SMTP | 3,000 a month included, then $0.35 per 1,000 |
| **Clever Cloud** | an add-on (MailPace) | by the size of the add-on |
| **Heroku** | add-ons of other companies | set by each company |
| **Scalingo**, **Hostim.dev** | no, they say so | |
| **Pethost** | not included; it names the ports that work with another provider | |

For Render, Railway, Vercel, Fly.io, Sliplane, Northflank and Zerops we found no email service of their own in their
documentation.

## Which platforms block SMTP

If your framework sends over SMTP, check this first: the app works on your computer, and on the server the connection times
out.

| Platform | Port 25 | Port 465 | Port 587 |
|---|---|---|---|
| **Figala** | closed | closed to others, open to its own `smtp.figala.app` | closed |
| **DigitalOcean App Platform** | closed | closed | closed |
| **Pethost** | closed | closed | closed; 2525 and 2587 work |
| **Railway** on Free, Trial and Hobby | closed | closed | closed; open from Pro |
| **Render** on free web services | closed | closed | closed; on paid ones only 25 is closed |
| **Scaleway** Serverless Containers | closed | closed | not in the closed list |
| **Zerops** | closed | closed | open |
| **Vercel**, **Upsun** | closed | open | open |
| **Scalingo**, **Koyeb** | closed | not documented | the recommended port |
| **Heroku** | closed on the Common Runtime | not documented | not documented |

For Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev and Fly.io we found no list of closed ports.

Platforms close these ports because one hijacked app that sends spam ruins the address of everybody on the same server.

## Send email from your app on Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

After the next deployment every service has `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` and
`SMTP_FROM`. Any library that speaks SMTP works with them:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

For your own domain add three `CNAME` records; Figala signs the messages with DKIM and handles the bounces. Your mailbox at Google
or Microsoft does not change. Until the domain is active, the free plan sends from an address under `apps.figala.app`, and a paid
plan sends test messages to your team. Everything else is on [App email](../email.md).

Your agent can do it too:

<!-- prompt -->

> Turn on email for this app on Figala, send the password reset from example.com, and tell me which DNS records to add.

<!-- /prompt -->

## When a separate email provider is better

- **More than about 15,000 messages a month,** or a dedicated IP address.
- **Newsletters and marketing.** Figala refuses bulk sending: if one message goes to many addresses, sending stops.
- **Receiving email.** Figala does not receive messages for your app.
- **Your other apps send through the same provider already.** Use its HTTP API on Figala; it goes over port 443, which is
  open.

## Questions

### Do I need SPF, DKIM and DMARC?

Yes, on every platform. Without them the message lands in the spam folder. On Figala the three `CNAME` records contain SPF and
DKIM, and we show a DMARC record if your domain has none.

### What happens above the monthly limit?

On Figala you get a notice at 80%. At 100% the server refuses new messages with a clear error until the next month or until you buy a
pack of 10,000. There is no automatic charge.

### Can I see whether a message arrived?

`figala mail log --recipient anna@example.org` shows what happened to each message. An address that bounced goes on a
suppression list, so your domain keeps its reputation.
