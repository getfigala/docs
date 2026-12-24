---
description: Postgres, MariaDB en Valkey op Figala: een database aanmaken, de variabelen die de app krijgt, back-ups, herstel naar een tijdstip, tunnels, alleen-lezen query's en openbare toegang.
updated: 2026-12-24
source: databases.md
source_hash: 8aaa4fd5d23410f5
translation: machine
---
# Databases

Elke omgeving van een project kan één database hebben: **Postgres** (17 of 18, standaard is 18), **MariaDB** (12) of
**Valkey** (9). Postgres zit in elk abonnement; MariaDB en Valkey zitten in Pro, Studio en Agency ([prijzen](https://figala.dev/pricing.md)).
De database draait naast de app, in hetzelfde project, en de grootte ervan hoort bij het abonnement.

## Een database aanmaken

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Of in `figala.toml`, waarbij de database bij de volgende deployment wordt aangemaakt:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Met MCP: `add_database`, daarna `database_status` met `wait_seconds: 50` totdat de status `ready` is.

## De variabelen die de app krijgt

Wanneer een database wordt aangemaakt, krijgt de omgeving één variabele die ernaar verwijst, als ze die nog niet heeft:
`DATABASE_URL` (Postgres, MariaDB) of `REDIS_URL` (Valkey). Het is een verwijzing, `${{db.DATABASE_URL}}`, dus de waarde is
altijd de actuele. Naar de andere sleutels kun je op dezelfde manier verwijzen:

| Engine | Sleutels |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Het zijn allemaal [secrets](secrets.md): als je de variabelen opvraagt, worden hun waarden niet getoond, en geen enkele MCP-tool geeft ze terug. Het
adres ligt binnen het netwerk van het project; de verbinding is TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migraties

Zet het migratiecommando in `predeploy`. Het wordt één keer uitgevoerd voordat de nieuwe versie verkeer krijgt; als het mislukt, blijft de oude
versie draaien.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Back-ups en herstel

| Engine | Back-up | Herstel |
|---|---|---|
| Postgres | continu (de write-ahead log elke 60 seconden) en een dagelijkse basisback-up, in bestandsopslag in de EU; in het gratis abonnement een dagelijkse back-up die 3 dagen wordt bewaard | naar elke seconde binnen de periode van het abonnement (Pro 14 dagen, Business 30); in het gratis abonnement naar de laatste dagelijkse back-up |
| MariaDB | een dagelijkse dump | naar de laatste dump (hooguit één dag aan gegevens verloren) |
| Valkey | elk uur een snapshot | naar de laatste snapshot (hooguit één uur) |

Een herstel overschrijft nooit de draaiende database. Er wordt een nieuwe database naast gemaakt; je controleert die en wisselt haar daarna in:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Van previewdatabases wordt geen back-up gemaakt.

## Verbinding maken vanaf je computer

Je hebt geen openbare toegang nodig om de database te bereiken: de CLI opent een tunnel (een WebSocket naar het platform) naar een lokale
poort.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Query's

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

Een query is alleen-lezen, tenzij je `--write` meegeeft (admin, vraagt eerst om bevestiging). Een query geeft standaard 200 rijen terug, hooguit 5000
(`--limit`), en stopt na 15 seconden. Met MCP is het `query_database`, altijd alleen-lezen. Alleen voor Postgres.

## Alleen voor Postgres

- **Extensies** (`extensions` in `figala.toml`, of `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  selecteert de PostGIS-image en wordt daarom gekozen wanneer de database wordt aangemaakt.
- **Connection pooler:** `figala db pool on` zet PgBouncer (transactiemodus) ervoor; `DATABASE_URL` verwijst dan
  daarnaar, `DATABASE_URL_DIRECT` nog steeds naar de database. Voer daarna `figala redeploy` uit.
- **Openbare toegang:** `figala db public on --allow 203.0.113.0/24` opent `<db>--<project>.db.figala.app` voor de
  adressen die je opgeeft. Maak verbinding met volledige certificaatcontrole: `figala db ca` slaat de CA van de database op
  (`sslmode=verify-full`).
