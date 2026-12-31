---
description: Where to host a FastAPI backend with PostgreSQL: server or function, time limits, Alembic migrations, workers, restore windows and entry prices at nine platforms, with a configuration to start from.
updated: 2026-12-31
nav: Host FastAPI with Postgres
---

# Where to host FastAPI with PostgreSQL

**Short answer.** FastAPI is a server program: it wants one process that stays up, a pool of database connections, and a step before each release for
Alembic. Render, Railway, Fly.io, DigitalOcean, Heroku and Figala give you that. On Vercel the whole app becomes one function with a time limit, and on Google Cloud Run it is a
container that stops when nobody calls it. For the least to look after, take a platform where the Postgres comes from the same place: Render, Railway,
Heroku, DigitalOcean or Figala.

This page is written by Figala. The facts about the others come from the FastAPI documentation and the providers' own pages, read on 31 December 2026
and listed under [Sources](sources.md#host-fastapi-with-postgres).

## How your app runs

| Platform | FastAPI runs as | A request may take | WebSockets |
|---|---|---|---|
| **Figala** | a server, started with uvicorn | 125 seconds to the first byte | yes, with a heartbeat every 30 seconds |
| **Render** | a server, started with uvicorn | up to 100 minutes | yes, no time limit |
| **Railway** | a server, started with Hypercorn in its template | up to 15 minutes while data flows | yes, no time limit |
| **Fly.io** | a server in a small virtual machine | not found | yes |
| **DigitalOcean** App Platform | a container; you set the start command | not found | not found |
| **Heroku** | a server, started from the `Procfile` | 30 seconds to the first byte | yes, same limits |
| **Koyeb** | a server | not found | yes |
| **Google Cloud Run** | a container that scales to zero | 5 minutes, up to 60 if you raise it | end at the same limit |
| **Vercel** | one function; the package may have 500 MB | 5 minutes, up to 800 seconds on Pro | end at the same limit |

## Migrations, workers and the database

The migration step is where `alembic upgrade head` runs, before the new version gets requests.

| Platform | Migration step | Worker | Schedule | Postgres | Restore window |
|---|---|---|---|---|---|
| **Figala** | `predeploy`; a failure keeps the old version | Pro | yes, also on Free | its own | any minute of 14 days on Pro |
| **Render** | pre-deploy command, on paid services | yes | yes, from $1 each | its own | 3 days, 7 on the Pro workspace |
| **Railway** | pre-deploy command | yes | yes, at most every 5 minutes | its own | about 4 weeks, on Pro, once you turn it on |
| **Fly.io** | `release_command` | process groups | through Cron Manager or Supercronic | its own | from the $38 plan, 10 days of backups |
| **DigitalOcean** | a job before the deployment | yes | yes, at most every 15 minutes | its own | 7 days on managed databases |
| **Heroku** | release phase | yes | Scheduler add-on | its own | none on Essential, 4 days on Standard |
| **Koyeb** | not found | yes | inside a container | its own | not found |
| **Google Cloud Run** | a separate job | worker pools | through Cloud Scheduler | Cloud SQL | up to 7 days, 35 on Enterprise Plus |
| **Vercel** | in your CI, before you promote | Daemons, in beta | calls a route; once a day on Hobby | a partner's, for example Neon | 6 hours to 30 days, by Neon plan |

## What it costs to start

The smallest listed price for an app with 512 MB that stays awake, and the smallest paid Postgres beside it, a month and net:

| Platform | The app | Postgres |
|---|---|---|
| **DigitalOcean** | $5 | $7 for development, $15 managed |
| **Fly.io** | $3.69 in the US; Frankfurt is about 15% more | $4, or $38 with point-in-time restore |
| **Render** | $7 | $6 and storage |
| **Heroku** | $7 | $5 |
| **Figala** Pro | 12 €<!--ar--> for both, with 1 GB for the app | included |
| **Railway** | by usage: $10 a GB of memory and $20 a vCPU | by usage |
| **Koyeb** | $29 for the plan and $2.68 for the instance | not checked |

Cloud Run bills an always-on instance by the second and lists no monthly price; Vercel runs functions. [Hosting prices](hosting-prices.md) has 18 platforms in euros, with memory, disk and backups.

## Settings that matter for FastAPI

- **One process or several.** The FastAPI documentation advises one uvicorn process per container when the platform starts the copies. With `--workers 2` you
  have two processes, two connection pools and twice the memory.
- **Behind a proxy.** Without `--proxy-headers` and `--forwarded-allow-ips`, FastAPI believes that every request came over `http`, and redirects break.
- **Connections.** Workers times pool size must stay below the limit of the database. Start with one worker and `max_size=5`.
- **Background tasks.** `BackgroundTasks` runs in the web process: when the process stops, the task is lost. Use a worker for anything that must finish. On a function or a
  scale-to-zero container this matters even more.
- **`0.0.0.0` and `$PORT`.** An app that listens on `127.0.0.1` starts without an error and never answers.

## On Figala

The configuration we ran with FastAPI 0.168 and asyncpg on Python 3.13, with Alembic in the place of our own migration script:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "uvicorn main:app --host 0.0.0.0 --port $PORT --forwarded-allow-ips '*'"
predeploy = "alembic upgrade head"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`npx figala@latest deploy` puts the folder online, also before you have an account. The first build took 5 minutes 47 seconds in our test, the next one 2 minutes. The free plan has
512 MB, a cron job and a Postgres, and sleeps after 15 minutes without a request. `pgvector` is one line. There is no GPU, and PyTorch is installed in its CPU version.
Everything else is in [Deploy FastAPI on Figala](../frameworks/fastapi.md).

## When another platform fits better

- **Requests that calculate for minutes:** Render, Railway or Cloud Run, or a worker with a queue anywhere.
- **Users in Asia:** Railway, Render, Fly.io, DigitalOcean and Koyeb have a region in Singapore. Figala runs in Nuremberg only.
- **An API that is called a few times a day:** Cloud Run or a free plan; you pay nothing while it waits.
- **A GPU for the model:** Google Cloud Run or Koyeb. Figala has none.

## Questions

### Can I run FastAPI on Vercel?

Yes. Vercel detects the `app` object and runs it as one function. Keep the time limit in mind, and give the database a pooled address.

### Uvicorn or Gunicorn?

Uvicorn starts several workers by itself with `--workers`, so you no longer need Gunicorn for that.

## Keep reading

- [Deploy FastAPI on Figala](../frameworks/fastapi.md)
- [Free hosting for a full-stack app with a database](free-full-stack-hosting.md)
- [App hosting with an MCP server](hosting-with-mcp-server.md)
