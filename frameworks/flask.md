---
description: Deploy a Flask app with PostgreSQL on servers in the EU: the tested figala.toml with gunicorn, a migration command before each release, proxy headers, limits and what to do when it fails.
updated: 2026-12-30
---

# Deploy Flask on Figala

Figala runs your Flask app with gunicorn on servers in the EU, with a managed PostgreSQL database, custom domains and
email. This guide was checked with Flask 3.1, gunicorn 27 and psycopg 3.3 on Python 3.13 on 2026-12-24.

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
- **From the template:** `figala templates deploy flask --repo my-app`.

Figala builds with Railpack: a `requirements.txt`, a `pyproject.toml` with `uv.lock`, `poetry.lock` or `pdm.lock`, or a
`Pipfile` makes it a Python app. The Python version comes from `.python-version` or `runtime.txt`, otherwise it is 3.13.

## Configuration

This `figala.toml` in the repository root is the one we ran:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "flask --app app migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `app:app` is the file and the variable of your app; with a factory it is `"app:create_app()"`.
- gunicorn has to be in your `requirements.txt`: `flask run` is the development server.
- Without a `start`, Figala [finds the app in the usual files](README.md#python-without-a-start-command) and starts it, with gunicorn when it is installed.
- `predeploy` runs once per deployment with the new image, before traffic switches; if it fails, the old version keeps
  serving. Here it is a command of the app itself (`@app.cli.command("migrate")`); with Flask-Migrate it is `flask db upgrade`.

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.
## Flask on Figala

- **The database** is created with the first deployment, and `DATABASE_URL` is a normal `postgresql://` address, which psycopg 3
  takes as it is. With SQLAlchemy and psycopg 3 replace `postgresql://` with `postgresql+psycopg://`.
- **HTTPS behind the proxy:** Figala ends HTTPS at the edge and forwards the original scheme. For `url_for(..., _external=True)`
  and secure redirects wrap the app once:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **The session key:** `SECRET_KEY = { generate = "secret" }` under `[services.web.env]` creates one on the first deployment and
  keeps it afterwards.
- **Memory:** every gunicorn worker is a process of its own. Two workers fit a small app into the free plan's 512 MB; add threads
  (`--threads 4`) before you add workers.
- **Background work** (from the Pro plan): a second service with its own `start`, for example `celery -A app worker`, in the same
  `figala.toml`. The broker is a Valkey container next to it, reached at `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.5"
  port = 6379
  size = "256mb"
  ```

- **Uploaded files** do not stay on the app's disk after a deployment: use [file storage](../storage.md) or a volume.

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources. More: [Variables and secrets](../variables.md).
- A new variable is a secret (masked, never shown again) unless its name has a public prefix.

## How long it takes

Our test app went from `figala deploy` to a live address in 2 minutes 27 seconds on 2026-12-24, in a project that had built a Python app
before. The very first build of a project takes 4 to 6 minutes, because it downloads and unpacks the build image.

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: gunicorn is missing from `requirements.txt`, the app listens on `127.0.0.1` instead of `0.0.0.0`, or the module name
  in `start` is wrong.
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
- The numbers every app has to fit (request size, build memory, the sandbox): [Limits](../limits.md).
