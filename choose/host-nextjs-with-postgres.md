---
description: Where to host a Next.js app with PostgreSQL: functions or a server, time limits, migrations, connection pools, preview databases and the entry price at ten platforms, with a tested configuration.
updated: 2026-12-31
nav: Host Next.js with Postgres
---

# Where to host Next.js with PostgreSQL

**Short answer.** Next.js supports all its features on a Node.js server and in a Docker container, so you are free to choose. Take Vercel with Neon
if most pages are static or cached and your visitors are all over the world. Take a platform that runs `next start` as a server, such as Railway, Render or
Figala, if the app has background jobs or open connections, or if the bill should not depend on traffic. Keep the app and the database in the same region: a page that asks the
database five times pays the distance five times.

This page is written by Figala. The facts come from the Next.js documentation and the providers' own pages, read on 31 December 2026 and listed
under [Sources](sources.md#host-nextjs-with-postgres). The current version of Next.js that day was 16.5.3.

## Functions or a server

Vercel, Netlify and Cloudflare run Next.js as functions. Figala, Railway, Render, Fly.io, Heroku and DigitalOcean run it as a server.

| | Functions | A server |
|---|---|---|
| **Next.js features** | through the platform's own runtime or an adapter; Cloudflare recommends vinext, which is in beta | all of them, says the Next.js documentation |
| **Long requests** | end at the limit: 60 seconds at Netlify, 300 to 800 at Vercel; no fixed limit at Cloudflare | end at the proxy's limit: 30 seconds to the first byte at Heroku, 125 at Figala |
| **Database connections** | many short ones: use a pooler | one pool that stays open |
| **Background work** | queues, background functions, cron calls | a worker next to the app |
| **No visitors** | nothing runs | the server runs, or sleeps on a free plan |

## The platforms

| Platform | Next.js runs as | Postgres | Migrations before the release | App and Postgres start at |
|---|---|---|---|---|
| **Figala** Pro | `next start` | included | `predeploy`; a failure keeps the old version | 12 €<!--ar--> together |
| **Vercel** Pro | functions | a partner's, for example Neon | in the build command | $20 a developer, the database extra |
| **Netlify** | functions, OpenNext adapter | its own | built in; a failure stops the release | $9 or $20, with credits |
| **Railway** | `next start` or standalone | its own | pre-deploy command | usage, from $5 (Hobby) or $20 (Pro) |
| **Render** | a Node.js web service | its own | pre-deploy command, on paid services | $7 and $6, plus storage |
| **Fly.io** | a container from a generated Dockerfile | its own | `release_command` | about $2.50 for 256 MB and $4 |
| **DigitalOcean** | a container | its own | a pre-deploy job | $5 and $15 |
| **Heroku** | a dyno | its own | release phase | $7 and $5 |
| **Prisma Compute** | `next start`, stops when idle | its own | with a database declared in code | $0, then $10 |
| **Cloudflare** Workers | functions, vinext or OpenNext | a partner's, PlanetScale | not found | $5 and $5 |

The prices are the smallest paid sizes in the provider's own list, a month and net, and they do not buy the same thing. [Hosting prices](hosting-prices.md) puts
memory, disk and backups next to each of them.

## Five things that break

1. **The build reads the database once and never again.** Next.js 16 renders pages at build time by default. A page with fresh data has to say so, for example
   with `await connection()` before the query.
2. **Too many connections.** On functions every parallel request can open its own. Use the pooled address of the database, or a server with one pool.
3. **A migration that runs while the old version serves.** Put it in the step before the release, and write it so that the old code still works.
4. **Two instances, two caches.** The default cache lives in one process. With more instances Next.js needs a cache handler with shared storage,
   and all instances need the same Server Functions key.
5. **A preview that writes into production.** Check what database a pull request gets. The table in
   [Platforms like Vercel with a built-in database](vercel-alternative-with-database.md#previews-and-restore) lists it.

## On Figala

This is the configuration of our template with Drizzle, checked with Next.js 16.4 on 19 November 2026:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

With Prisma, `predeploy` is `npx prisma migrate deploy`. No `output: "standalone"` is needed. Figala sets the Server Functions key once for the project, so forms
that were open during a release keep working.

```bash
npx figala@latest deploy     # from the project folder, also before you have an account
```

The free plan runs the app with its own Postgres; it sleeps after 15 minutes without a visitor. Pro keeps it awake, adds your domain and restores the
database to any minute of the last 14 days. A build has 2 GB of memory, and a very large project can run out of it. Everything else is in
[Deploy Next.js on Figala](../frameworks/nextjs.md).

## When another platform fits better

- **Visitors on several continents:** Vercel or Cloudflare. Figala runs in one place, Nuremberg.
- **Previews with a copy of the real data:** Vercel with Neon, or Netlify.
- **You already use Supabase** for sign-in and storage: keep it, and host only the app. A database in another region makes every query slower.

## Questions

### Do I need Vercel for Next.js?

No. The Next.js documentation lists the Node.js server and Docker as ways to deploy with all features supported.

### Which database region should I choose?

The one of the app. If most visitors are in Europe, put both in Frankfurt, Amsterdam or Nuremberg.

## Keep reading

- [Deploy Next.js on Figala](../frameworks/nextjs.md)
- [Free hosting for a full-stack app with a database](free-full-stack-hosting.md)
- [Migrate from Vercel](../migrate/vercel.md)
