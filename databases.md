---
description: Postgres, MariaDB and Valkey on Figala: creating a database, the variables the app gets, backups, point-in-time restore, tunnels, read-only queries and public access.
updated: 2026-12-27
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
address is inside the project's network; the connection is TLS.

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
