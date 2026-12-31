---
description: Postgres, MariaDB and Valkey on Figala: creating a database, the variables the app gets, backups, point-in-time restore, tunnels, read-only queries, sharing with another project and public access.
updated: 2026-12-29
---

# Databases

Each environment of a project can have one database: **Postgres** (17 or 18, the default is 18), **MariaDB** (12) or
**Valkey** (9). Postgres is in every plan; MariaDB and Valkey are in Pro and Business ([pricing](https://figala.dev/pricing.md)).
The database runs next to the app, in the same project, and its size comes with the plan.

## Create one

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Or in `figala.toml`, where it is created on the next deploy:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

With MCP: `add_database`, then `database_status` with `wait_seconds: 50` until it is `ready`.

## The variables the app gets

When a database is created, the environment gets one variable that points at it, if it does not have one yet:
`DATABASE_URL` (Postgres, MariaDB) or `REDIS_URL` (Valkey). It is a reference, `${{db.DATABASE_URL}}`, so the value is
always the current one. The other keys can be referenced the same way:

| Engine | Keys |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

All of them are [secrets](secrets.md): listing the variables does not show their values, and no MCP tool returns them. The
address is inside the project's network, and the traffic between our machines is encrypted (WireGuard). The database speaks TLS too: `psql`,
Python, PHP, Ruby and Go clients built on libpq or `pgx` use it on their own, while `pg` and `postgres` in Node.js connect without TLS unless
you ask for it. To add it there, pass `ssl: { rejectUnauthorized: false }`: the certificate is signed by the database's own authority.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrations

Put the migration command into `predeploy`. It runs once before the new version gets traffic; if it fails, the old
version keeps running.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

**Without a `figala.toml`** Figala reads the code at the first deployment, of a folder and of a GitHub repository. If the app uses
a Postgres driver, it gets a database and `DATABASE_URL`. If the code has a migration (a `db:migrate` script, Prisma, Drizzle,
Django, Alembic, Rails, or the release command of another platform), that becomes the pre-deploy command, unless the app
migrates at its start. The dashboard shows both before you deploy. With your own `Dockerfile` the command is only set when the
image contains what it needs; otherwise Figala names it, and you decide.

To set or change the command later:

```bash
figala redeploy --predeploy "npm run db:migrate"    # saves it, runs it, then switches; none takes it away
```

In the dashboard it is in the service's settings, and an agent passes `predeploy` to the `deploy` tool. With a `figala.toml`,
write it into the file: every push applies the file.

An app that is live and answers 500 with `relation "…" does not exist` in its log has a database without its tables: its
migration did not run.

**Several services from one repository.** The migration of a push runs once, and the other services of the same commit (a
worker, a cron job) wait for it: the new code never runs against the old tables. If the migration fails, all of them stay on the
previous version, and they follow by themselves once it has run. `figala deploy` does the same for the services of a folder's
`figala.toml`. A worker or a cron job with the same code and build settings as the web service is not built again: it uses the
same image.

## Backups and restore

| Engine | Backup | Restore |
|---|---|---|
| Postgres | continuous (the write-ahead log every 60 seconds) and a daily base backup, in EU file storage; on the free plan a daily backup kept 3 days | to any minute within the plan's window (14 days on Pro and Business); on the free plan to the last daily backup |
| MariaDB | a daily dump | to the last dump (at most one day of data lost) |
| Valkey | an hourly snapshot | to the last snapshot (at most one hour) |

A restore never overwrites the running database. It creates a new one next to it; you look at it, then swap it in:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db query "select count(*) from users" --restore <restore id>    # look at the copy, read only
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
figala db cancel <restore id>                  # or drop the copy; the running database does not change
```

The swap keeps the address. The services that connect to the database restart by themselves, one instance after another, so
their new connections go to the restored copy; the old database is removed after they moved over. You do not have to
restart or redeploy anything.

Rows written to the old database after the restored time are not in the copy. The backups of the old database are kept
after the swap, so within the plan's window you can still go back to any minute before it.

Preview databases are not backed up.

## Connect from your computer

You do not need public access to reach the database: the CLI opens a tunnel (a WebSocket to the platform) to a local
port.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Queries

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

A query is read-only unless you pass `--write` (admin, asks first). It returns 200 rows by default, at most 5000
(`--limit`), and stops after 15 seconds. With MCP it is `query_database`, always read-only. Postgres only.

## A database outside Figala

An app can use a database that runs somewhere else. The rules of [outgoing connections](limits.md#the-sandbox) apply:

- **Free plan and before sign-in:** ports 80 and 443 are open to the internet, so a connection to 5432, 3306, 6379 or 27017
  times out. A driver that works over HTTPS connects; on the Pro plan the database ports are open.
- **IPv4 only.** A host name with only an IPv6 address is unreachable. For Supabase, use the connection pooler address.
- **No fixed outgoing address**, so the database cannot allow the app by its address.

A build opens ports 80 and 443 only, on every plan. Run migrations in the [pre-deploy command](#migrations).

## Share with another project

A reporting tool or a second app often needs the data of another project. On a paid plan, a project can read the Postgres
database of another project of the same organization, at no extra cost. Both projects are on Pro or Business, and an owner or
an admin turns it on:

- in the dashboard: the database, **Connect**, **Share with another project**;
- with MCP: `manage_project` with the action `share_database`, `shared_databases` or `unshare_database`;
- with the CLI (0.4.2 or newer), here with `shop` as the project that has the database and `reports` as the one that reads it:

```bash
figala db share --with reports --project shop      # ready in about a minute
figala redeploy --project reports                  # its apps get SHOP_DATABASE_URL
figala db shares --project shop                    # who reads it
figala db unshare --with reports --project shop    # asks first
```

`reports` gets one variable in production, named after the project that shares: `SHOP_DATABASE_URL`. `--name` gives another
name. The parts can be referenced too, as `${{shop.PGHOST}}`, `${{shop.PGUSER}}` and so on.

A tool that asks for the database in a form of its own, such as Metabase, needs the login itself: in the dashboard, **Show the login**
next to `reports` gives the host, the user and the password. The address answers only inside `reports`.

What to know before you share:

- **It reads everything.** The login sees every table of the database, today's and tomorrow's. There is no choice by table.
- **It cannot write**, create or drop anything, with two exceptions: it can make temporary tables, and it can call your
  functions. A function declared `SECURITY DEFINER` runs with the owner's rights, so one that writes would write. Close such a
  function with `revoke execute on function <name> from public`.
- **5 connections per project that reads, 3 projects per database.** Set the pool of your tool to 5 or less.
- **It is the same database.** A heavy query from `reports` slows `shop` down, and a long read can hold up a migration of `shop`.
- **Stopping** closes the access within a minute. A query that is already running is cut about two minutes later.
- It ends by itself when either project or the database is deleted, a project moves to another organization, or to the free
  plan. A [restore](#backups-and-restore) keeps the shares you have now, and does not bring back one you stopped.

Preview databases cannot be shared. The connection stays inside the cluster, encrypted between machines.

## Postgres only

- **Extensions** (`extensions` in `figala.toml`, or `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  selects the PostGIS image, so it is chosen when the database is created.
- **Connection pooler:** `figala db pool on` puts PgBouncer (transaction mode) in front; `DATABASE_URL` then points at
  it, `DATABASE_URL_DIRECT` still at the database. Run `figala redeploy` after.
- **Public access:** `figala db public on --allow 203.0.113.0/24` opens `<db>--<project>.db.figala.app` to the
  addresses you list. Connect with full certificate checks: `figala db ca` saves the database's CA
  (`sslmode=verify-full`).
  The address is for programs outside Figala: an app on Figala cannot use it. To read a database from another project,
  [share it](#share-with-another-project).
