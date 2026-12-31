---
description: What 24 hosting platforms charge for an always-on app, a Postgres with backups, traffic and a second person, with the source and the date of every price. Free to reuse as CSV and JSON.
updated: 2026-12-31
nav: Hosting prices
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# Hosting prices, read again every month

**Short answer.** Of the platforms we read on 30 December 2026, the lowest prices for an always-on app with at least 512 MB are Nodion (2.00 €), Zerops (2.08 €) and Hostim.dev (2.50 €), and for a managed Postgres with daily backups Hostim.dev (1.00 €), Zerops (1.37 €) and Nodion (1.80 €). An app together with a database that restores to any moment starts at 3.80 € (Nodion) and goes up to 53.79 € (Heroku); Figala's 12 €<!--ar--> is the second lowest of the 9 that sell both.

This page is written by Figala, so check us: every price links to the page we read it on, on 30 December 2026 (last correction: 31 December 2026), and Figala stands in
the tables where its price puts it. <!--netto-->All prices are a month and before VAT.<!--/netto--><!--de:All prices are a month. The other platforms' prices are before VAT; Figala's includes {afa}, with the net amount beside it.--> We
convert at the European Central Bank's rate of 30 December 2026 (1 € = $1.0597, CHF 0.921). The next reading is in January 2027.

## An app and its database on one platform

The lowest price for an always-on app with at least 512 MB, plus the lowest for a managed Postgres you can restore to any moment,
at the platforms that sell both. The sizes differ, so read the columns beside the price.

| Platform | App and database, a month | The app | The database | Restore to any moment of the last |
|---|---|---|---|---|
| Nodion | **3.80 €** | 512 MB | 256 MB, 4 GB disk | 7 days |
| **Figala** | **12 €<!--ar-->** | 1 GB, up to 3 services | 512 MB, 5 GB disk | 14 days |
| Render | **12.56 €** | 512 MB | 256 MB, 1 GB disk | 3 days |
| Railway | **18.87 to 28.45 €** | 512 MB | 512 MB, 1 GB disk | 28 days |
| DigitalOcean | **19.02 €** | 512 MB | 1 GB, 10 GB disk | 7 days |
| Scalingo | **21.60 €** | 512 MB | 512 MB, 10 GB disk | 7 days |
| Sliplane | **28.00 €** | 1 GB | 1 GB, 10 GB disk | 7 days |
| Fly.io | **40.14 €** | 512 MB | 1 GB, 1 GB disk | 10 days |
| Heroku | **53.79 €** | 512 MB | 4 GB, 64 GB disk | 4 days |

A real project often needs more: a worker, a cron job, files, email and a second person. [What a small SaaS costs](small-saas-hosting-cost.md)
adds those up at seven platforms.

## One always-on app

The smallest paid way to keep one web app with at least 512 MB of memory running all month, in the EU where the platform has it.
Plans that put the app to sleep are left out, and so are free plans.

