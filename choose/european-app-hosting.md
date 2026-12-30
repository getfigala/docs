---
description: Thirteen app hosting platforms that run in Europe, compared by the company behind them, the owner of the servers, Postgres backups, background jobs and the entry price with a database.
updated: 2026-12-30
nav: European app hosting
---

# European app hosting platforms, compared

**Short answer.** For an app with a database that has to stay in the EU, look at Scalingo and Clever Cloud (France), Sliplane
and Nodion (Germany), Upsun and Scaleway (France), Zerops (Czech Republic) and Figala (a British company with servers in
Germany). If the servers must not belong to an American company, check Scalingo, Clever Cloud in Paris, Sliplane and
Hostim.dev first, and ask them for the full list of subprocessors. Northflank's shared platform runs on Google Cloud and
Azure, and Figala uses Cloudflare, an American company, at the network edge.

This page is written by Figala. The facts about the others come from their own pages, read on 23 December 2026 and listed
under [Sources](sources.md#european-app-hosting). "Not documented" means that we found no statement, it does not mean "no".

## Who runs it, and on whose servers

| Platform | Company | Where your app and database run | Whose servers | Data processing agreement |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, United Kingdom | Nuremberg, Germany | netcup (Germany); Cloudflare (US) at the network edge and for storing files and backups in its EU jurisdiction | [public](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, France | France | 3DS Outscale (France) | public |
| **Clever Cloud** | Clever Cloud SAS, France | Paris and other regions, also outside Europe | its own in Paris; elsewhere OVHcloud, Scaleway, Ionos and others | public |
| **Sliplane** | Sliplane GmbH, Germany | Germany, Finland, also the US and Singapore | Hetzner in Europe | public |
| **Nodion** | Nodion GmbH, Germany | Frankfurt, also the US and Singapore | Leaseweb | in the dashboard |
| **Hostim.dev** | HOSTIM.DEV UG, Germany | Falkenstein, Germany | Hetzner | public |
| **Pethost** | a sole proprietor registered in Poland | in the EU, the place is not named | named on request | not documented |
| **Scaleway** (Serverless Containers) | Scaleway SAS, France | Paris, Amsterdam, Warsaw, Milan | its own | public |
| **Upsun** | Platform.sh SAS, France | chosen per project | AWS, Google Cloud, Azure, IBM Cloud or OVHcloud | public |
| **Northflank** | Northflank Ltd, United Kingdom | several European regions | Google Cloud; Azure for the free plan; your own cloud account is possible | not documented |
| **Zerops** | Zerops s.r.o., Czech Republic | Prague, also the US | vshosting in Prague | public |
| **Ploi Cloud** | Ploi Cloud B.V., Netherlands | Amsterdam, Frankfurt, London, also the US | UpCloud (Finland) | not checked |
| **Deploio** | Nine Internet Solutions AG, Switzerland | Switzerland | its own | not checked |

## Database, jobs, email and price

The price is one app that never sleeps with 512 MB to 1 GB of memory and the smallest managed Postgres that is not a free
test database, a month, net. Except for Figala, Pethost and the one-price rows it is our own sum of the listed prices.<!--de:  Figala's price includes {afa}, with the net amount beside it.-->

| Platform | Postgres backups | Worker and cron | Email from the app | App and Postgres |
|---|---|---|---|---|
| **Figala** Pro | to any second of the last 14 days, included | yes, both | 2,500 a month included | 12 €<!--ar-->, with a custom domain |
| **Scalingo** | daily, and to a point in time (7 days on Starter), included | yes; the scheduler's containers are billed | not included | 21.60 € |
| **Clever Cloud** | daily, kept 7 days; point in time through support | yes; no workers in Docker apps | paid add-on (MailPace) | about 10.90 € |
| **Sliplane** | to a point in time, 7 days, included | workers as services; cron not documented | not documented | 28 € |
| **Nodion** | opt-in, 20% of the database price for 7 days | yes, both | its own relay, 0.00025 € a message | 5 €, usage-based; 5.60 € with 7-day backups |
| **Hostim.dev** | daily, kept 7 days; no point-in-time restore | yes | not included | 3.50 € |
| **Pethost** | nightly, kept 14 days | anything in Docker; platform cron not documented | not included | 9.99 € for a machine that apps and databases share |
| **Scaleway** | daily, kept 7 days | cron triggers | separate product, 300 a month free | about 26.60 € plus storage |
| **Upsun** | daily, kept 2 days by default | yes, both | included, through SendGrid | from 9 € a project plus the resources |
| **Northflank** | hourly, daily or weekly schedules | yes, both | not documented | about $25 |
| **Zerops** | daily, weekly and monthly | cron included | port 587 only | usage-based; $3.60 for 1 GB of memory and a shared CPU |
| **Ploi Cloud** | automated, retention not documented | a worker is a separate paid app | not checked | 30.66 € |
| **Deploio** | daily | yes, both | not checked | 23 CHF |

The entry prices hide differences. Sliplane also lets you run your own Postgres container on the server you pay for, at no
extra cost and without managed backups. Hostim.dev and Nodion are the cheapest for one small app; Pethost for many small ones.
[Hosting prices](hosting-prices.md) has the app, the database, the traffic and the seats one by one, and is read again every month.

## What "in the EU" can mean

There are three separate questions, and a platform can answer them differently:

1. **Where is the data stored?** The region of the app, of the database and of the backups. All platforms above have a place in
   Europe; with some you have to choose it when you create the project.
2. **Which company processes it?** A company outside the EU needs a legal basis for the transfer. The EU has adequacy
   decisions for the United Kingdom and Switzerland.
3. **Who owns the infrastructure under it?** An American owner can receive an order from an American authority even if the
   server is in Frankfurt. Whether that matters is your decision, or your customer's.

For your GDPR records you need the data processing agreement and the list of subprocessors. Figala's are public:
[agreement](https://figala.dev/legal/dpa), [subprocessors](https://figala.dev/legal/subprocessors).

## When to choose which

- **No American company in the path of your data:** ask Scalingo, or Clever Cloud for its Paris region. Figala does not fit:
  Cloudflare stands in front of the apps and stores the backups.
- **A certified French public-sector environment:** Scalingo has a SecNumCloud region on request.
- **The lowest price for one small app:** Hostim.dev or Nodion.
- **Many small projects for one price:** Pethost, a Sliplane server, or Figala Business (29 €<!--ar--> for three projects).
- **A fixed price with database, restore, email and domain in it, operated by your AI agent:** Figala.
- **Several regions, or a region outside Europe:** Clever Cloud, Northflank or Upsun.

## Questions

### Is Figala an EU company?

No. Figala Tech Ltd is registered in the United Kingdom. The apps, databases and builds run in Nuremberg, Germany, and the
backups are stored in the EU.

### Which one has a free plan?

Figala has one without a time limit and without a card; the app sleeps when nobody visits it. Northflank has a free sandbox
that asks for a card. Scalingo has a 30-day trial, Upsun 15 days, Hostim.dev and Ploi Cloud 5 days.

### How do I move from Heroku, Render, Railway or Vercel?

[Migrate from another platform](../migrate.md) has the steps, and the [Docker Compose converter](../docker-compose.md)
writes the configuration from your file.
