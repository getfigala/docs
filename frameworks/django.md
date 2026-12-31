---
description: Deploy a Django app with PostgreSQL on servers in the EU: the tested figala.toml with gunicorn, WhiteNoise and migrations, a generated secret key, CSRF behind the proxy, the admin user, limits and what to do when it fails.
updated: 2026-12-26
---

# Deploy Django on Figala

Figala runs your Django app with gunicorn on servers in the EU, with a managed PostgreSQL database, custom domains and
email. This guide was checked with Django 6.1, gunicorn 27 and psycopg 3.3 on Python 3.13 on 2026-11-19.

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
- **From the template:** `figala templates deploy django --repo my-app`.

Figala builds with Railpack: a `requirements.txt`, a `pyproject.toml` with `uv.lock`, `poetry.lock` or `pdm.lock`, or a
`Pipfile` makes it a Python app. The Python version comes from `.python-version` or `runtime.txt`, otherwise it is 3.13.

## Configuration

This `figala.toml` in the repository root is the one the template uses (its `predeploy` also retries twice, because a database
that was created a minute ago can still restart):

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
build = "python manage.py collectstatic --noinput"
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "python manage.py migrate --noinput"
health = "/health/"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
DJANGO_SECRET_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

- `config.wsgi` is the package that holds your `wsgi.py`.
- `predeploy` runs once per deployment with the new image, before traffic switches; if a migration fails, the old version
  keeps serving.
- The generated secret key is created on the first deployment and stays the same afterwards.

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.
## Django on Figala

- **The settings that matter** behind Figala's proxy:

  ```python
  import os

  SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "")
  DEBUG = os.environ.get("DJANGO_DEBUG") == "1"
  ALLOWED_HOSTS = ["*"]  # Figala routes only your project's addresses to the app; list your domains if you like
  PUBLIC_URL = os.environ.get("FIGALA_PUBLIC_URL", "")
  CSRF_TRUSTED_ORIGINS = [PUBLIC_URL] if PUBLIC_URL else []
  SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
  SESSION_COOKIE_SECURE = CSRF_COOKIE_SECURE = not DEBUG
  ```

  If you list hosts in `ALLOWED_HOSTS`, keep the `figala.app` address among them: the health check asks for it.
  With a custom domain add it to `CSRF_TRUSTED_ORIGINS`, otherwise the admin's sign-in form answers 403.
- **The database:** `DATABASE_URL` is a normal `postgresql://` address; `dj-database-url` or a few lines with `urllib.parse` turn it
  into the `DATABASES` entry.
- **Static files:** WhiteNoise serves them from the app (`whitenoise.middleware.WhiteNoiseMiddleware` right after
  `SecurityMiddleware`); `collectstatic` runs in the build.
- **The admin user:** `figala run -- python manage.py createsuperuser` runs the command on your machine with the service's
  variables, and reaches the database through a tunnel.
- **Uploaded media** do not stay on the app's disk after a deployment: use [file storage](../storage.md) with
  `django-storages`, or a volume.
- **Celery** (from the Pro plan): a second service with `start = "celery -A config worker"` in the same `figala.toml`; the broker is a
  Valkey container next to it, as in the [Flask guide](flask.md#flask-on-figala).

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources. More: [Variables and secrets](../variables.md).
- A new variable is a secret (masked, never shown again) unless its name has a public prefix.

## How long it takes

The template went live from a folder in under 5 minutes on a cold build (229 to 287 seconds, 2026-11-19); later builds reuse the
cache.

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: the package name in `start` is wrong, `collectstatic` fails because a setting needs a variable the build does not
  have (give it a default), or the health path has no trailing slash and answers with a redirect.
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
- The numbers every app has to fit (request size, build memory, the sandbox): [Limits](../limits.md).
