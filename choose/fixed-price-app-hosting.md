---
description: App hosting with a fixed monthly price instead of usage-based billing: what is in the price, what happens above the limit, and which "fixed" prices still have a traffic fee.
updated: 2026-12-30
nav: Fixed-price app hosting
---

# App hosting with a fixed monthly price

**Short answer.** Figala, Pethost, Sliplane and Hostim.dev sell app hosting at a price that does not grow with traffic. Render
and DigitalOcean App Platform have fixed instance prices with a traffic fee above an allowance, so their invoice can grow.
Railway, Vercel, Fly.io, Northflank and Upsun bill what you use. With a fixed price the question to ask is: what happens at
the limit?

This page is written by Figala. The facts about the others come from their own pages, read on 23 December 2026 and listed
under [Sources](sources.md#fixed-price-app-hosting). <!--netto-->Prices are net, a month.<!--/netto--><!--de: Prices are a month. The other providers' prices are net; Figala's includes {afa}, with the net amount beside it.-->

## Prices that do not grow

| Platform | Price | What you get | Database | At the limit |
|---|---|---|---|---|
| **Figala** Pro | 12 €<!--ar--> a project | up to 3 services in 1 GB of memory and 2 vCPU, a custom domain, 2,500 emails, 25 GB of files, 500 GB of traffic | Postgres, MariaDB or Valkey included, Postgres with restore to any minute of 14 days | the app slows down or restarts; you get a notice at 80%; no overage fee |
| **Figala** Business | 29 €<!--ar--> for three projects | 4.5 GB of memory and 6 vCPU shared by the projects, a custom domain for each, 7,500 emails, 75 GB of files, 1.5 TB of traffic; one more project is 9 €<!--ar--> | included, from the shared memory | the same |
| **Pethost** Starter | 9.99 € | a machine with 2 vCPU, 3 GB of memory and 30 GB of disk, for any number of projects that fit | on the same machine | above a daily average of 100 Mbit/s the machine is slowed to 100 Mbit/s; no extra bill |
| **Sliplane** Starter server | 9 € | 1 vCPU, 1 GB of memory, 20 GB of disk, any number of services | your own container; managed Postgres from 19 € | no hard cap on traffic; under 1 TB is "clearly fine", lasting excess is discussed with you |
| **Hostim.dev** | from 2.50 € an app | 1 vCPU, 1 GB of memory | Postgres with 256 MB for 0 €, 1 GB for 1 € | traffic is not metered; the terms allow suspension for excessive use, without a number |
| **Coolify Cloud** | $5 for two servers | the control panel; you bring the servers | on your server | your server's own rules |

## Fixed price, with a fee above an allowance

| Platform | Price | Traffic included | Above it |
|---|---|---|---|
| **Render** | $7 for an app with 512 MB; Postgres from $6 | 5 GB on Hobby, 25 GB on Pro | $0.15 a GB |
| **DigitalOcean App Platform** | $5 for an app with 512 MiB; a development database for $7, a managed one from $15 | 50 GiB | $0.02 a GiB |
| **Dokploy Cloud** Hobby | $19.99 with a server | 2 TB | $0.03 a GB |

**Heroku** is between the two: a Basic dyno costs $7 and an Essential-0 Postgres $5, and the traffic has a soft limit of 2 TB
an app; we found no fee per GB. **Hostinger** offers web apps from $3.99 a month if you pay 48 months in advance, renewed at
$16.99; the database is MySQL.

## The three questions

1. **Can the invoice grow by itself?** Traffic, build minutes, storage and emails are the usual items. On Figala none of
   them can: a larger plan or an add-on is always your decision, in the checkout.
2. **What does the app do at the limit?** It can slow down, restart, answer with errors or be suspended. Each of these is
   better known before the busy day.
3. **What is outside the price?** Add the database, its backups, a second service, email and the custom domain, and
   compare that sum. [What hosting a small SaaS costs](small-saas-hosting-cost.md) does it for one workload, and
   [Hosting prices](hosting-prices.md) lists each item for 24 platforms.

## Fixed price and AI agents

An agent that works on your app deploys often and may start services on its own. With usage-based billing every step costs
something, and you see it later. With a fixed price the agent can reach a limit, not a larger invoice. On Figala no tool of the
agent can pay or change the plan: it gives you the checkout link, and you decide.

## When usage-based billing is better

- **Your app runs a few minutes a day:** you pay for minutes. Figala's free plan is another answer: the app sleeps when nobody
  visits it, and costs nothing.
- **Your load has high peaks:** usage-based platforms add machines by themselves. On a fixed plan you buy the memory for the
  peak.
- **You need more than one region.** Figala has one.

## Questions

### Does Figala throttle traffic?

No. On a paid plan the monthly traffic is a guide: you get a notice at 80%, and if you exceed it permanently we contact you and
propose a suitable plan. There is no extra charge and no automatic slowdown. On the free plan it is a hard limit of 10 GB: above
it the app shows a notice page until the end of the month.

### Is the price per app or per account?

On Free and Pro it is per project: web, worker, cron job, database, files and email together. Business is one price for the
organization with three projects.

### Do the prices include tax?

<!--netto-->No. All prices on this page are net. Figala's checkout adds the local tax and shows the total before the order.<!--/netto--><!--de: Figala's price includes {afa}, with the net amount beside it for businesses with a valid VAT ID. The other providers' prices are net, as they publish them.-->
