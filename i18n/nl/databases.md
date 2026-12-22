---
description: "Postgres, MariaDB en Valkey op Figala: een database aanmaken, de variabelen die de app krijgt, backups, herstel naar een tijdstip, tunnels, alleen-lezen queries en publieke toegang."
updated: 2026-11-20
source: databases.md
source_hash: c0ec5bb47fce182e
translation: machine
---
# Databases

Elke omgeving van een project kan één database hebben: **Postgres** (17 of 18, de standaard is 18), **MariaDB** (12) of
**Valkey** (9). Postgres zit in elk abonnement; MariaDB en Valkey zitten in Pro, Studio en Agency ([prijzen](https://figala.dev/pricing.md)).
De database draait naast de app, in hetzelfde project, en de grootte ervan hoort bij het abonnement.

## Een database aanmaken

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Of in `figala.toml`, waarna de database bij de volgende deployment wordt aangemaakt:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Met MCP: `add_database`, daarna `database_status` met `wait_seconds: 50` tot de database `ready` is.

## De variabelen die de app krijgt

Als er een database wordt aangemaakt, krijgt de omgeving één variabele die ernaar verwijst, als ze die nog niet heeft:
`DATABASE_URL` (Postgres, MariaDB) of `REDIS_URL` (Valkey). Het is een verwijzing, `${{db.DATABASE_URL}}`, dus de waarde is
altijd de actuele. Naar de andere sleutels kun je op dezelfde manier verwijzen:

| Engine | Sleutels |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Het zijn allemaal secrets: hun waarden komen nooit terug uit de API, de CLI of een MCP-tool. Het adres ligt binnen het
netwerk van het project; de verbinding loopt via TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migraties

Zet het migratiecommando in `predeploy`. Het draait één keer voordat de nieuwe versie verkeer krijgt; als het mislukt, blijft de oude
versie draaien.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Backups en herstel

| Engine | Backup | Herstel |
|---|---|---|
| Postgres | doorlopend (de write-ahead log elke 60 seconden) en een dagelijkse basisbackup, in EU-bestandsopslag; op het gratis abonnement een dagelijkse backup die 3 dagen wordt bewaard | naar elke seconde binnen het venster van het abonnement (Pro 14 dagen, Business 30); op het gratis abonnement naar de laatste dagelijkse backup |
| MariaDB | een dagelijkse dump | naar de laatste dump (hoogstens één dag aan data kwijt) |
| Valkey | een snapshot per uur | naar de laatste snapshot (hoogstens één uur) |

Een herstel overschrijft nooit de draaiende database. Het maakt er een nieuwe naast aan; die controleer je, en daarna wissel je hem in:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Van preview-databases worden geen backups gemaakt.

## Verbinden vanaf je computer

Je hebt geen publieke toegang nodig om de database te bereiken: de CLI opent een tunnel (een WebSocket naar het platform) naar een lokale
poort.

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

Een query is alleen-lezen, tenzij je `--write` meegeeft (admin, vraagt eerst om bevestiging). Standaard geeft hij 200 rijen terug, hoogstens 5000
(`--limit`), en hij stopt na 15 seconden. Met MCP is het `query_database`, altijd alleen-lezen. Alleen Postgres.

## Alleen Postgres

- **Extensies** (`extensions` in `figala.toml`, of `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  selecteert het PostGIS-image, dus die extensie kies je al bij het aanmaken van de database.
- **Connection pooler:** `figala db pool on` zet PgBouncer (transactiemodus) ervoor; `DATABASE_URL` wijst dan naar
  PgBouncer, `DATABASE_URL_DIRECT` nog steeds naar de database. Voer daarna `figala redeploy` uit.
- **Publieke toegang:** `figala db public on --allow 203.0.113.0/24` stelt `<db>--<project>.db.figala.app` open voor de
  adressen die je opgeeft. Maak verbinding met volledige certificaatcontrole: `figala db ca` slaat de CA van de database op
  (`sslmode=verify-full`).
