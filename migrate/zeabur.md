---
description: Move an app from Zeabur to Figala before or after the shutdown on 31 December 2026: zbpack.json as figala.toml, variables, Postgres from the live database or from a downloaded backup, files, and the domain.
updated: 2026-12-30
nav: From Zeabur
---

# Migrate from Zeabur

Zeabur shuts down on 31 December 2026 at 16:00 UTC. After that it deletes the services and data on its shared clusters and on the
servers rented from it, its backups included, and `*.zeabur.app` addresses stop working. If your app is still there, **copy the data first**
(steps 1 and 2) and choose the new place afterwards.

If the date has passed, you need your repository and the backup you downloaded: go on with [step 3](#3-write-figalatoml).

This page is written by Figala; what it says about Zeabur was read on Zeabur's own pages on 30 December 2026 ([sources](#sources)). Zeabur itself
points to Zeabur OSS, a free version that you run on your own server. That is the closest replacement if you want to keep the same dashboard and
have a server.

## 1. Save the variables

Services on the shared clusters are paused since 1 December. Start a service again to read its data:

```bash
npx zeabur@latest service restart --id <service id>
```

In the service's **Variables** tab, **Edit as Raw** shows everything as `.env` lines. Two things are easy to miss:

- References are not filled in: a line can say `${PASSWORD}`. Write the value in its place.
- Variables that come from another service, such as the database's address, are not in the app's own list.

## 2. Save the data

**Postgres, while it runs.** The database service's **Instruction** tab shows the public host, port and password. Use a `pg_dump` that is at least as new as
the server:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://root:<password>@<host>:<port>/zeabur"
```

**A backup from the dashboard.** The **Backup** tab has a download button (paid Zeabur plans). The file for Postgres is the output of `pg_dumpall`: it also holds
roles and other databases, so it needs one more command in step 5.

**Files.** The service's **Files** page downloads one file at a time. For a whole directory:

```bash
npx zeabur@latest service exec --id <service id> -i=false -- sh -c 'tar czf - -C / <path> | base64' \
  | grep -v -E '^(INFO|ERROR)' | base64 -d > files.tgz
```

Zeabur documents a limit on the output of this command, so open the archive and check that everything is in it before the original is gone.

## 3. Write figala.toml

| On Zeabur | In `figala.toml` |
|---|---|
| a GitHub service | a service; the public one gets `primary = true` |
| `build_command` in `zbpack.json`, or `ZBPACK_BUILD_COMMAND` | `build`, only if the detected one is not right |
| `start_command`, or `ZBPACK_START_COMMAND` | `start` |
| a migration in the start command, `migrate && _startup` | `predeploy` for the migration, and your real start command in `start`: `_startup` exists only on Zeabur |
| the HTTP path of the health check | `health` |
| a volume with its Mount Directory | `volume = { path = "/data", size = "1gb" }` |
| the PostgreSQL service | `[databases.db]` with `engine = "postgres"` |
| the MySQL or MariaDB service | `engine = "mariadb"`; there is no MySQL |
| the Redis service | `engine = "valkey"` if it is the only database, or a Valkey container next to Postgres |
| MongoDB | not available as a managed database |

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

Then `npx figala@latest deploy` in the folder. It works before you sign up; you [claim the app](../claim.md) with a link. As on Zeabur, the app listens on
`PORT`.

## 4. Set the variables

Leave out `ZEABUR_*`, `PORT` and the addresses of Zeabur's own databases. Code that reads `POSTGRES_CONNECTION_STRING` or `POSTGRES_URI` gets the new address like this:

```toml
[services.web.env]
POSTGRES_CONNECTION_STRING = "${{db.DATABASE_URL}}"
```

The rest goes in one command, and every value is stored as a secret:

```bash
figala env push .env
```

Code that reads `ZEABUR_WEB_URL` or `ZEABUR_WEB_DOMAIN` needs a value of your own. Delete the `.env` file when you are done.

## 5. Load the database

From a `pg_dump` file:

```bash
figala db shell -- -v ON_ERROR_STOP=1 -f dump.sql
```

From a dashboard backup, first take your own database out of the file. Loaded as it is, the file tries to create a role, switches to another
database, and your tables do not arrive:

```bash
sed -n '/^\\connect zeabur$/,$p' data.sql \
  | grep -v -E '^\\(connect|restrict|unrestrict) |^ALTER .* OWNER TO ' > dump.sql
figala db shell -- -v ON_ERROR_STOP=1 -f dump.sql
```

`zeabur` is the database's name in Zeabur's own template; use yours if you changed it. We tried this on 30 December 2026 with a `pg_dumpall` file of
Postgres 18 that had the same role and database names: every row of the tables arrived.

`figala db shell` runs the `psql` of your computer against the Figala database through a tunnel. If the old database uses extensions (`pgvector`,
`postgis`), list them in `figala.toml` first ([Databases](../databases.md#postgres-only)).

## 6. Check, then switch the domain

The app runs at `<project>.figala.app` first. When everything works there:

```bash
figala domains add www.example.com --migration
```

At your DNS provider replace the `CNAME` to `….clusters.zeabur.com`, or the `A` record to a Zeabur server, with the record that Figala prints. A domain bought at Zeabur can no longer
be renewed there: ask for its transfer in the Zeabur dashboard before the shutdown.

## What is different

- **One region**, Nuremberg in Germany. If your users are in Asia, every request travels to Europe and back, and a host with a region near them will be faster.
- **The interface and the documentation are in English.** An agent can explain them in your language.
- **A fixed price per project.** The free plan runs one web service, one cron job and a Postgres database without a card; the app sleeps after 15 minutes without requests.
  Pro is €12<!--ar--> a month for up to 3 services in 1 GB of memory, with the database in it and your own domain ([pricing](https://figala.dev/pricing.md)).
- **Paid plans take a card:** Visa, Mastercard, American Express, UnionPay or JCB. There is no Alipay or WeChat Pay ([Paying for Figala](../payment.md)).
- **Backups** run by themselves, and a paid database can be restored to any minute of the kept period ([Databases](../databases.md)).

## Let us move it

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). After the shutdown we need your repository and the backup file.

## With an AI agent

Paste this to Claude Code, Codex, DeepSeek Harness, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Zeabur to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/zeabur.md first. Save the
> variables and the database from Zeabur before anything else, then write figala.toml and deploy. Tell me before you change DNS.

<!-- /prompt -->

## Sources

Read on 30 December 2026:

- [Zeabur is shutting down](https://zeabur.com/blogs/zeabur-is-shutting-down)
- [Migrate from Zeabur](https://zeabur.com/blogs/migrate-from-zeabur) and [Migrate to Zeabur OSS](https://zeabur.com/blogs/migrate-to-zeabur-oss)
- [Environment variables](https://zeabur.com/docs/en-US/deploy/config/environment-variables)
- [Public networking](https://zeabur.com/docs/en-US/deploy/networking/public-networking)
- [Health checks](https://zeabur.com/docs/en-US/operations/monitoring/health-checks)
- [Volumes](https://zeabur.com/docs/en-US/operations/data/volumes), [files](https://zeabur.com/docs/en-US/operations/data/file-management) and [backups](https://zeabur.com/docs/en-US/operations/data/backup-restore)
- [The PostgreSQL template](https://zeabur.com/templates/B20CX0)
