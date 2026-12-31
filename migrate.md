---
description: Move an app to Figala from Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Zeabur, Deno Deploy, Val Town, Lovable or Bolt: a guide per platform, the compatibility report, the variables, the Postgres database with a row-count check, and the domain switch.
updated: 2026-12-30
nav: Migrate from another platform
---

# Migrate from another platform

A migration has six steps. The old platform keeps serving your users until the last one:

1. Pick the source platform and the repository.
2. Read the **compatibility report**: what in the code is tied to the old platform, with the replacement on Figala.
3. Paste the variables.
4. Copy the Postgres database. Figala compares the row count of every table.
5. Check the app on its Figala address.
6. Switch the domain, only after you approve it.

In the dashboard this is the **Migration** page of your organization (Get started → By migrating). Everything
below works with the [API](/docs/api) too, so an agent can do the same.

## We move it for you

For the first 20 organizations we do the migration ourselves, free of charge: one app with its database and domain, from any platform,
also from one without a guide here.

1. On the **Migration** page of your organization choose **Ask for the move**, and write what the app is made of. The page shows how many
   of the 20 places are left.
2. We write to your account's email address within one business day, from `support@figala.dev`, and agree on the steps and the time.
3. You invite us to your organization as a developer, and remove us when it is done. We never ask for a password or a token in an email.
4. We prepare `figala.toml`, the deployment and the database copy. You check the app at its figala.app address, then switch the domain.

