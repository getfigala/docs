---
description: One small SaaS (web, worker, hourly cron, Postgres with point-in-time restore, files, 2,000 emails) priced at seven hosting platforms, item by item, plus the cheapest Postgres plans with point-in-time restore.
updated: 2026-12-26
nav: What a small SaaS costs
---

# What it costs to host a small SaaS

**Short answer.** For a web service, a worker, an hourly cron job, Postgres with point-in-time restore, some files and 2,000
emails a month, we count 12 €<!--ar--> on Figala Pro, 15 € on your own server with Coolify, 20 to 31 € on Railway, 43 € on Fly.io, 48 €
on Render, 60 € on Heroku and 75 to 143 € on Vercel with Neon. The database with restore is usually the largest item. Email is
included at Figala and extra at the others.

This page is written by Figala. The calculation uses the providers' public price lists, read on 22 December 2026 and listed
under [Sources](sources.md#what-a-small-saas-costs). We read them again every month.<!--de:  The amounts of the other providers are net, as they publish them; Figala's includes {afa}, with the net amount beside it.-->

## The workload

| Part | Size |
|---|---|
| Web service, always on | 0.5 vCPU, 512 MB |
| Worker, always on | 0.25 vCPU, 256 MB |
| Cron job | one minute every hour |
| Postgres | 2 GB, daily backups and point-in-time restore |
| Files | 5 GB |
| Traffic | 50 GB out |
| Email | 2,000 messages |
| Team | two people |
| Region | in the EU |

## The bill, a month, net

| Platform | Total | In the provider's currency | The largest item | Restore window | Email |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €<!--ar-->** | <!--netto-->12 €<!--/netto--><!--de: 12 € net--> | the plan; everything is in it | any minute of 14 days | included, 2,500 |
| **Coolify Cloud** with a Hetzner server | **14.67 €** | $5 + 9.99 € | the server; updates, backups and incidents are your work | scheduled dumps only | extra |
| **Railway** Pro | **20.02 to 31.38 €** | $21.40 to $33.54 | web and database; depends on how busy the processor is | about 4 weeks | extra |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, with a standby machine | 10 days | extra |
| **Render** Pro | **47.94 €** | $51.25 | the workspace for two people, $25 | 7 days | extra |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | up to 4 days | extra |
| **Vercel** Pro with Neon | **75.20 to 142.95 €** | $80.39 to $152.81 | two seats, and the processor time | 7 days | extra |

Converted at the European Central Bank's rate of 22 December 2026: 1 € = $1.069. **Extra** email means a second provider:
Resend, for example, is free up to 100 emails a day and costs $20 a month above that.

Every item, with the assumption under it, is on our comparison pages: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) and
[Coolify](https://figala.dev/compare/coolify). They also show a hobby project and an agency with ten sites, and where the other
platform comes out better.

## How the total can go down

- **Without point-in-time restore.** With daily backups only, Heroku costs $23.12, and Fly.io much less with a Postgres you run
  yourself on a machine. You can then lose up to a day of data.
- **Alone.** Render's workspace for one person has no monthly fee: the total is then about $29, with less traffic included and
  a restore window of 3 days.
- **On your own server.** The server is cheap; your time is the price. Count the updates, the backup you have to test, and
  who is awake when the disk is full.
- **On a free plan.** For a test or a side project. Figala's has a web service, a cron job and a Postgres with daily
  backups for 0 €, but no separate worker and no custom domain, and the app sleeps when nobody visits it.

## How the total can go up

- **Traffic.** 50 GB is little. Usage-based platforms and the ones with an allowance bill every GB above it. See
  [Fixed-price app hosting](fixed-price-app-hosting.md).
- **More memory.** On fixed plans you move to a larger one; on usage-based ones the bill follows the memory.
- **A second environment.** A staging copy doubles the web, the worker and the database on most platforms.
- **People.** Some platforms charge per seat.

The single prices behind such a bill, at 24 platforms, are under [Hosting prices](hosting-prices.md); that table is also a CSV
file you can reuse.

## Postgres with point-in-time restore: the smallest plans

A daily backup gives back last night. Point-in-time restore gives back the minute before the wrong `DELETE`. These are the
smallest plans where we found it documented:

| Database | Smallest plan with it | Price a month | How far back |
|---|---|---|---|
| **Neon** | Free | $0 | 6 hours |
| **Nodion** | 256 MB with the backup option | 1.80 € | 7 days |
| **PlanetScale Postgres** | PS-5, one node | $5 | 2 days |
| **Render** | 256 MB on a Hobby workspace | $6 | 3 days |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 days |
| **Crunchy Bridge** | Hobby-0 | $9 and storage | 10 days |
| **UpCloud** | Developer, 1 GB | 9 € | 3 days |
| **Figala** Pro | 512 MB, in the plan with the app | 12 €<!--ar--> | 14 days |
| **DigitalOcean** | one node, 1 GB | $15 | 7 days |
| **Sliplane** | PG Starter | 19 € | 7 days |
| **Ubicloud** | hobby-1 | $19.54 | 7 days |
| **Fly.io** | Managed Postgres Basic | $38 and storage | 10 days |
| **Heroku** | Standard-0 | $50 | up to 4 days |
| **Aiven** | Startup | $75 | 2 days |
| **Supabase** | Pro with the add-on | $125 | 7 days |

Railway keeps about four weeks without a separate fee, but bills the storage it uses; it is off by default. Hostim.dev says
that it has none. For Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio and Ploi Cloud we found nothing about it in their
documentation.

Ask three more questions: does the restore go **next to** the running database or over it, how long does it take, and has
anybody tried it. On Figala it goes into a new database next to the old one; you compare the two and then switch. Once a month
we restore the backup of every paid Postgres into a temporary cluster and count its tables and rows, and the result is on the
database's page. [Databases](../databases.md)

## Questions

### Why is the database so expensive?

A managed Postgres is a machine of its own, often with a standby, and somebody keeps the backups. On Figala Pro the
database has 512 MB of memory and no standby. If a server is lost, we restore the
database on another one; at most about a minute of data can be lost.

### Is Pro enough when the app grows?

Pro has 1 GB of memory and 2 vCPU for the app, 5 GB of database and 500 GB of traffic. Above that the next step is an add-on,
or Business (29 €<!--ar-->) when you have a second and a third project. The app does not get an invoice by itself: it reaches a limit, you get a notice, and you decide.

### Can I check the numbers?

Yes. The [sources](sources.md#what-a-small-saas-costs) are public, the assumptions are on the comparison pages. If you find a mistake, write to support@figala.dev and we
correct it.
