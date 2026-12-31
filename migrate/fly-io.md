---
description: Move a Fly.io app to Figala: fly.toml as figala.toml, secrets, Managed Postgres through fly mpg proxy, volumes, scheduled jobs, the domain, and what is different.
updated: 2026-12-26
nav: From Fly.io
---

# Migrate from Fly.io

A Fly.io app is usually a Dockerfile and a `fly.toml`. Figala builds the same Dockerfile; `fly.toml` becomes `figala.toml`, and the
database moves through Fly's own proxy.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Fly.io was read in Fly.io's own documentation on 24 December 2026 ([sources](#sources)).

## 1. Turn fly.toml into figala.toml

If the file is not in the repository, `fly config save -a <app>` writes it.

| In `fly.toml` | In `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; a file named `Dockerfile` in the root is found without it |
| `[http_service] internal_port` | `port`, or leave it out and listen on `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | one service each: the web process with `primary = true`, the others with `type = "worker"` (Pro plan and up) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, scheduled Machines | a service with `type = "cron"`, `schedule` (UTC) and `command` |
| Managed Postgres | `[databases.db]` with `engine = "postgres"` |
| `<app>.internal` | the service's name as the host name, inside the project |
| `primary_region`, `fly scale count` in more regions | not available: one region, `replicas` for more instances |

A complete example:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`.

## 2. Move the variables

Fly shows a secret's name, never its value. Your running app has them in its environment:

```bash
fly ssh console -a <app> -C printenv > .env
```

Keep only your own variables in the file: delete `FLY_*`, `PATH`, `HOME` and the like, and `DATABASE_URL`, which comes from the project's
own database on Figala. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. Code that reads `FLY_REGION`, `FLY_APP_NAME` or `PRIMARY_REGION` needs a value of your own, or the line can go. Delete the `.env` file when you are done.

**Phoenix:** `fly launch` writes the node name, the cluster and an IPv6 setting of Fly.io into `rel/env.sh.eex`. Figala leaves those lines out of
the build, and the build log names the file; your repository stays as it is. If `ECTO_IPV6` is among your variables, leave it behind: a
database on Figala has an IPv4 address.

## 3. Copy the Postgres database

Fly's Managed Postgres cannot be reached from the internet, so copy it from your own computer. In one terminal:

```bash
fly mpg proxy <cluster id>
```

It listens on `localhost:16380`. In another, with the user, the password and the database name of the cluster:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` runs the `psql` of your computer against the Figala database through a tunnel; nothing has to be opened to the
internet.

For the older, unmanaged Fly Postgres it is `fly proxy 5432 -a <database app>`.

Compare the number of rows of your most important tables afterwards: `figala db query "select count(*) from users"`.

The copy is a snapshot: rows written to the old database after it do not come over. Put the old app in read-only or maintenance mode
for the final copy, or copy once to test and again right before the switch, into a fresh database. If the old database uses extensions
(`pgvector`, `postgis`), list them in `figala.toml` first ([Databases](../databases.md#postgres-only)).

## 4. Check, then switch the domain

The app runs at `<project>.figala.app` first. When everything works there:

```bash
figala domains add www.example.com --migration
```

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider remove Fly's `A` and `AAAA` records of the name, and set the `CNAME` Figala prints. For the root domain see
[the apex domain](../domains.md#the-apex-domain-examplecom).

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **One region.** If your app runs close to users on several continents, that is Fly's strength, and Figala does not replace it. Figala
  runs in Nuremberg, Germany, behind Cloudflare's edge.
- **A fixed price instead of usage.** Pro is €12<!--ar--> a month per project, with the database in it.
  [Figala vs Fly.io](https://figala.dev/compare/fly) counts three workloads line by line, also where Fly.io is cheaper.
- **No virtual machine:** apps run as containers under gVisor. There is no `ssh` into the app; [one-off jobs](../cli.md#figala-job) run a command
  with the live version's image and variables.
- **Only HTTP, WebSocket and SSE** come in from the internet: a raw TCP or UDP service cannot move.
- **The database** has point-in-time restore on Pro: any minute of the last 14 days.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Fly.io invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Fly.io to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/fly-io.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [fly.toml reference](https://docs.fly.io/reference/configuration)
- [Secrets](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: create and connect](https://docs.fly.io/postgres/create-and-connect)
- [Task scheduling](https://docs.fly.io/blueprints/task-scheduling)
- [Custom domains](https://docs.fly.io/networking/custom-domain)
