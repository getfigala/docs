---
description: Postgres, MariaDB und Valkey auf Figala: eine Datenbank anlegen, die Variablen, die die App erhält, Backups, Wiederherstellung zu einem Zeitpunkt, Tunnel, reine Leseabfragen und öffentlicher Zugriff.
updated: 2026-11-20
source: databases.md
source_hash: c0ec5bb47fce182e
translation: machine
---
# Datenbanken

Jede Umgebung eines Projekts kann eine Datenbank haben: **Postgres** (17 oder 18, Standard ist 18), **MariaDB** (12) oder
**Valkey** (9). Postgres ist in jedem Tarif enthalten, MariaDB und Valkey in Pro, Studio und Agency ([Preise](https://figala.dev/pricing.md)).
Die Datenbank läuft neben der App im selben Projekt, und ihre Größe ergibt sich aus dem Tarif.

## Datenbank anlegen

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Oder in `figala.toml`, dann wird sie beim nächsten Deployment angelegt:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Mit MCP: `add_database`, dann `database_status` mit `wait_seconds: 50`, bis sie `ready` ist.

## Die Variablen, die die App erhält

Wenn eine Datenbank angelegt wird, erhält die Umgebung eine Variable, die auf sie verweist, sofern sie noch keine hat:
`DATABASE_URL` (Postgres, MariaDB) oder `REDIS_URL` (Valkey). Sie ist eine Referenz, `${{db.DATABASE_URL}}`, daher ist der Wert
immer aktuell. Die anderen Schlüssel lassen sich auf dieselbe Weise referenzieren:

| Engine | Schlüssel |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Alle sind Secrets: Die API, die CLI und MCP-Tools geben ihre Werte nie zurück. Die Adresse liegt im
Netzwerk des Projekts, die Verbindung nutzt TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrationen

Tragen Sie den Migrationsbefehl in `predeploy` ein. Er läuft einmal, bevor die neue Version Traffic erhält; schlägt er fehl, läuft die alte
Version weiter.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Backups und Wiederherstellung

| Engine | Backup | Wiederherstellung |
|---|---|---|
| Postgres | kontinuierlich (das Write-Ahead-Log alle 60 Sekunden) und ein tägliches Basis-Backup, im Dateispeicher in der EU; im kostenlosen Tarif ein tägliches Backup, das 3 Tage aufbewahrt wird | auf jede beliebige Sekunde innerhalb des Zeitfensters des Tarifs (Pro 14 Tage, Business 30); im kostenlosen Tarif auf das letzte tägliche Backup |
| MariaDB | ein täglicher Dump | auf den letzten Dump (höchstens ein Tag an Daten geht verloren) |
| Valkey | ein stündlicher Snapshot | auf den letzten Snapshot (höchstens eine Stunde) |

Eine Wiederherstellung überschreibt nie die laufende Datenbank. Sie legt daneben eine neue an; Sie prüfen diese und tauschen sie dann ein:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Datenbanken von Previews werden nicht gesichert.

## Von Ihrem Computer aus verbinden

Sie brauchen keinen öffentlichen Zugriff, um die Datenbank zu erreichen: Die CLI öffnet einen Tunnel (einen WebSocket zur Plattform) auf einen lokalen
Port.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Abfragen

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

Eine Abfrage liest nur, sofern Sie nicht `--write` angeben (Admin-Rechte, fragt vorher nach). Sie liefert standardmäßig 200 Zeilen, höchstens 5000
(`--limit`), und bricht nach 15 Sekunden ab. Mit MCP heißt sie `query_database` und liest immer nur. Nur für Postgres.

## Nur Postgres

- **Erweiterungen** (`extensions` in `figala.toml` oder `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  wählt das PostGIS-Image aus, deshalb wird diese Erweiterung beim Anlegen der Datenbank festgelegt.
- **Connection-Pooler:** `figala db pool on` schaltet PgBouncer (Transaktionsmodus) davor; `DATABASE_URL` zeigt dann auf
  PgBouncer, `DATABASE_URL_DIRECT` weiterhin auf die Datenbank. Führen Sie danach `figala redeploy` aus.
- **Öffentlicher Zugriff:** `figala db public on --allow 203.0.113.0/24` öffnet `<db>--<project>.db.figala.app` für die
  angegebenen Adressen. Verbinden Sie sich mit vollständiger Zertifikatsprüfung: `figala db ca` speichert die CA der Datenbank
  (`sslmode=verify-full`).
