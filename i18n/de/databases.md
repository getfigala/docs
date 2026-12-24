---
description: Postgres, MariaDB und Valkey auf Figala: Datenbank erstellen, die Variablen für die App, Backups, Wiederherstellung zu einem Zeitpunkt, Tunnel, schreibgeschützte Abfragen und öffentlicher Zugriff.
updated: 2026-12-24
source: databases.md
source_hash: 8aaa4fd5d23410f5
translation: machine
---
# Datenbanken

Jede Umgebung eines Projekts kann eine Datenbank haben: **Postgres** (17 oder 18, Standard ist 18), **MariaDB** (12) oder
**Valkey** (9). Postgres ist in jedem Tarif enthalten; MariaDB und Valkey sind in Pro, Studio und Agency enthalten ([Preise](https://figala.dev/pricing.md)).
Die Datenbank läuft neben der App im selben Projekt, und ihre Größe ist durch den Tarif festgelegt.

## Eine Datenbank erstellen

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Oder in `figala.toml`, dann wird sie beim nächsten Deployment erstellt:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Mit MCP: `add_database`, danach `database_status` mit `wait_seconds: 50`, bis der Status `ready` ist.

## Die Variablen für die App

Wenn eine Datenbank erstellt wird, erhält die Umgebung eine Variable, die auf sie verweist, sofern sie noch keine hat:
`DATABASE_URL` (Postgres, MariaDB) oder `REDIS_URL` (Valkey). Sie ist eine Referenz, `${{db.DATABASE_URL}}`, daher ist der Wert
immer der aktuelle. Die anderen Schlüssel können auf dieselbe Weise referenziert werden:

| Engine | Schlüssel |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Alle diese Variablen sind [Secrets](secrets.md): Beim Auflisten der Variablen werden ihre Werte nicht angezeigt, und kein MCP-Tool gibt sie zurück. Die
Adresse liegt innerhalb des Projektnetzwerks; die Verbindung ist mit TLS verschlüsselt.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrationen

Tragen Sie den Migrationsbefehl in `predeploy` ein. Er wird einmal ausgeführt, bevor die neue Version Traffic erhält; schlägt er fehl, läuft die alte
Version weiter.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Backups und Wiederherstellung

| Engine | Backup | Wiederherstellung |
|---|---|---|
| Postgres | fortlaufend (das Write-Ahead-Log alle 60 Sekunden) und ein tägliches Basis-Backup, im Dateispeicher in der EU; im kostenlosen Tarif ein tägliches Backup, das 3 Tage aufbewahrt wird | auf jede beliebige Sekunde innerhalb des Zeitfensters des Tarifs (Pro 14 Tage, Business 30); im kostenlosen Tarif auf das letzte tägliche Backup |
| MariaDB | ein täglicher Dump | auf den letzten Dump (höchstens ein Tag Datenverlust) |
| Valkey | ein stündlicher Snapshot | auf den letzten Snapshot (höchstens eine Stunde) |

Eine Wiederherstellung überschreibt niemals die laufende Datenbank. Sie erstellt daneben eine neue; Sie prüfen diese und tauschen sie dann ein:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Für Preview-Datenbanken werden keine Backups erstellt.

## Verbindung von Ihrem Computer aus

Sie benötigen keinen öffentlichen Zugriff, um die Datenbank zu erreichen: Die CLI öffnet einen Tunnel (einen WebSocket zur Plattform) zu einem lokalen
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

Eine Abfrage ist schreibgeschützt, sofern Sie nicht `--write` angeben (Admin, fragt vorher nach). Sie gibt standardmäßig 200 Zeilen zurück, höchstens 5000
(`--limit`), und bricht nach 15 Sekunden ab. Mit MCP heißt sie `query_database` und ist immer schreibgeschützt. Nur für Postgres.

## Nur für Postgres

- **Erweiterungen** (`extensions` in `figala.toml` oder `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  wählt das PostGIS-Image aus und wird daher beim Erstellen der Datenbank festgelegt.
- **Connection-Pooler:** `figala db pool on` schaltet PgBouncer (Transaktionsmodus) vor die Datenbank; `DATABASE_URL` verweist dann auf
  PgBouncer, `DATABASE_URL_DIRECT` weiterhin auf die Datenbank. Führen Sie danach `figala redeploy` aus.
- **Öffentlicher Zugriff:** `figala db public on --allow 203.0.113.0/24` öffnet `<db>--<project>.db.figala.app` für die
  Adressen, die Sie angeben. Stellen Sie die Verbindung mit vollständiger Zertifikatsprüfung her: `figala db ca` speichert die CA der Datenbank
  (`sslmode=verify-full`).
