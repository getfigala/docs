---
description: Move a site or app from Netlify to Figala: netlify.toml, Netlify Functions and Forms, environment variables, scheduled functions, the database, the domain, and what is different.
updated: 2026-12-26
nav: From Netlify
---

# Migrate from Netlify

A static site moves to Figala with two lines of configuration. An app with a server part runs as one long-running server instead of
functions. Functions, forms and scheduled functions need a small change in the code.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Netlify was read in Netlify's own documentation on 24 December 2026 ([sources](#sources)).

## 1. Check the code

Start a [compatibility report](../migrate.md#the-compatibility-report): it reads the repository and lists each of these with the files.

| On Netlify | On Figala |
|---|---|
| `[build] command` | `build`, only if the detected one is not right |
| `[build] publish` of a static site | a service with `type = "static"`; the build's output folder is recognised |
| `[build] base` | `root` |
| `netlify/functions/` | routes of the app (Next.js route handlers, Express, Hono), or a separate service |
| `schedule` of a function | a service with `type = "cron"`, `schedule` (UTC on both) and a `command`; the 30-second limit is gone |
| `netlify/edge-functions/` | middleware or routes on Node |
| `[[redirects]]`, `[[headers]]` | the framework's own |
| Netlify Forms (`data-netlify="true"`) | a route that takes the form and sends it with [app email](../email.md) |
| Netlify Blobs | [file storage](../storage.md) with any S3 client |
| `URL`, `DEPLOY_PRIME_URL` | a variable of your own |

`figala.toml` for a static site:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

For an app with a server and a scheduled job:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`. Remove the framework's Netlify adapter (`@netlify/plugin-nextjs`, `@astrojs/netlify` and the like), and use its Node
adapter; the [framework guides](../frameworks/README.md) show it.

## 2. Move the variables

```bash
netlify env:list --plain --context production > .env
```

Netlify does not give back the value of a variable marked as secret: get those from where they came from, or make new ones. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. Without `--context production` Netlify writes the values of local development. Delete the `.env` file when you are done.

## 3. Copy the Postgres database

If your data is with another provider (Neon, Supabase), you can leave it there and only move the variable. For a Netlify Database, this shows the
connection string with the password:

```bash
netlify database status --branch production --show-credentials
```

Netlify's documentation does not say whether that address answers from outside Netlify. Try it with `psql` first. If it does:

Figala copies the database for you and compares the number of rows in every table on both sides. In the panel it is the
**Migration** page; with the API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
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

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider replace the `CNAME` to `….netlify.app` with the one Figala prints; for a root domain remove the `A` record `75.2.60.5`
and follow [the apex domain](../domains.md#the-apex-domain-examplecom). If the name servers are Netlify's, move the zone to a DNS provider first: Figala
does not run DNS zones.

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **A server, not functions:** WebSockets work, memory stays between requests, and a request is not cut at a function's time limit; the
  first byte has to arrive within 125 seconds.
- **A fixed price, no credits.** Netlify counts bandwidth, compute and requests in credits. On Figala Pro is €12<!--ar--> a month per project, with
  the database, 2,500 emails and 500 GB of traffic in it, and no overage fee ([pricing](https://figala.dev/pricing.md)).
- **If you have only a static site**, Netlify's free plan may be all you need: it stops at 300 credits a month and serves from a global network.
  Figala serves static files from Nuremberg through Cloudflare's edge.
- **No split testing, no visual editor, no identity service.**

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Netlify invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Netlify to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/netlify.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [File-based configuration](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Environment variables](https://docs.netlify.com/build/environment-variables/get-started)
- [Secret values](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Scheduled functions](https://docs.netlify.com/build/functions/scheduled-functions)
- [Netlify Database CLI](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [External DNS](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Pricing updates, April 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