It is once per organization. New features and changes to the logic of the app are not part of it; the expert help section of the
[Terms of Service](https://figala.dev/legal/terms) applies, without a price. Afterwards we ask you what was good and what was missing.

With the API, or from an agent:

```bash
curl -X POST https://figala.dev/v1/support/expert-requests \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"package": "migration", "source": "fly-io", "description": "Next.js app in owner/repo, Postgres with 2 GB, one domain"}'
```

## A guide per platform

Each guide maps the old platform's configuration to `figala.toml` line by line, says how to get the variables and the database
out, and lists what is different or missing on Figala:

| From | What moves |
|---|---|
| [Heroku](migrate/heroku.md) | the `Procfile`, config vars, Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, environment variables, Render Postgres, cron jobs, disks |
| [Railway](migrate/railway.md) | `railway.json` or `railway.toml`, variables, Postgres, volumes, cron schedules |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, secrets, Managed Postgres, volumes, scheduled jobs |
| [Vercel](migrate/vercel.md) | functions, `vercel.json`, crons, environment variables, a Marketplace database |
| [Netlify](migrate/netlify.md) | `netlify.toml`, functions, forms, scheduled functions, environment variables |
| [Coolify](migrate/coolify.md) | applications, Docker Compose resources, databases, scheduled tasks |
| [Koyeb](migrate/koyeb.md) | services, environment variables, a Database Service |
| [Zeabur](migrate/zeabur.md) | services, variables, Postgres from the live database or from a downloaded backup, files |
| [Deno Deploy](migrate/deno-deploy.md) | `Deno.serve` apps, Deno KV, `Deno.cron`, a Prisma Postgres database |
| [Val Town](migrate/val-town.md) | HTTP and cron vals, `std/sqlite`, `std/blob` |
| Lovable or Bolt | [Host a Lovable app](choose/lovable-app-hosting.md) |
| a Docker Compose file on any server | [Deploy from a Docker Compose file](/docs/docker-compose) |

From a platform that is not listed the same three commands work: `npx figala@latest deploy` in the folder, `figala env push .env` for the
variables, and `figala db shell -- -f dump.sql` for a Postgres dump.

## The compatibility report

Figala reads the repository and lists what will not work the same way outside the old platform. Each finding has the
pattern, the files and the replacement:

| Finding | Replacement on Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | The `pg` package with `DATABASE_URL`, a Valkey database with `REDIS_URL`, file storage with any S3 client |
| `@vercel/analytics`, `@vercel/speed-insights` | They measure only on Vercel: remove them, or deploy the Umami template |
| `export const runtime = 'edge'` | Delete the line: Figala runs Node, the route works the same |
| `vercel.json` redirects, rewrites, headers | The framework's own (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| `vercel.json` crons | A cron service in `figala.toml` |
| `api/` functions (Vercel, without Next.js), `netlify/functions/` | Routes of the app, or a separate service |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; the form handled by the app, the mail sent with [app email](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml`, `fly.toml` | Services and databases in [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Converted to `figala.toml` for you: [Deploy from a Docker Compose file](/docs/docker-compose) |
| `Deno.openKv`, `Deno.cron` | A table in Postgres with the same calls, a cron service: [Migrate from Deno Deploy](migrate/deno-deploy.md) |
| `https://esm.town/v/…` imports, `std/sqlite`, `std/blob`, `std/email` | The file copied into the project; Postgres, file storage, app email: [Migrate from Val Town](migrate/val-town.md) |
| `process.env.VERCEL_URL` and other platform variables | Your own variable, or the service address |

Start a report from a repository in your organization's GitHub installation (Figala only reads it):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

`source` is one of `vercel`, `netlify`, `railway`, `render`, `heroku`, `koyeb`, `fly-io`, `coolify`, `deno-deploy`, `val-town`, `lovable`
and `bolt`.

Or send the files themselves (`files`: path → content, at most 300 files and 2 MB), for example from a local folder
that is not on GitHub. Read the report again any time with `GET /v1/imports/{id}/report`; the findings are in
`findings`, each with `id`, `rule`, `severity` (`warning` or `info`), `pattern`, `files` and `replacement`.

## Variables

Paste the `.env` of the old platform onto a service with `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Every value is stored as a secret. The old platform's own variables
are skipped: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `FLY_*`, `ECTO_IPV6`,
`COOLIFY_*`, `DENO_DEPLOY`, `DENO_DEPLOYMENT_ID`, `DENO_TIMELINE`, `PORT`, `NODE_ENV`, and `FIGALA_*`. The response lists the keys, never the values. The next deployment starts with them.

## Database

Figala copies a Postgres database into a Postgres database of the project with `pg_dump` and `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- The target must be ready. Its tables with the same names are replaced, so copy into a fresh database.
- The schema, the data, the sequences, the indexes, the views and the constraints come over. Owners and grants do not:
  everything belongs to the database's own user.
- If the source uses extensions, turn them on in the target first ([Databases](/docs/databases)).
- The old database must accept connections from the internet with a password (most providers have a connection
  string for this).
- The import runs in the background. `GET /v1/imports/{id}` shows `database.status`: `queued`, `running`, then `done`
  with the number of tables and rows on both sides, or `failed` with the error. A table whose row count differs is
  listed, and the import counts as failed.
- The connection string is stored encrypted and deleted when the import ends.

If the old database cannot be reached from the internet, make a dump where it can be reached
(`pg_dump --no-owner --no-acl -f dump.sql …`) and load it through a tunnel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey and other databases are not copied this way: export from the old provider and import with the
database's own tools.

## The figala.app address first, then the domain

The app runs on its Figala address (`<service>--<project>.figala.app`) while the old platform keeps serving the domain.
When everything works there, add the domain to the service and change the records as
[Custom domains](/docs/domains) describes. Until you do, nothing moves.

## Platforms that are shutting down

- **Val Town** stops running vals on 10 January 2027. A val moves to Figala as a small Deno or Node app, and its handler stays as it is:
  [Migrate from Val Town](migrate/val-town.md).
- **Deno Deploy** shuts down in April 2027. The app keeps `Deno.serve`; Deno KV moves to Postgres with a script:
  [Migrate from Deno Deploy](migrate/deno-deploy.md).

## Migration credit

It is for apps from any of the twelve sources above. Upload the last invoice of the old provider (PDF, at most 5 MB; for Coolify the invoice
of the server or of Coolify Cloud) on the Migration page, or with `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, owner or billing role). After a Figala admin approves it, you get two months of fees as
credit: on a monthly plan 100% off for two months, on a yearly plan two months' fees on the balance. It is once per
organization.

## With an agent

Give your agent the report and this page, for example: "Read figala.dev/docs/migrate and make the changes of the Figala
compatibility report in this repository; the report is `GET /v1/imports/<id>/report`." The dashboard has this sentence
ready to copy. The domain switch stays with you.
