---
description: Platforms like Vercel that have their own Postgres, compared by how the app gets the database address, what a pull request preview gets, restore, price, spending limits and regions.
updated: 2026-12-31
nav: Like Vercel, with a database
---

# Platforms like Vercel with a built-in database

**Short answer.** Vercel no longer has a Postgres of its own; it connects one from a partner such as Neon or Supabase and puts it on your
Vercel bill. If you want the app and the database from one provider, look at Netlify, Railway, Render, Prisma Compute or Figala. Netlify is the
closest to Vercel, with functions and a copy of the database for every preview. Railway and Render run your app as a server, with workers
beside it. Figala does that too, at a fixed price for the app and the database together, in one region in the EU.

This page is written by Figala. The facts about the others come from their own pages, read on 31 December 2026 and listed
under [Sources](sources.md#like-vercel-with-a-database). "Not found" means that we found no statement, it does not mean "no".

## The app and its database

| Platform | Postgres | The app gets the address | Runs your code as |
|---|---|---|---|
| **Figala** | its own, created from one line in `figala.toml` | by itself, from a reference | a server |
| **Netlify** | its own, Netlify Database | by itself | functions, up to 60 seconds; background functions up to 15 minutes; a Node.js server in early access |
| **Railway** | a Postgres service in your project | you add a reference variable | a server |
| **Render** | its own | by itself with a Blueprint file, otherwise by hand | a server |
| **Prisma Compute** | its own, Prisma Postgres | by itself if you declare it in code | a TypeScript server that stops when idle |
| **Fly.io** | its own, Managed Postgres | with an attach step | a small virtual machine |
| **DigitalOcean** App Platform | its own | by itself for the development database | a container |
| **Heroku** | its own | by itself | a server (dyno) |
| **Northflank** | its own | by hand or through a secret group | a container |
| **Sevalla** | its own | after you add an internal connection | a container |
| **Vercel** | from a partner: Neon, Supabase, Prisma, AWS Aurora | by itself, through the integration | functions, up to 300 seconds, 800 on Pro |
| **Cloudflare** Workers | from a partner: PlanetScale; D1 is its own SQLite | through a Hyperdrive binding | functions with 128 MB of memory |

## Previews and restore

A preview without its own database either shares the production data or shows an empty page. A restore window tells you how much time you have
to notice a mistake.

| Platform | Database of a preview | Restore to a point in time |
|---|---|---|
| **Figala** Pro | its own, empty; your `predeploy` command fills it; one preview awake at a time | any minute of the last 14 days, into a new database |
| **Netlify** | its own, with a copy of the production data | not found; daily backups, kept 14 days on Pro |
| **Railway** | a temporary environment for each pull request; empty or copied: not found | about 4 weeks, on Pro, after you turn it on |
| **Render** | its own, empty; needs the Pro workspace | 3 days, 7 days on Pro |
| **Prisma Compute** | its own, new, for databases declared in code | 12 hours on Free, 24 hours on Starter, 7 days on Pro |
| **Fly.io** | you add it to the GitHub workflow | yes, from the $38 plan; backups kept 10 days |
| **DigitalOcean** | not found | 7 days on managed databases, none on the development database |
| **Heroku** | its own, new; a script fills it | none on Essential, 4 days on Standard, 7 on Premium |
| **Northflank** | shared, or a fork from a backup | not found; backups by the hour, day or week |
| **Sevalla** | not found | not found; daily dumps, kept 7 days by default |
| **Vercel** with Neon | a branch with the data of the main database, if you turn it on | 6 hours on Neon's free plan, 7 days on Launch, 30 on Scale |

## Price and the limit on spending

| Platform | A commercial project starts at | Can the bill grow by itself? | Regions in the EU and in Asia |
|---|---|---|---|
| **Figala** Pro | 12 €<!--ar--> for the app and the database | no, the price is fixed | Nuremberg |
| **Netlify** | $9 Personal, $20 Pro, credits for usage | no, projects pause; recharging is off until you turn it on | Frankfurt, Ireland; Singapore, Tokyo |
| **Railway** | $5 Hobby ("personal projects"), $20 Pro, both count toward usage | yes; a hard limit you set takes the apps offline | Amsterdam; Singapore |
| **Render** | $7 for the app, $6 for Postgres and its storage; the Pro workspace is $25 | only for traffic and build minutes | Frankfurt; Singapore |
| **Prisma Compute** | $0, Starter $10 | paid plans can set a limit | Paris, Frankfurt; Tokyo, Singapore |
| **Fly.io** | about $2.50 for 256 MB in Frankfurt, $4 or $38 for Postgres | yes; alerts only warn | Frankfurt; Singapore, Tokyo |
| **DigitalOcean** | $5 for the app, $15 for managed Postgres | only for traffic | Amsterdam, Frankfurt; Singapore, Bangalore |
| **Heroku** | $7 for the app, $5 for Postgres | no, each part has a monthly maximum | Europe; Asia only in Private Spaces |
| **Sevalla** | $10 for the app with 1 GB, $5 for the smallest database | yes; alerts only warn | Frankfurt, Amsterdam, Madrid, Stockholm; Singapore, Tokyo, Seoul and more |
| **Vercel** Pro | $20 a developer with $20 of usage, the database extra | yes, unless you turn on pausing | Frankfurt, Dublin, Paris, Stockholm; Singapore, Tokyo, Seoul and more |

Vercel's Hobby plan is free and allows personal, non-commercial projects only.

## When Vercel is the better choice

- **Visitors all over the world, mostly reading.** Vercel serves static and cached pages from its own network; code runs in the region you
  choose, Washington by default. Figala runs the app in one place.
- **The newest Next.js feature on the first day.** Vercel makes Next.js.
- **Every preview needs real data.** Neon's branches on Vercel and Netlify's copies do that; Figala's preview databases start empty.
- **Traffic that is zero most of the month.** Functions cost nothing while nobody calls them.

## When a platform with a server fits better

- **A worker, a queue or a WebSocket** that stays open for hours. A function ends at its time limit;
  Vercel Daemons (beta) and Netlify Server (early access) are new answers to this.
- **Many database connections.** A server opens one pool and keeps it. Functions open connections in parallel and need a pooler.
- **A bill you know in advance.** Look at Figala, Render or Heroku, or set the hard limit at Railway.

## The same project on Figala

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Every push to the branch deploys, the migration runs before the new version gets visitors, and if it fails the old version keeps running. Coming from
Vercel, [Migrate from Vercel](../migrate/vercel.md) has the order of the steps.

## Questions

### Does Vercel have a database?

Not its own Postgres any more. In the dashboard you add one from the Marketplace, for example Neon, Prisma Postgres or Supabase, and
it is billed through your Vercel account.

### Is there a free platform like Vercel with a database?

Yes, several, each with a different catch: [Free hosting for a full-stack app with a database](free-full-stack-hosting.md) compares what
sleeps, what expires and who asks for a card.

## Keep reading

- [Where to host Next.js with PostgreSQL](host-nextjs-with-postgres.md)
- [Figala and Vercel, item by item](https://figala.dev/compare/vercel)
- [App hosting with a fixed monthly price](fixed-price-app-hosting.md)
