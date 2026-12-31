---
description: Hosting for a small SaaS that one person builds and runs: what you need on the first day, what can wait, the monthly cost at five platforms, limits on spending, and the work each option leaves to you.
updated: 2026-12-31
nav: Hosting for solo developers
---

# Hosting for a small SaaS you run alone

**Short answer.** If you build and run a product alone, your time is the scarce part. Take a platform that runs the app, the database, the backups and the
schedule in one place, with a price you can plan. Figala costs 12 €<!--ar--> a month a project with email in it, Render about $13 with a small database, Heroku $12 with a database you
can only restore from daily backups that you schedule yourself. Railway is easy to start and bills usage, so set its hard limit. A server of your own with Coolify is often cheaper with many projects, and it is the one that wakes you at night.

This page is written by Figala. The facts about the others come from their own pages, read between 22 and 31 December 2026 and listed
under [Sources](sources.md#hosting-for-solo-developers).

## What you need on the first day

| Part | Why | Can it wait? |
|---|---|---|
| The app, awake | a customer who pays does not wait for a cold start | no |
| Postgres with restore to a point in time | a wrong `UPDATE` of your own is easy to make | no |
| Your own domain with HTTPS | sign-in emails and payment pages need trust | no |
| Email from the app | sign-in links, receipts, password resets | no |
| A schedule | trial ends, reminders, clean-up | mostly no |
| A worker | long jobs outside the request | until the first slow page |
| A second environment | testing with other people | until somebody helps you |
| Several regions, automatic scaling | many visitors on several continents | yes, for a long time |

## What it costs, a month

One app with at least 512 MB that stays awake, and the smallest Postgres of the same platform:

| Platform | App | Postgres | Restore to a point in time | Email | Spending |
|---|---|---|---|---|---|
| **Figala** Pro | 12 €<!--ar--> together, 1 GB for up to three services | included, 5 GB | any minute of 14 days | 2,500 included | fixed |
| **Render** | $7 | $6 and storage | 3 days | not included | fixed, traffic above 5 GB is extra |
| **Heroku** | $7 | $5 | none on this plan | not included | a monthly maximum for each part |
| **DigitalOcean** | $5 | $15 | 7 days | not included | fixed, traffic above 50 GiB is extra |
| **Railway** | by usage; $20 at least on Pro | by usage | about 4 weeks, on Pro, once you turn it on | not included | by usage, with a hard limit you can set |

Nodion is cheaper than all of these: 3.80 € for an app with 512 MB and a Postgres with 256 MB of memory and 7 days of restore.

A real product adds a worker, files, more traffic and a second person. [What it costs to host a small SaaS](small-saas-hosting-cost.md) adds all of that up at seven
platforms, and there the differences are larger.

## The work that stays with you

| | A platform | Your own server with Coolify |
|---|---|---|
| Security updates of the system | theirs | yours |
| Database backups | theirs; try a restore once | you set them up, and try them |
| Certificates | automatic | automatic |
| A full disk at three in the morning | a limit or an alert | yours |
| Moving away | your code and a database dump | the same |
| Price with ten small projects | grows with each project on most platforms | one server |

With several small projects a shared price is cheaper than one plan each: Figala Business is 29 €<!--ar--> for three, Sliplane and Pethost sell a machine for all of
them.

## Limits that can end a free start

- **Commercial use.** Vercel's free plan excludes it. Figala's allows it.
- **Sleep.** A payment provider calls your webhook and does not wait for a minute. Move to a paid plan before the first customer pays.
- **The end of a free database.** Render deletes it after 30 days and a grace period.
- **SMTP ports.** Many platforms close them, so sending email needs an extra service. [Hosting that sends email](app-hosting-with-email.md) has the list.

## A setup that fits in one file

A web app, a daily job and a database on Figala:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.reminders]
type = "cron"
schedule = "0 7 * * *"
start = "node jobs/reminders.js"

[services.reminders.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

It starts on the free plan. When you move the project to Pro, the address, the data and the variables stay.

## When Figala is the wrong choice

- **Most of your customers are in Asia or America.** The servers are in Nuremberg, Germany. Take a platform with a region near them.
- **You need MongoDB, a GPU or a phone number for support at night.** We have none of them.
- **You already pay for a server with free space.** Coolify on it costs nothing more.

## Questions

### Do I need a company to sell a SaaS?

That depends on your country, and hosting does not change it. Payment providers that act as the seller handle sales tax for you; compare them separately.

## Keep reading

- [What it costs to host a small SaaS](small-saas-hosting-cost.md)
- [App hosting with a fixed monthly price](fixed-price-app-hosting.md)
- [Platforms like Vercel with a built-in database](vercel-alternative-with-database.md)
