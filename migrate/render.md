---
description: Move a Render app to Figala: render.yaml as figala.toml, environment variables, Render Postgres with a row-count check, cron jobs, disks, the domain, and what is different.
updated: 2026-12-26
nav: From Render
---

# Migrate from Render

Render and Figala describe an app the same way: web services, workers, cron jobs and a Postgres database, with a build command, a
start command and a pre-deploy command. Most of `render.yaml` moves line by line.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Render was read in Render's own documentation on 24 December 2026 ([sources](#sources)).

## 1. Turn render.yaml into figala.toml

| In `render.yaml` | In `figala.toml` |
|---|---|
| `type: web` | a service with `primary = true` |
| `type: worker` | `type = "worker"` (Pro plan and up) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) and `command` |
| `type: pserv` (private service) | `type = "worker"` with a `port`: other services reach it, the internet does not |
| static site | `type = "static"` |
| `buildCommand` | `build`, only if the detected one is not right |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` with `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` with `engine = "postgres"` |
| `fromDatabase` | the reference `${{db.DATABASE_URL}}` |
| `envVars` with `sync: false` | `figala env set KEY=value` |
| `autoscaling` | not available: `replicas` is a fixed number, 0 to 10 |

A complete example:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`. Render expects port 10000 unless you say otherwise; Figala sets `PORT`, so read that instead of a fixed
number, and bind to `0.0.0.0`.

## 2. Move the variables

Render's documentation describes importing a `.env` file, and no export: copy the values from the service's **Environment** page into a
`.env` file. Leave out the database's address: on Figala it comes from the project's own database. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. Code that reads `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` or `RENDER_GIT_COMMIT` needs a value of your own. Delete the `.env` file when you are done.

## 3. Copy the Postgres database

The **external URL** is on the database's Info page. Render accepts outside connections by default and refuses them without SSL, so keep
`sslmode=require` at the end; if you restricted the addresses, allow the copy for its duration.

Figala copies the database for you and compares the number of rows in every table on both sides. In the panel it is the
**Migration** page; with the API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` is the compatibility report's ([how to start one](../migrate.md#the-compatibility-report)). The connection string is
stored encrypted and deleted when the copy ends.

By hand:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` runs the `psql` of your computer against the Figala database through a tunnel; nothing has to be opened to the
internet.

The copy is a snapshot: rows written to the old database after it do not come over. Put the old app in read-only or maintenance mode
for the final copy, or copy once to test and again right before the switch, into a fresh database. If the old database uses extensions
(`pgvector`, `postgis`), list them in `figala.toml` first ([Databases](../databases.md#postgres-only)).

A free Render Postgres database expires 30 days after it was created: copy it before that. Figala's free database has no such
date.

## 4. Check, then switch the domain

The app runs at `<project>.figala.app` first. When everything works there:

```bash
figala domains add www.example.com --migration
```

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider replace the `CNAME` to `….onrender.com` with the one Figala prints. For a root domain remove the `A` record
`216.24.57.1`, and follow [the apex domain](../domains.md#the-apex-domain-examplecom).

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **The price is per project, not per service.** Pro is €12<!--ar--> a month for up to 3 services in 1 GB of memory, with
  the database in it. On Render the instances, the database and the traffic above the plan's allowance are separate items.
  [Figala vs Render](https://figala.dev/compare/render) counts three workloads line by line, also where Render is cheaper.
- **Traffic is not billed.** Render's Hobby workspace includes 5 GB, and more costs $0.15 a GB.
- **The free plan** runs one web service, one cron job and a Postgres database without a card; the app sleeps after 15 minutes
  without requests, like a free Render web service.
- **No autoscaling**, and **one region**: Nuremberg in Germany. Render has regions in the US and in Asia too.
- **Email** is part of the platform: [app email](../email.md) over SMTP, on ports that are open.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Render invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Render to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/render.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [Blueprint specification](https://render.com/docs/blueprint-spec)
- [Environment variables](https://render.com/docs/configure-environment-variables)
- [Connecting to Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Render Postgres backups](https://render.com/docs/postgresql-backups)
- [Web services: the port](https://render.com/docs/web-services)
- [Free instances](https://render.com/docs/free)
- [Custom domains](https://render.com/docs/custom-domains)
- [New workspace plans](https://render.com/blog/better-pricing-for-fast-growing-teams)
