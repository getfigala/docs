---
description: Move a Heroku app to Figala step by step: the Procfile as figala.toml, config vars, Heroku Postgres with a row-count check, Scheduler jobs, the domain, and what is different.
updated: 2026-12-28
nav: From Heroku
---

# Migrate from Heroku

A Heroku app moves to Figala as it is: the same code, started with the same commands. The `Procfile` becomes `figala.toml`, the
config vars move with two commands, and Figala copies the Postgres database.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it
says about Heroku was read in Heroku's own documentation on 24 December 2026 ([sources](#sources)). If you have not decided yet:
[Leaving Heroku in 2027](../choose/leaving-heroku.md) has the dates, the other platforms, and when to stay.

## 1. Turn the Procfile into figala.toml

| On Heroku | On Figala |
|---|---|
| `web:` in the `Procfile` | a service with `primary = true` and `start` |
| `web: heroku-php-apache2 web/`, or the name of a Go program | leave `start` out: the build reads the folder or the program from the `Procfile`, and starts the app with it |
| `worker:` and other process types | a service with `type = "worker"` (Pro plan and up) |
| `release:` | `predeploy` on the web service: it runs once before the switch, and if it fails the old version stays |
| Heroku Scheduler | a service with `type = "cron"`, `schedule` (UTC) and `command` |
| Heroku Postgres | `[databases.db]` with `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"` if it is the only database, or a Valkey container next to Postgres |
| Buildpacks | detected by [Railpack](https://railpack.com) from the lockfile, or your `Dockerfile` |
| `heroku-postbuild` in `package.json` | move the command into the `build` script |
| Dyno size | `size` of the service; the plan's memory is shared by the services of the project |

This `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

becomes this `figala.toml` in the root of the repository:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Then `npx figala@latest deploy`. As on Heroku, the app listens on `PORT`; bind it to `0.0.0.0`.

## 2. Move the variables

```bash
heroku config -a <app> -s > .env
```

Remove `DATABASE_URL`, `REDIS_URL` and the other add-ons' addresses from the file: on Figala they come from the project's own
resources. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. Code that reads `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` or `DYNO` needs a value of your own. Delete the `.env` file when you are done.

## 3. Copy the Postgres database

Heroku Postgres accepts connections from outside with SSL, except in Private Spaces and on Shield plans. Get the address:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala copies the database for you and compares the number of rows in every table on both sides. In the panel it is the
**Migration** page; with the API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` is the compatibility report's ([how to start one](../migrate.md#the-compatibility-report)). The connection string is
stored encrypted and deleted when the copy ends.

By hand, or from a Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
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

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider replace the `CNAME` to `….herokudns.com` with the one Figala prints. Heroku needs an `ALIAS` or `ANAME` for a root
domain; what Figala needs is under [the apex domain](../domains.md#the-apex-domain-examplecom).

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **The price is fixed per project.** Pro is €12<!--ar--> a month for up to 3 services in 1 GB of memory, with the database
  in it. [Figala vs Heroku](https://figala.dev/compare/heroku) counts three workloads line by line, also where Heroku is cheaper.
- **The free plan** runs one web service, one cron job and a Postgres database without a card; the app sleeps after 15 minutes
  without requests.
- **The disk:** a dyno's filesystem is thrown away at every restart. On Figala a service can have a persistent `volume`, and there
  is [file storage](../storage.md) for uploads.
- **Email** is part of the platform: [app email](../email.md) replaces an email add-on for transactional mail.
- **One region**, Nuremberg in Germany. On Heroku you choose between the United States and Europe.
- **There is no add-on marketplace.** A service you use through an add-on keeps working with its own address and key.
- Heroku says that new Enterprise Account contracts are available in limited cases only, and that nothing changes for customers who pay
  by card. The versions that end in 2027 are in [Leaving Heroku in 2027](../choose/leaving-heroku.md#the-dates-in-2027).

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Heroku invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Heroku to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/heroku.md first. Write
> figala.toml, deploy, and tell me before you copy the database or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [Heroku CLI commands](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Connecting to Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Importing and exporting Heroku Postgres databases](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [The Procfile](https://devcenter.heroku.com/articles/procfile)
- [Release phase](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dynos: ephemeral filesystem](https://devcenter.heroku.com/articles/dynos)
- [Custom domain names](https://devcenter.heroku.com/articles/custom-domains)
- [An update on Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
