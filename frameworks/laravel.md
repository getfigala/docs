---
description: Deploy a Laravel app with PostgreSQL on servers in the EU: the tested figala.toml with FrankenPHP, a generated app key, migrations before each release, HTTPS behind the proxy, queues, files, email, limits and what to do when it fails.
updated: 2026-12-26
---

# Deploy Laravel on Figala

Figala runs your Laravel app with FrankenPHP on servers in the EU, with a managed PostgreSQL database, custom domains and
email. This guide was checked with a new Laravel 13 app on PHP 8.3 and Node 24 on 2026-12-24.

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
- **From the template:** `figala templates deploy laravel --repo my-app`.

Figala builds with Railpack: a `composer.json` with an `artisan` file makes it a Laravel app. The build runs `composer install`, and, when
there is a `package.json`, `npm install` and `npm run build` for Vite. The web root is `public`. The PHP version comes from `composer.json`:
`^8.3` gives PHP 8.3, `^8.4` gives 8.4, and an older `^8.2` gives 8.4, the usual version. If a package in `composer.lock` needs a newer PHP, that one is used.

## Configuration

This `figala.toml` in the repository root is the one we ran:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
# A new database may still restart in its first minutes: the migration retries twice.
predeploy = "php artisan migrate --force || { sleep 20; php artisan migrate --force; } || { sleep 40; php artisan migrate --force; }"
health = "/up"

[services.web.env]
APP_ENV = "production"
APP_DEBUG = "false"
APP_SECRET = { generate = "secret" }
APP_URL = "${{web.PUBLIC_URL}}"
LOG_CHANNEL = "stderr"
DB_CONNECTION = "pgsql"
DB_URL = "${{db.DATABASE_URL}}"
RAILPACK_SKIP_MIGRATIONS = "true"

[databases.db]
engine = "postgres"
```

Three small changes in the app go with it:

1. **The PostgreSQL extension**, in the `require` part of `composer.json`: `"ext-pdo_pgsql": "*"`. The build installs the drivers for PostgreSQL and
   MySQL in every Laravel app, and the other extensions that `composer.json` and the packages in `composer.lock` name; the line also tells Composer on your machine.
2. **The app key** from the generated secret, in `config/app.php`. It is created on the first deployment and stays the same afterwards. The web
   server gets this key on Figala without the line too; a queue worker, a cron job and the pre-deploy command need it. If you already have an
   `APP_KEY`, set it with `figala env set APP_KEY=...` instead, and it wins:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS behind the proxy**, in `bootstrap/app.php`; without it Laravel writes `http://` links:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Only Figala's proxy and the project's own services can reach the app, so trusting them is safe here.

What the lines of `figala.toml` do:

- `predeploy` runs once per deployment with the new image, before traffic switches; if a migration fails, the old version keeps
  serving.
- `RAILPACK_SKIP_MIGRATIONS` turns off the second migration that Railpack's start script would run at every start. The script still links the
  public disk, clears the cache and caches the configuration, routes and views with the running app's variables.
- `APP_URL` is the app's `figala.app` address. After you connect your own domain, set it to that: `APP_URL = "https://www.example.com"`.
- `/up` is Laravel's own health route.

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.

## Laravel on Figala

- **Sessions, cache and queue** use the database in a new Laravel app, so they work without anything else.
- **Artisan commands:** `figala run -- php artisan tinker` runs on your machine with the service's variables, and reaches the database through
  a tunnel.
- **The queue worker** (from the Pro plan) is a second service in the same `figala.toml`, with `type = "worker"`, the same `[env]` values and
  `start = "php artisan queue:work --max-time=3600"`.
- **The scheduler** is a cron service: `type = "cron"`, `schedule = "*/5 * * * *"` and `command = "php artisan schedule:run"`. Schedules are in UTC.
- **Uploaded files** do not stay on the app's disk after a deployment: use [file storage](../storage.md) with Laravel's `s3` disk
  (`league/flysystem-aws-s3-v3`), or a volume.
- **Email:** turn on [app email](../email.md) and set `MAIL_MAILER = "smtp"` and `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources. More: [Variables and secrets](../variables.md).
- A new variable is a secret (masked, never shown again) unless its name has a public prefix. `VITE_` variables are public and are given to
  the build.

## How long it takes

Our test app went from `figala deploy` to a live address in 7 minutes 39 seconds on 2026-12-24, as the first build of a new project: PHP with
its extensions, Node, the Composer and npm packages and the Vite build all start from an empty build store. The same app,
deployed again without a change, took 1 minute.

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: `No application encryption key`
  means that neither `APP_KEY` nor `APP_SECRET` is set; a package in `composer.lock` that excludes the PHP version named in `composer.json` stops
  `composer install`, and the message names the package.
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
- The numbers every app has to fit (request size, build memory, the sandbox): [Limits](../limits.md).
