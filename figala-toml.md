---
description: The figala.toml reference: services, databases, buckets, app email and previews, generated from the JSON Schema.
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# figala.toml reference

`figala.toml` in the repository root (or in the folder you deploy) describes the project as code: its services,
databases, file storage, app email and previews. It is optional: without it Figala detects one web service,
and at the first deployment the [database and the migration](databases.md#migrations) its code asks for. The
JSON Schema is at `https://figala.dev/schema/figala.json`; with the first line below, editors with a TOML language
server (Taplo, Even Better TOML) complete and check the keys. Check a file without deploying with `validate_config`
(MCP) or `figala deploy`, which stops with every error at once, with the key path, line and column.

```toml
"$schema" = "https://figala.dev/schema/figala.json"

project = "shop"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Secrets never go into this file: set them with `figala env set` or `set_env`. A `${{name.KEY}}` reference points at
a value of another resource of the project (a database's `DATABASE_URL`, a bucket's keys, a generated secret).

## Top-level keys

| Key | Type | Description |
|---|---|---|
| `$schema` | string | the schema address, for the editor |
| `project` | string | the project slug; a warning if it differs from the project it is applied to |
| `services` | table | the services, one table each: [services.<name>] |
| `databases` | table | the database of each environment (one, with the plan): [databases.<name>] |
| `buckets` | table | file storage: at most 5 EU R2 buckets per project; the S3_* variables through the ${{<name>.S3_BUCKET}} reference |
| `mail` | table | app email: transactional email from your own domain; no mailboxes or forwarding |
| `previews` | table | pull request previews |

## [services.\<name\>]

One table per service; the name is 1-20 characters `[a-z0-9-]`, starts with a letter, and has no `--`.

| Key | Type | Description |
|---|---|---|
| `type` | `web`, `worker`, `cron`, `static`, `image` | web \| worker \| cron \| static \| image; cannot be changed for an existing service. Default: `"web"`. |
| `image` | string | a ready image from a public registry, with an exact tag ("docker.io/n8nio/n8n:2.47.7"); the service is deployed from it without a build (web, worker, cron, image) (at most 512 characters) |
| `primary` | boolean | this gets the <project>.figala.app address (one per project; if no service is marked, the first web, static or image service gets it) |
| `root` | string | monorepo: the root directory of the service in the repository |
| `watch` | list of string | only changes matching these start a build (globs relative to the repository root) |
| `build` | string | build command; optional: Railpack detects it |
| `start` | string | start command; optional: the detected one or the image's own |
| `command` | string | cron: the command to run (instead of start) |
| `dockerfile` | string | path of the Dockerfile in the repository; without it, a file named Dockerfile in the root directory of the service is used, unless build is set |
| `port` | integer | the port the app listens on, also given to it as PORT; without it, the port the image exposes (EXPOSE in the Dockerfile or in its base image) or 3000, and then the port the app's log names (1-65535) |
| `health` | string | health check path (starts with /), requested with the figala.app address of the service as the host name; without it, a TCP check on the port |
| `predeploy` | string | pre-deploy command (migration): runs once before the switch; on failure the old version stays |
| `size` | `256mb`, `512mb`, `1gb`, `2gb`, `4gb` | memory; the apps of the project together within the plan limit |
| `replicas` | integer | instances (0 stops the service); without it, one; more instances share the memory and CPU of the plan and run on separate machines (0-10) |
| `schedule` | string | cron: schedule (UTC, five fields) |
| `domains` | list of string or table | custom domains: the hostname, or a table with the apex domain mode |
| `volume` | table | persistent volume: { path = "/data", size = "1gb" }; on web, worker and image types, one instance, replaced with a stop |
| `env` | table | non-secret values and references (${{db.DATABASE_URL}}); never secrets |

### services.\<name\>.volume

| Key | Type | Description |
|---|---|---|
| `path` (required) | string |  |
| `size` (required) | string or integer |  |

### services.\<name\>.env.\<KEY\>

A value is a string, or one of these tables:

| Key | Type | Description |
|---|---|---|
| `value` (required) | string | (at most 32768 characters) |
| `build` | boolean | build-time as well (NEXT_PUBLIC_, VITE_ and similar are by default) |

| Key | Type | Description |
|---|---|---|
| `generate` (required) | `"secret"` | a random secret (64 hex characters), generated on the first apply and kept afterwards |

## [databases.\<name\>]

the database of each environment (one, with the plan): [databases.<name>]

| Key | Type | Description |
|---|---|---|
| `engine` | `postgres`, `mariadb`, `valkey` | Default: `"postgres"`. |
| `version` | string or integer | postgres: 17 or 18 (default 18); mariadb: 12; valkey: 9 |
| `extensions` | list of string | postgres only; "postgis" selects the PostGIS image |
| `pool` | boolean | postgres only: a PgBouncer connection pooler in transaction mode in front of the database |

## [buckets.\<name\>]

file storage: at most 5 EU R2 buckets per project; the S3_* variables through the ${{<name>.S3_BUCKET}} reference

| Key | Type | Description |
|---|---|---|
| `public` | boolean | public read at <name>--<project>--files.figala.app |

## [mail]

app email: transactional email from your own domain; no mailboxes or forwarding

| Key | Type | Description |
|---|---|---|
| `smtp` | boolean | app email: services get SMTP_URL (${{mail.SMTP_URL}}, smtp.figala.app:465) |
| `domains` | list of string | sending domains (the root, for example "bolt.hu"); the dashboard gives the three CNAMEs; until one is active, mail goes from <name>@apps.figala.app (50 a day, 200 a month) |

## [previews]

pull request previews

| Key | Type | Description |
|---|---|---|
| `enabled` | boolean | a preview environment for every pull request of the connected repository (Pro and above; on by default) |
| `database` | `empty`, `seed`, `copy` | the preview database (now: empty) |
| `seed` | string | seed data for the preview database (not available yet) |
| `protection` | `none`, `password`, `figala-login` | who can open a new preview (default none); give the password in the dashboard or through the API, never in the file |
