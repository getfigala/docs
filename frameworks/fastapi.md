---
description: Deploy a FastAPI app with PostgreSQL on servers in the EU: the tested figala.toml with uvicorn, migrations before each release, async connections, limits and what to do when it fails.
updated: 2026-12-30
---

# Deploy FastAPI on Figala

Figala runs your FastAPI app as a server in the EU, with a managed PostgreSQL database, custom domains and email. This
guide was checked with FastAPI 0.168, uvicorn 0.58 and asyncpg 0.32 on Python 3.13 on 2026-12-24.

The free plan runs one app with its own PostgreSQL without a card; the app sleeps after 15 minutes without requests and wakes on
the next one. Pro is €12<!--ar--> a month per project: no sleep, a custom domain, restore to any minute of the last 14 days
([pricing](https://figala.dev/pricing.md)).

## Deploy

- **From your folder:** `npx figala@latest deploy`. The CLI packs the folder without `.env*`, `.git` and installed packages, builds it and
  waits until the app is live. Without an account it deploys anyway and prints a link to claim the app.
- **From GitHub:** in the dashboard open **Deploy a repository** and pick it, or run `figala git connect owner/name` (an
  agent: `connect_git`, then `deploy`). It builds right away, and after that every push to the branch deploys. With the Pro
  plan every pull request gets a preview with its own address.
- **With your AI agent:** ask it to put the app online on Figala and give it `https://figala.dev/agents.md`.
- **From the template:** `figala templates deploy fastapi --repo my-app`.

Figala builds with Railpack: a `requirements.txt`, a `pyproject.toml` with `uv.lock`, `poetry.lock` or `pdm.lock`, or a
`Pipfile` makes it a Python app. The Python version comes from `.python-version` or `runtime.txt`, otherwise it is 3.13.

## Configuration

This `figala.toml` in the repository root is the one we ran:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "uvicorn main:app --host 0.0.0.0 --port $PORT --forwarded-allow-ips '*'"
predeploy = "python migrate.py"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `main:app` is the file and the variable of your app; for a package it is for example `app.main:app`.
- Without a `start`, Figala [finds the app in the usual files](README.md#python-without-a-start-command) and starts it with uvicorn.
- `--forwarded-allow-ips '*'` makes uvicorn read the original scheme, so redirects and `request.url` say `https`. Only
  Figala's proxy and the project's own services can reach the app, so trusting them is safe here.
- `predeploy` runs once per deployment with the new image, before traffic switches; if it fails, the old version keeps
  serving. With Alembic it is `alembic upgrade head`.

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.
## FastAPI on Figala

- **The database** is created with the first deployment, and `DATABASE_URL` is a normal `postgresql://` address. asyncpg takes
  it as it is:

  ```python
  import os
  from contextlib import asynccontextmanager

  import asyncpg
  from fastapi import FastAPI


  @asynccontextmanager
  async def lifespan(app: FastAPI):
      app.state.pool = await asyncpg.create_pool(os.environ["DATABASE_URL"], min_size=1, max_size=5)
      yield
      await app.state.pool.close()


  app = FastAPI(lifespan=lifespan)


  @app.get("/health")
  async def health():
      await app.state.pool.fetchval("select 1")
      return {"ok": True}
  ```

- **SQLAlchemy** needs the driver in the address: replace `postgresql://` with `postgresql+asyncpg://` (async) or
  `postgresql+psycopg://` in your settings.
- **More workers:** `--workers 2` starts two processes; each has its own connection pool and its own memory. On the free plan
  (512 MB) one worker is the right start.
- **Background work:** a second service with its own `start` in the same `figala.toml`, or a `cron` service. The free plan has room
  for a web service and a cron job; a permanent worker needs Pro.
- **Vector search:** `extensions = ["pgvector"]` under `[databases.db]`.
- **WebSockets and server-sent events** work; send a heartbeat at least every 30 seconds.

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources. More: [Variables and secrets](../variables.md).
- A new variable is a secret (masked, never shown again) unless its name has a public prefix.

## How long it takes

Our test app went from `figala deploy` to a live address in 5 minutes 47 seconds on 2026-12-24, with an empty build store: the first
build downloads and unpacks the build image and Python. The second deployment of the same app, with the installed packages reused, took 2 minutes 3 seconds.

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: the app listens on `127.0.0.1` instead of `0.0.0.0`, the module name in `start` is wrong, or a package needs a
  system library that is not in the image (then use a `Dockerfile`).
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
- The numbers every app has to fit (request size, build memory, the sandbox): [Limits](../limits.md).
