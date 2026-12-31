---
description: Move a Railway project to Figala: railway.json or railway.toml as figala.toml, variables, Railway Postgres with a row-count check, volumes, cron, the domain, and what is different.
updated: 2026-12-26
nav: From Railway
---

# Migrate from Railway

A Railway project moves to Figala service by service: the same start command, the same build tool (both use Railpack), one Postgres
database and its variables.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Railway was read in Railway's own documentation on 24 December 2026 ([sources](#sources)).

## 1. Write figala.toml

Railway reads `railway.json` and `railway.toml` until 1 January 2027; after that only its newer `.railway/railway.ts` counts. If you have
to rewrite the file anyway, this is what each key becomes on Figala:

| On Railway | In `figala.toml` |
|---|---|
| a service of the project | `[services.<name>]`; the public one gets `primary = true` |
| `build.buildCommand` | `build`, only if the detected one is not right |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | a service with `type = "cron"`, `schedule` (UTC) and `command` |
| `deploy.numReplicas` | `replicas` |
| a volume | `volume = { path = "/data", size = "1gb" }` |
| the Postgres service | `[databases.db]` with `engine = "postgres"` |
| the Redis service | `engine = "valkey"` if it is the only database, or a Valkey container next to Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: the same syntax, with the name you gave the database |
| private networking (`<service>.railway.internal`) | `<service>` as the host name, inside the project |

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

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`. As on Railway, the app listens on `PORT`. A worker needs the Pro plan; the free plan runs one web
service and one cron job.

## 2. Move the variables

```bash
railway variable list --kv -s <service> > .env
```

Remove `DATABASE_URL` and the other addresses of Railway's own services from the file: on Figala they come from the project's
own resources. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. Code that reads `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` or `RAILWAY_GIT_COMMIT_SHA` needs a value of your own. Delete the `.env` file when you are done.

## 3. Copy the Postgres database

Railway's databases are private by default. For the copy, add **Public Access** in the Postgres service's Settings, under Networking; the
address is then in the variable `DATABASE_PUBLIC_URL`. Railway bills the traffic that leaves it. Turn the access off again after the
switch.

Figala copies the database for you and compares the number of rows in every table on both sides. In the panel it is the
**Migration** page; with the API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` is the compatibility report's ([how to start one](../migrate.md#the-compatibility-report)). The connection string is
stored encrypted and deleted when the copy ends.

By hand:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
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

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider replace the `CNAME` to Railway with the one Figala prints, and delete Railway's own verification `TXT` record
after the switch.

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **A fixed price instead of usage.** Railway bills memory, processor, volume and traffic by use. On Figala Pro is €12<!--ar--> a month
  per project, with the database, and it does not grow: at the limit the app slows down or restarts, and you get a notice at 80%.
  [Figala vs Railway](https://figala.dev/compare/railway) counts three workloads line by line, also where Railway is cheaper.
- **Memory has a ceiling.** Railway lets a service grow with the load. On Figala the services of a project share the plan's memory: 1 GB on Pro,
  4.5 GB for the whole organization on Business. An app with short, high peaks may be better off with usage-based billing.
- **One region**, Nuremberg in Germany.
- **Email** is part of the platform: [app email](../email.md) over SMTP.
- **Agents:** Figala has a [hosted MCP server](../mcp.md) and a CLI with JSON output; an agent can deploy before anybody signed in, and you
  [claim the app](../claim.md) with a link.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Railway invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Railway to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/railway.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [Infrastructure as Code, with the end of railway.json and railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Config as Code reference](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL on Railway](https://docs.railway.com/databases/postgresql)
- [Health checks and the PORT variable](https://docs.railway.com/deployments/healthchecks)
- [Working with domains](https://docs.railway.com/networking/domains/working-with-domains)
- [Variables reference](https://docs.railway.com/variables/reference)
