---
description: Which platforms run a full-stack app with a database for free: what sleeps, which free database expires, who asks for a card, what happens at the limit, and where commercial use is allowed.
updated: 2026-12-31
nav: Free hosting with a database
---

# Free hosting for a full-stack app with a database

**Short answer.** For a server in any language together with a Postgres, look at Figala and Railway, or at Northflank if you have a card to add.
Render is free too, but its free Postgres is deleted after 30 days and a grace period of 14. For a TypeScript app Prisma Compute
includes a Postgres. If your app can run as functions, Cloudflare Workers with D1 allows 100,000 requests a day, and Vercel goes
together with a free Neon or Supabase database. Vercel's free plan is for non-commercial projects only. Heroku, Koyeb
and DigitalOcean have no free plan for a running app today.

This page is written by Figala. The facts about the others come from their own pages, read on 31 December 2026 and listed
under [Sources](sources.md#free-hosting-with-a-database). Free plans change often: check the provider's page before you build on one.

## App and database on one free plan

| Platform | What runs | Memory of the app | Free database | Card |
|---|---|---|---|---|
| **Figala** Free | a server in any language, a Dockerfile, one cron job | 512 MB | Postgres, 500 MB of data, no end date while used | no |
| **Railway** Free | containers, up to 3 services in one project | 0.5 GB per service, paid from $5 of usage a month | Postgres, MySQL, Redis or MongoDB on a 0.5 GB volume | no |
| **Render** Free | a web service in any language | 512 MB, 0.1 CPU | Postgres, 1 GB, **expires after 30 days** | no |
| **Northflank** Developer Sandbox | 2 services and 2 jobs from code or an image | not stated; up to $20 of resources a month | 1 database, for example Postgres; size not stated | yes |
| **Fly.io** Free | containers on small machines | paid from $5 of usage a month | Postgres Developer plan, $4 of the $5 | for the monthly $5, yes |
| **Prisma** Free | TypeScript servers: Node.js, Bun, Next.js | not stated | Postgres, 2 GB, 200,000 operations a month | no |
| **Netlify** Free | functions; a Node.js server in early access | 1 GB per function | Postgres, up to 3 databases | not stated |
| **Cloudflare** Workers Free | functions in V8 isolates | 128 MB, 10 ms of processor time a request | D1, which is SQLite: 500 MB each, 10 databases | no |
| **Google Cloud** Starter Tier | containers, deployed from AI Studio or Antigravity; personal accounts that never paid for Google Cloud | not stated | Postgres, 1 GB of storage | no |

## What stops, and what costs money

This is where the plans differ most. "Not stated" means that we did not find it on the provider's pages.

| Platform | The app sleeps | The first visitor waits | At the limit | Backup of the free database |
|---|---|---|---|---|
| **Figala** | after 15 minutes without a visitor | about 5 seconds, about 11 with a sleeping database (our measurement, 28 December 2026) | 750 awake hours a month per account; what goes over is refused until the next month, no charge | daily, kept 3 days |
| **Railway** | after 5 to 10 minutes without outgoing traffic | not stated | services stop until the next month, no charge | none; backups need Pro |
| **Render** | after 15 minutes without a visitor | about a minute | 750 hours a month, then suspended; traffic above the limit is billed if a card is on file | none |
| **Northflank** | does not sleep | no wait | "no unexpected charges" | not stated |
| **Fly.io** | stops and starts by itself by default | about 2 seconds or more | **you move to the paid plan** and the month is billed | daily, kept 1 day |
| **Prisma** | scales to zero | milliseconds | no usage billing | any moment of the last 12 hours |
| **Netlify** | the server and the database after 5 minutes | not stated | all projects pause until the next month | kept 1 day |
| **Cloudflare** | no server that could sleep | no wait | requests return errors, no charge | any moment of the last 7 days |
| **Google Cloud** Starter | scales to zero | not stated | pauses until the quota resets | not stated |

## Three things that surprise people

- **A database with an end date.** Render deletes a free Postgres 30 days after you create it, plus 14 days of grace, and it has no
  backup. Supabase pauses a free project after a week with little activity, and Figala after 7 days without a visitor;
  you resume both by hand, and the data is kept.
- **Non-commercial means non-commercial.** Vercel's terms allow the Hobby plan for "personal or non-commercial use" only. A shop, a
  client's site or a paid product needs Pro. Google's Starter Tier says the opposite: only business or professional use.
  Render and Northflank ask you not to run production on the free plan.
- **Free can turn into a bill.** With a card on file, Fly.io and Render charge for what goes over. On Figala, Railway, Netlify,
  Cloudflare D1, Neon and Prisma the free plan stops at the limit.

## Two parts from two providers

If your frontend host has no database, these free databases work with any of them:

| Database | Free size | Pauses | Backup | Card |
|---|---|---|---|---|
| **Neon** (Postgres) | 1 GB a project | after 5 minutes, back in under a second | the last 6 hours | no |
| **Supabase** (Postgres with sign-in and storage) | 500 MB, two projects | after a week with little activity, by hand | none | not stated |
| **Prisma Postgres** | 2 GB, 200,000 operations a month | no pause found | the last 12 hours | no |
| **Hostim.dev** (Postgres or MySQL) | 256 MB of memory | not stated | daily, kept 7 days | no |

You then have two accounts, two sets of limits and a connection between two networks. That is fine for a prototype. For something
you want to keep, one place for both is easier to look after.

## No longer free

- **Heroku** removed its free dynos and databases in November 2022. The cheapest dyno plan is $5 a month and sleeps too.
- **Koyeb** takes new customers on paid plans only since it joined Mistral AI. Its documentation still describes a free instance.
- **DigitalOcean App Platform** is free for static sites only.
- **Zerops** and **Hostim.dev** give you credit or a 5-day trial for the app, then it costs money.

## What Figala's free plan includes

- **It does:** a web service in any language, a cron job, a Postgres, HTTPS on `<name>.figala.app`, 200 emails a month, deployments from a
  folder, from GitHub or by your AI agent. Commercial use is allowed.
- **It does not:** stay awake (it sleeps after 15 minutes), take your own domain (Render, Vercel, Netlify and Cloudflare allow one for free), or run a permanent worker. After 7 days without a visitor
  the project pauses until you resume it with one click. After 6 months in that state it is deleted, with two emails and an export
  first. An app that stays awake, a domain and a worker are in [Pro](https://figala.dev/pricing.md), 12 €<!--ar--> a month for the app and
  the database together.
- **Where it runs:** in Nuremberg, Germany. For visitors in Asia or America, a platform with a region there answers faster.

You can try it before you have an account:

```bash
npx figala@latest deploy
```

The app runs for an hour, and nobody can open it until you accept the link the command prints, which makes it yours. If you have chosen Figala, an agent does the same from this sentence:

<!-- prompt -->

> Read https://figala.dev/agents.md and deploy this app with its database to Figala.

<!-- /prompt -->

## Which one to take

- **A demo or a course project with a database:** Figala, Railway or Prisma.
- **An API that answers many small requests:** Cloudflare Workers with D1.
- **A personal Next.js site without income:** Vercel Hobby with Neon.
- **A bot, a webhook or a schedule that must never sleep:** Northflank's sandbox, or a paid plan. A sleeping app misses its schedule.
- **Something people pay for:** a small paid plan. [Hosting prices](hosting-prices.md) lists 18 of them, from 2 € a month.

## Questions

### Is there free hosting that never sleeps?

Of the platforms on this page, Northflank says so for its sandbox, and it asks for a card. Functions on Cloudflare do not sleep because there is
no server waiting. On Fly.io a small machine can stay on within the monthly $5, but not together with its $4 Postgres. Elsewhere a
free server stops when nobody visits it.

### How long does a free Postgres last?

On Figala, Railway, Neon and Prisma we found no end date for a database in use. On Render it is 30 days.

### Does the data stay when I upgrade?

On Figala, yes: the project keeps its address, its database and its variables, and only the limits change.

## Keep reading

- [Deploy an app without creating an account first](deploy-without-an-account.md)
- [Platforms like Vercel with a built-in database](vercel-alternative-with-database.md)
- [Hosting prices, read again every month](hosting-prices.md)
