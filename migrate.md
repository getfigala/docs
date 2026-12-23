---
description: Move an app to Figala from Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt or Val Town: the compatibility report with the replacement for each finding, the variables, the Postgres database with a row-count check, the figala.app address and the domain switch.
updated: 2026-12-23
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
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Services and databases in [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Converted to `figala.toml` for you: [Deploy from a Docker Compose file](/docs/docker-compose) |
| `process.env.VERCEL_URL` and other platform variables | Your own variable, or the service address |

Start a report from a repository in your organization's GitHub installation (Figala only reads it):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Or send the files themselves (`files`: path → content, at most 300 files and 2 MB), for example from a local folder
that is not on GitHub. Read the report again any time with `GET /v1/imports/{id}/report`; the findings are in
`findings`, each with `id`, `rule`, `severity` (`warning` or `info`), `pattern`, `files` and `replacement` (in English;
the dashboard shows it in your language).

## Variables

Paste the `.env` of the old platform onto a service with `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Every value is stored as a secret. The old platform's own variables
are skipped: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV`, and
`FIGALA_*`. The response lists the keys, never the values. The next deployment starts with them.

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

MariaDB, Valkey and other databases are not copied this way: export from the old provider and import with the
database's own tools.

## The figala.app address first, then the domain

The app runs on its Figala address (`<service>--<project>.figala.app`) while the old platform keeps serving the domain.
When everything works there, add the domain to the service and change the records as
[Custom domains](/docs/domains) describes. Until you do, nothing moves.

## From Val Town

Val Town stops running vals on 10 January 2027; the code has been read-only since 10 December 2026
([announcement](https://blog.val.town/winding-down), 10 November 2026). A val moves to Figala as a small Deno or Node
app. The handler stays as it is; only the line that serves it is new.

**1. Get the code.** Clone each val with Val Town's `vt` CLI (`deno install -grAf jsr:@valtown/vt`, then `vt clone <val>`),
or use its GitHub sync. Imports from `https://esm.town/v/…` load from Val Town and stop working with it: copy those files
into the project.

**2. Serve the HTTP handler.** A val's HTTP file exports a function from `Request` to `Response` (a Hono app exports
`app.fetch`). Add `main.ts` next to it, and a `deno.json` with a start task:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

`npm:` and `jsr:` imports work as on Val Town. Deploy the folder with `figala deploy` (or the dashboard's upload); the
build recognises the `deno.json`. Val Town itself recommends Node for the long run, because Deno's own hosting is winding
down too: the same handler runs on Node with `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. What replaces Val Town's standard library:**

| On Val Town | On Figala |
|---|---|
| `std/sqlite` (libSQL) | a [Postgres database](/docs/databases), with the schema rewritten for Postgres (a SQLite dump does not load into Postgres as it is); or the `@libsql/client` package with a SQLite file on a [volume](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [file storage](/docs/storage) with any S3 client |
| `std/email` (sending) | [app email](/docs/email) over SMTP; receiving email at an address (`@valtown.email`) has no equivalent on Figala |
| Cron vals | a `cron` service in [`figala.toml`](/docs/figala-toml): the schedule is UTC, as on Val Town; call the handler from the command and keep `lastRunAt` yourself if the val used it |
| Environment variables | [variables](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` reads them |

**4. The address.** A `*.val.run` address cannot be pointed elsewhere any more (Val Town's redirects could be set until
10 December 2026). Webhooks and links that use it need the new address; a custom domain moves as
[Custom domains](/docs/domains) describes. On the free plan the app sleeps after 15 minutes without requests and wakes on
the next one.

## Migration credit

Upload the last invoice of the old provider (PDF, at most 5 MB) with `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, owner or billing role). After a Figala admin approves it, you get two months of fees as
credit: on a monthly plan 100% off for two months, on a yearly plan two months' fees on the balance. It is once per
organization.

## With an agent

Give your agent the report and this page, for example: "Read figala.dev/docs/migrate and make the changes of the Figala
compatibility report in this repository; the report is `GET /v1/imports/<id>/report`." The dashboard has this sentence
ready to copy. The domain switch stays with you.
