---
description: Move an app from Koyeb to Figala: services and ports as figala.toml, environment variables, the Postgres database, the domain, and what changed at Koyeb in 2026.
updated: 2026-12-26
nav: From Koyeb
---

# Migrate from Koyeb

Koyeb joined Mistral AI in February 2026 and announced that its Starter plan goes away for new users, while existing organizations keep
what they have. If you want to move a web app and its Postgres database, this is the way to Figala.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Koyeb was read in Koyeb's own documentation on 24 December 2026 ([sources](#sources)).

## 1. Write figala.toml

Koyeb keeps the settings of a service in its dashboard, not in a file, so write them down once:

| On Koyeb | In `figala.toml` |
|---|---|
| a Web Service | a service with `primary = true` |
| a Worker | `type = "worker"` (Pro plan and up) |
| Build command, Run command | `build`, `start`; leave them out where the detected one is right |
| `web:` in a `Procfile` | `start` |
| the exposed port | `port`, or listen on `PORT` |
| HTTP health check | `health` |
| a Volume | `volume = { path = "/data", size = "1gb" }` |
| a Database Service | `[databases.db]` with `engine = "postgres"` |
| a Secret | `figala env set KEY=value` |
| Autoscaling, more regions | not available: `replicas` is a fixed number, in one region |
| GPU instances | not available |

A complete example:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`. Koyeb's documentation describes no pre-deploy command and no cron; on Figala they are `predeploy`, and a service with
`type = "cron"`.

## 2. Move the variables

In the service's Settings, under **Environment variables and files**, open **Bulk Edit**: it shows the variables as `NAME=VALUE` lines. Copy
them into a `.env` file. For a value that comes from a Koyeb secret, `koyeb secrets reveal <name>` shows it. Leave out the database's
address, which comes from the project's own database on Figala. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. Code that reads `KOYEB_PUBLIC_DOMAIN` or `KOYEB_APP_NAME` needs a value of your own. Delete the `.env` file when you are done.

## 3. Copy the Postgres database

The connection string is on the Database Service's **Connection Details** tab; the eye icon shows the password. Keep `sslmode=require` at the end.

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
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` runs the `psql` of your computer against the Figala database through a tunnel; nothing has to be opened to the
internet.

The copy is a snapshot: rows written to the old database after it do not come over. Put the old app in read-only or maintenance mode
for the final copy, or copy once to test and again right before the switch, into a fresh database. If the old database uses extensions
(`pgvector`, `postgis`), list them in `figala.toml` first ([Databases](../databases.md#postgres-only)).

## 4. Check, then switch the domain

The app runs at `<project>.figala.app` first. When everything works there:

```bash
figala domains add www.example.com --migration
```

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider replace the `CNAME` to `….cname.koyeb.app` with the one Figala prints.

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **A fixed price per project.** Pro is €12<!--ar--> a month for up to 3 services in 1 GB of memory, with the database in it
  ([pricing](https://figala.dev/pricing.md)).
- **The free plan** runs one web service, one cron job and a Postgres database without a card, also commercially; the app sleeps after 15
  minutes without requests.
- **One region**, Nuremberg in Germany, and no GPUs. For AI model serving Koyeb remains the closer fit.
- **Email** is part of the platform: [app email](../email.md) over SMTP.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Koyeb invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Koyeb to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/koyeb.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [Koyeb is joining Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Environment variables](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build from Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Databases](https://www.koyeb.com/docs/databases)
- [Koyeb CLI reference](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domains](https://www.koyeb.com/docs/run-and-scale/domains)
