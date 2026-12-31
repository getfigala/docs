---
description: Move a Next.js or other app from Vercel to Figala: what changes in the code, environment variables, the Postgres database, crons, the domain, and what is different on a long-running server.
updated: 2026-12-26
nav: From Vercel
---

# Migrate from Vercel

On Vercel your routes run as functions; on Figala the app is one long-running Node server. Most Next.js apps move without a code change. What
needs work is what was built on Vercel's own services.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Vercel was read in Vercel's own documentation on 24 December 2026 ([sources](#sources)).

## 1. Check the code

Start a [compatibility report](../migrate.md#the-compatibility-report): it reads the repository and lists each of these with the files.

| On Vercel | On Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | the framework's own server; see the [framework guides](../frameworks/README.md) |
| `export const runtime = "edge"` | delete the line: the route runs on Node |
| `api/` functions without a framework | routes of a small server (Express, Hono) |
| `crons` in `vercel.json` | a service with `type = "cron"`, `schedule` (UTC on both) and a `command`; Vercel calls a path, Figala runs a command |
| `redirects`, `rewrites`, `headers` in `vercel.json` | the framework's own (`next.config`) |
| `maxDuration` | not needed: the first byte has to arrive within 125 seconds, a job can run for an hour |
| `@vercel/postgres` | the `pg` package with `DATABASE_URL` |
| `@vercel/kv` | Valkey with `REDIS_URL` |
| `@vercel/blob` | [file storage](../storage.md) with any S3 client |
| `@vercel/analytics`, `@vercel/speed-insights` | remove them, or deploy the Umami template |
| `VERCEL_URL`, `VERCEL_ENV` | a variable of your own |
| preview deployments | [previews](../previews.md) per pull request, from the Pro plan |

`figala.toml` for a Next.js app with a daily job:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`. The [Next.js guide](../frameworks/nextjs.md) has the details: images, caching, standalone output.

## 2. Move the variables

```bash
vercel env pull .env --environment=production
```

Vercel does not give back the value of a **Secret**: the file has a placeholder there. Get those from where they came from (Stripe, your
email provider), or make new ones, which is a good moment to rotate them. Remove `DATABASE_URL` or `POSTGRES_URL` too if the database moves. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. `NEXT_PUBLIC_*` values are built into the browser code: they need a build, and `figala deploy` makes one. Delete the `.env` file when you are done.

## 3. Copy the Postgres database

Vercel has no Postgres of its own since December 2024: your database is at Neon, Supabase or another provider of the Marketplace. You can leave it
there and only move the variable. If you want it next to the app, use the provider's **direct** address, not the pooled one:

Figala copies the database for you and compares the number of rows in every table on both sides. In the panel it is the
**Migration** page; with the API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` is the compatibility report's ([how to start one](../migrate.md#the-compatibility-report)). The connection string is
stored encrypted and deleted when the copy ends.

The copy is a snapshot: rows written to the old database after it do not come over. Put the old app in read-only or maintenance mode
for the final copy, or copy once to test and again right before the switch, into a fresh database. If the old database uses extensions
(`pgvector`, `postgis`), list them in `figala.toml` first ([Databases](../databases.md#postgres-only)).

## 4. Check, then switch the domain

The app runs at `<project>.figala.app` first. When everything works there:

```bash
figala domains add www.example.com --migration
```

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider replace Vercel's `CNAME`, or its `A` record for a root domain, with what Figala prints. If the domain's name servers are
Vercel's, move the zone to a DNS provider first: Figala does not run DNS zones.

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **A server, not functions.** Memory stays between requests, WebSockets work, and there is no cold start on a paid plan. A process that
  leaks memory shows, too: at the limit it restarts.
- **No edge network for your code.** Requests arrive through Cloudflare's edge; the code runs in one place, Nuremberg in Germany.
- **A fixed price per project, not per seat.** Pro is €12<!--ar--> a month, with the database in it.
  [Figala vs Vercel](https://figala.dev/compare/vercel) counts three workloads line by line, also where Vercel is cheaper.
- **The free plan allows commercial use.** Vercel's Hobby plan is for personal, non-commercial use.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Vercel invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Vercel to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/vercel.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Sensitive environment variables](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres on Vercel](https://vercel.com/docs/postgres)
- [Cron jobs](https://vercel.com/docs/cron-jobs)
- [Function duration](https://vercel.com/docs/functions/configuring-functions/duration)
- [System environment variables](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Adding a domain](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Terms of Service: the Hobby plan](https://vercel.com/legal/terms)