| Platform and plan | In euros | As published | Memory | Region | Good to know |
|---|---|---|---|---|---|
| Nodion, DS-G2-512MB | **2.00 €** | [2.00 €](https://www.nodion.com/en/pricing/) | 512 MB | EU | shared CPU |
| Zerops, shared core, metered | **2.08 €** | [$2.20](https://docs.zerops.io/billing/pricing)* | 512 MB | EU | scales memory up and down by itself; the price follows |
| Hostim.dev, sa-1-1 | **2.50 €** | [2.50 €](https://hostim.dev/pricing) | 1 GB | EU | shared CPU; Germany |
| Fly.io, shared-cpu-1x, 512 MB | **4.02 €** | [$4.26](https://docs.fly.io/about/pricing)* | 512 MB | Frankfurt | volumes and IPv4 are extra |
| DigitalOcean App Platform, apps-s-1vcpu-0.5gb | **4.72 €** | [$5.00](https://docs.digitalocean.com/products/app-platform/details/pricing/) | 512 MB | EU | shared CPU |
| Railway, Hobby, metered | **4.72 to 14.15 €** | [$5.00 to $15.00](https://docs.railway.com/pricing/plans)* | 512 MB | EU | the $5 plan fee is credited against usage |
| Northflank, nf-compute-20 | **5.10 €** | [$5.40](https://northflank.com/pricing)* | 512 MB | EU |  |
| Clever Cloud, nano | **6.00 €** | [6.00 €](https://api.clever-cloud.com/v4/billing/price-system?zone_id=par)* | 582 MB | Paris | billed by the second; shared CPU |
| Scaleway Serverless Containers, 0.25 vCPU, 512 MB, minimum scale 1 | **6.27 €** | [6.27 €](https://www.scaleway.com/en/pricing/serverless/)* | 512 MB | Paris | the free tier counts once per account |
| Heroku, Basic | **6.61 €** | [$7.00](https://www.heroku.com/pricing/) | 512 MB | EU | shared CPU |
| Render, Starter (0.5c-512mb) | **6.61 €** | [$7.00](https://render.com/pricing) | 512 MB | EU |  |
| Sliplane, Starter server | **9.00 €** | [9.00 €](https://sliplane.io/pricing) | 1 GB | EU | the price of the server; any number of services share it |
| Pethost, Starter | **9.99 €** | [9.99 €](https://pethost.dev/) | 3 GB | EU | a whole machine for all your projects, 30 GB disk; databases run on it, with nightly backups kept 14 days |
| Upsun, 0.1 CPU, 864 MB | **10.64 €** | [10.64 €](https://upsun.com/pricing/)* | 864 MB | EU | from the second project on, 9.00 € a project on top; the first project's fee is credited |
| **Figala**, Pro | **12 €<!--ar-->** | [Pro](https://figala.dev/pricing.md) | 1 GB | EU | 1 GB for up to three services; the price also holds the Postgres below, 25 GB of files and 2,500 emails |
| Ploi Cloud, 1 GB | **13.88 €** | [13.88 €](https://ploi.cloud/pricing) | 1 GB | EU | billed per hour |
| Scalingo, M | **14.40 €** | [14.40 €](https://scalingo.com/pricing) | 512 MB | Paris or Outscale | 256 MB (S) is 7.20 € |
| Deploio, Mini | **19.00 €** | [CHF 17.50](https://www.deplo.io/en/pricing/) | 512 MB | Switzerland | 256 MB (Micro) is CHF 8.75 |

\* We computed this one; [the sums are below](#how-we-computed-the-metered-prices).

## Managed Postgres with backups

The smallest paid Postgres with at least daily backups and 1 GB of disk. Where the disk costs extra, 1 GB is counted. "Any moment"
is point-in-time restore: how far back you can go, to the second or the minute. Some platforms appear twice, because that needs a
larger plan.

| Platform and plan | In euros | As published | Memory, disk | Backups | Any moment | Good to know |
|---|---|---|---|---|---|---|
| Hostim.dev, sp-1 | **1.00 €** | [1.00 €](https://hostim.dev/docs/billing/pricing-model/) | shared, 1 GB | daily, kept 7 days | no | shared server; a 256 MB database is free with every project |
| Zerops, one container, 0.25 GB, metered | **1.37 €** | [$1.45](https://docs.zerops.io/billing/pricing)* | 256 MB, 1 GB | daily, at least 7 kept | no | grows by itself; the price follows |
| Nodion, DS-G2-256MB with backups | **1.80 €** | [1.80 €](https://www.nodion.com/en/pricing/)* | 256 MB, 4 GB | nightly, kept 7 days | 7 days | backups are off until you add them |
| Fly.io, Managed Postgres, Developer | **3.77 €** | [$4.00](https://docs.fly.io/postgres/developer-plan.md) | 256 MB, 1 GB | daily, kept 1 day | no | two machines; storage grows to 5 GB in the price; pauses when idle |
| Heroku, Essential-0 | **4.72 €** | [$5.00](https://www.heroku.com/pricing/) | shared, 1 GB | daily once scheduled, kept 7 days | no | shared server |
| PlanetScale, PS-5, single node | **4.72 €** | [$5.00](https://planetscale.com/pricing.md?region=eu-central) | 512 MB, 10 GB | every 12 hours, kept 2 days | 2 days | Frankfurt |
| Clever Cloud, XXS Small Space | **5.25 €** | [5.25 €](https://api.clever-cloud.com/v2/products/addonproviders) | 512 MB, 1 GB | daily, kept 7 days | no | Paris; point-in-time restore on request to support |
| Render, 0.1c-256mb | **5.95 €** | [$6.30](https://render.com/pricing)* | 256 MB, 1 GB | continuous | 3 days | 7 days on the Pro workspace |
| Deploio, Economy, 1 GB | **5.97 €** | [CHF 5.50](https://www.deplo.io/en/pricing/) | shared, 1 GB | daily, retention not stated | no | Switzerland; shared server, up to 20 connections |
| Scalingo, Starter 512M | **7.20 €** | [7.20 €](https://scalingo.com/pricing) | 512 MB, 10 GB | daily, kept 7 days | 7 days | Paris or Outscale |
| Crunchy Bridge, Hobby-0 | **8.59 €** | [$9.10](https://docs.crunchybridge.com/concepts/plans-pricing)* | 512 MB, 1 GB | continuous | 10 days | US price; no EU price printed |
| Scaleway, DB-DEV-S | **11.33 €** | [11.33 €](https://www.scaleway.com/en/pricing/managed-databases/)* | 2 GB, 1 GB | daily, kept 7 days | no | Paris; no point-in-time restore found |
| **Figala**, in Pro | **12 €<!--ar-->** | [Pro](https://figala.dev/pricing.md) | 512 MB, 5 GB | continuous | 14 days | not sold alone: the price also holds the app above; every database is restored once a month as a test |
| Ploi Cloud, 1 GB, 1 node | **14.00 €** | [14.00 €](https://ploi.cloud/pricing/databases) | 1 GB, 10 GB | daily, at least 7 days on most plans | no | we found no point-in-time window |
| DigitalOcean, 1 GiB, single node | **14.30 €** | [$15.15](https://www.digitalocean.com/pricing/managed-databases) | 1 GB, 10 GB | daily, kept 7 days | 7 days |  |
| Neon, Launch, 0.25 CU always on | **18.34 €** | [$19.43](https://neon.com/docs/introduction/plans)* | 1 GB, 1 GB | continuous | 7 days | costs less when it may sleep; the Free plan restores 6 hours back; history is $0.20 per GB |
| Ubicloud, hobby-1 | **18.44 €** | [$19.54](https://www.ubicloud.com/use-cases/postgresql) | 2 GB, 16 GB | daily | 7 days | Germany |
| Railway, Pro, Postgres container, 0.5 GB, metered | **18.87 €** | [$20.00](https://docs.railway.com/pricing/plans)* | 512 MB, 1 GB | daily, kept 6 days | 28 days | backups and point-in-time restore need the $20 Pro plan; the archive takes bucket storage; you run the container |
| Sliplane, PG Starter | **19.00 €** | [19.00 €](https://sliplane.io/pricing) | 1 GB, 10 GB | continuous | 7 days |  |
| Supabase, Pro, Micro | **23.59 €** | [$25.00](https://supabase.com/pricing) | 1 GB, 8 GB | daily, kept 7 days | no | with auth, storage and APIs |
| Fly.io, Managed Postgres, Basic | **36.12 €** | [$38.28](https://fly.io/pricing.md)* | 1 GB, 1 GB | continuous | 10 days | two machines |
| Heroku, Standard-0 | **47.18 €** | [$50.00](https://www.heroku.com/pricing/) | 4 GB, 64 GB | continuous | 4 days |  |
| Aiven, Startup | **70.77 €** | [$75.00](https://aiven.io/pricing/postgresql) | 4 GB, 80 GB | continuous | 2 days | the smaller Developer ($5) and Hobbyist ($12) plans keep one backup for disaster recovery only |
| Supabase, Pro, Small, with the restore add-on | **122.68 €** | [$130.00](https://supabase.com/docs/guides/platform/manage-your-usage/point-in-time-recovery)* | 2 GB, 8 GB | continuous | 7 days | with auth, storage and APIs |

## Traffic and people

| Platform | Traffic in the price | A GB above it | A second person |
|---|---|---|---|
| DigitalOcean App Platform | [50 GiB on the $5 app](https://docs.digitalocean.com/products/app-platform/details/pricing/) | $0.02 | free |
| **Figala** | [500 GB on Pro; above it we write, nothing stops, no charge](https://figala.dev/pricing.md) | nothing | free, unlimited |
| Fly.io | [none](https://fly.io/pricing.md) | $0.02 | free up to 3 people |
| Heroku | [2 TB per app, a soft limit](https://devcenter.heroku.com/articles/limits) | nothing | no price found |
| Hostim.dev | [no overage charges](https://hostim.dev/pricing) | nothing | no price found |
| Nodion | [1 TB per instance, fair use](https://www.nodion.com/en/pricing/) | nothing | no price found |
| Northflank | [none](https://northflank.com/pricing) | $0.06 | free, unlimited |
| Pethost | [slows to 100 Mbit/s above a daily average of 100 Mbit/s; no charge](https://pethost.dev/terms/) | nothing | no price found |
| Ploi Cloud | [not charged](https://ploi.cloud/pricing) | nothing | no price found |
| Railway | [none](https://railway.com/pricing) | $0.05 | free: up to 3 people in a project on Hobby |
| Render | [5 GB on Hobby, 25 GB on Pro](https://render.com/pricing) | $0.15 | the Pro workspace, $25 a month |
| Scalingo | [no egress fees](https://doc.scalingo.com/platform/networking/public/egress) | nothing | free, unlimited |
| Sliplane | [fair use; under 1 TB is always fine](https://sliplane.io/fair-use) | nothing | free, unlimited |
| Upsun | [10 GB](https://upsun.com/pricing/) | 0.03 € | 10.00 € a month |
| Zerops | [100 GB](https://docs.zerops.io/billing/pricing) | $0.02 | no price found |

"No price found" means we did not find it on the public pages; it does not mean that it costs extra.

## How we computed the metered prices

Platforms that bill by the second or the hour do not print a monthly price for every size. We count 30 days, which is 720 hours,
unless the platform names its own month.

- **Zerops, shared core, metered:** 2 × $0.75 memory + $0.60 for one shared CPU + $0.10 for 1 GB of disk
- **Fly.io, shared-cpu-1x, 512 MB:** $3.69 × 1.154 for Frankfurt
- **Railway, Hobby, metered:** 0.5 GB × $10, plus $20 per vCPU in use; up to $15 with half a vCPU busy all month
- **Northflank, nf-compute-20:** 720 hours × (0.2 × $0.01667 + 0.5 × $0.00833)
- **Clever Cloud, nano:** 720 hours × 0.00833 €
- **Scaleway Serverless Containers, 0.25 vCPU, 512 MB, minimum scale 1:** 896,000 GB-s × 0.000002 € + 448,000 vCPU-s × 0.00001 €, after the monthly free tier
- **Upsun, 0.1 CPU, 864 MB:** 732 hours × (0.1 × 0.033 € + 0.864 × 0.013 €)
- **Zerops, one container, 0.25 GB, metered:** $0.75 memory + $0.60 for one shared CPU + $0.10 for 1 GB of disk
- **Nodion, DS-G2-256MB with backups:** 1.50 € + 20% for backups
- **Railway, Pro, Postgres container, 0.5 GB, metered:** the $20 Pro plan, which includes $20 of usage; the database uses $5.15 to $15.15 of it (0.5 GB × $10 + 1 GB × $0.15, plus $20 per vCPU in use, up to half a vCPU). With the app above the usage is $10.15 to $30.15, so both cost $20.00 to $30.15
- **Render, 0.1c-256mb:** $6 + 1 GB × $0.30
- **Crunchy Bridge, Hobby-0:** $9.00 + 1 GB × $0.10
- **Scaleway, DB-DEV-S:** 720 hours × 0.0156 € + 1 GB × 0.0993 €
- **Neon, Launch, 0.25 CU always on:** 720 hours × 0.25 × $0.106 + 1 GB × $0.35
- **Fly.io, Managed Postgres, Basic:** $38 + 1 GB × $0.28
- **Supabase, Pro, Small, with the restore add-on:** $25 plan + $15 compute + $100 add-on − $10 credit

## Not in the tables

- **Postgres at Northflank and Upsun**: they offer it, and we did not find a monthly price together with how long the backups are kept.
- **Vercel and Netlify** run a web app as functions or as a server that sleeps when idle, so there is no always-on price to list. What a small SaaS costs on [Vercel](https://figala.dev/compare/vercel) and on [Netlify](https://figala.dev/compare/netlify) is on our comparison pages.
- **Coolify, Dokploy and other self-hosted panels**: you rent the server and run it yourself. [Coolify with a server](https://figala.dev/compare/coolify) has its own comparison.
- **Koyeb and UpCloud** refuse automated reading of their price pages, so we cannot check them every month.
- **AWS, Google Cloud and Azure**: one app there is a set of separately priced services, and the total depends on the choices.

## Use the data

The same rows, with the sources, are at [figala.dev/hosting-prices.csv](https://figala.dev/hosting-prices.csv) and
[figala.dev/hosting-prices.json](https://figala.dev/hosting-prices.json). The history is on GitHub:
[getfigala/hosting-prices](https://github.com/getfigala/hosting-prices). You may copy, quote and change them under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); name "Hosting prices by Figala" and link to this page.

A price is wrong, or a platform is missing? Open an issue in that repository or write to support@figala.dev with a link to the
public price page. We correct mistakes when we learn of them, also when the correction makes Figala look worse. The archived copies of the price
pages are under [Sources](sources.md#hosting-prices).
