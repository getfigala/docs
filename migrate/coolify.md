---
description: Move apps from a self-hosted Coolify server to Figala: resources as services, Docker Compose, environment variables, the Postgres database, scheduled tasks, the domain, and when to stay on Coolify.
updated: 2026-12-26
nav: From Coolify
---

# Migrate from Coolify

Coolify runs your apps on a server you maintain. Moving to Figala means the server, its updates, its backups and its monitoring are no longer
yours to do. The apps themselves change little: Figala builds the same Dockerfile, the same Compose file and the same Railpack projects.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Coolify was read in Coolify's own documentation on 24 December 2026 ([sources](#sources)).

## 1. Write figala.toml

| On Coolify | On Figala |
|---|---|
| an application from Git, built with Nixpacks or Railpack | a service; Railpack detects it, mostly without configuration |
| an application with a Dockerfile | the same `Dockerfile` |
| a Docker Compose resource | `figala init --from docker-compose.yml` writes the `figala.toml` ([Docker Compose](../docker-compose.md)) |
| a ready image | `type = "image"` with an exact tag |
| Ports Exposes | `port`, or listen on `PORT` |
| Pre-deployment command | `predeploy`: it runs in the new image before the switch; Coolify runs it in the old container |
| Post-deployment command | a [one-off job](../cli.md#figala-job) |
| Scheduled Tasks | a service with `type = "cron"`, `schedule` and `command`; Figala's schedule is UTC, Coolify's follows the server's time zone |
| Persistent storage | `volume = { path = "/data", size = "1gb" }`, or [file storage](../storage.md) |
| a Postgres resource | `[databases.db]` with `engine = "postgres"` |
| a one-click service (n8n, Umami, …) | one of the [templates](https://figala.dev/templates), or its image |

A complete example:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`. One Figala project is one app with its services and one database; make a project for each app on the server.

## 2. Move the variables

On the resource's **Environment Variables** page switch to the Developer view: it shows all the values in `.env` format. Copy them into a
`.env` file. A locked value cannot be read back: get it from where it came from, or make a new one. Remove the database's address, which
comes from the project's own database on Figala. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. Code that reads `COOLIFY_URL`, `COOLIFY_FQDN` or a `SERVICE_FQDN_…` variable needs a value of your own. Delete the `.env` file when you are done.

## 3. Copy the Postgres database

You have the server, so nothing has to be opened. Over SSH, with the name of the database's container:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` runs the `psql` of your computer against the Figala database through a tunnel; nothing has to be opened to the
internet.

Compare the number of rows of your most important tables afterwards: `figala db query "select count(*) from users"`. A backup file
Coolify made is in `pg_dump`'s custom format; `pg_restore --no-owner --no-acl -f dump.sql <file>` turns it into SQL.

The copy is a snapshot: rows written to the old database after it do not come over. Put the old app in read-only or maintenance mode
for the final copy, or copy once to test and again right before the switch, into a fresh database. If the old database uses extensions
(`pgvector`, `postgis`), list them in `figala.toml` first ([Databases](../databases.md#postgres-only)).

## 4. Copy the files

Uploads in a MinIO of your Coolify server (or in any S3 bucket) go into a Figala bucket. Add it to `figala.toml` and deploy, so that the
app gets the `S3_…` variables ([File storage](../storage.md#the-variables)):

```toml
[buckets.files]
public = false
```

Then copy with [rclone](https://rclone.org/downloads/) from your computer. The old keys stand in the variables of the MinIO resource; `figala run`
gives the new ones to the command, so nothing has to be written down:

```bash
export RCLONE_CONFIG_OLD_TYPE=s3 RCLONE_CONFIG_OLD_PROVIDER=Minio RCLONE_CONFIG_OLD_ENDPOINT=https://minio.example.com
export RCLONE_CONFIG_OLD_ACCESS_KEY_ID=<old key> RCLONE_CONFIG_OLD_SECRET_ACCESS_KEY=<old secret>

figala run --no-tunnel -- sh -c '
  export RCLONE_CONFIG_NEW_TYPE=s3 RCLONE_CONFIG_NEW_PROVIDER=Cloudflare RCLONE_CONFIG_NEW_NO_CHECK_BUCKET=true
  export RCLONE_CONFIG_NEW_ENDPOINT="$S3_ENDPOINT" RCLONE_CONFIG_NEW_ACCESS_KEY_ID="$S3_ACCESS_KEY_ID"
  export RCLONE_CONFIG_NEW_SECRET_ACCESS_KEY="$S3_SECRET_ACCESS_KEY"
  rclone copy --progress "old:<old bucket>" "new:$S3_BUCKET"'
```

The names and the content types stay the same. Run it again right before the switch: it copies only what is new. If your database stores full
addresses of the old bucket, replace them there. Files on a persistent volume: put them in a bucket the same way, from the volume's folder
on the server (`rclone copy /data/uploads "new:…"`).

## 5. Check, then switch the domain

The app runs at `<project>.figala.app` first. When everything works there:

```bash
figala domains add www.example.com --migration
```

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider remove the `A` record that points to your server, and set the `CNAME` Figala prints. For the root domain see
[the apex domain](../domains.md#the-apex-domain-examplecom).

Keep the old app for a few days. To go back, point the record at the old address again.

## When to stay on Coolify

- **Many small apps on one server:** the server costs the same however many apps it runs. For an agency with ten small sites, Coolify is
  cheaper; [Figala vs Coolify](https://figala.dev/compare/coolify) shows the numbers.
- **You need root**, raw TCP or UDP ports, a GPU, or software that wants a whole machine.
- **You like running servers**, and somebody takes over when you are on holiday.

What Figala does instead of you: system and database updates, backups with a restore test, certificates, monitoring, isolation
between apps with gVisor, and mail delivery. Pro is €12<!--ar--> a month per project.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With the last invoice of your server (or of Coolify Cloud) you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Coolify to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/coolify.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [Environment variables](https://coolify.io/docs/applications/configuration/environment-variables)
- [General configuration: build packs, pre- and post-deployment](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Backups](https://coolify.io/docs/databases/backups)
- [Scheduled tasks](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domains](https://coolify.io/docs/core/networking/domains)
