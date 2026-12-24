---
description: Postgres, MariaDB și Valkey pe Figala: crearea unei baze de date, variabilele pe care le primește aplicația, backupuri, restaurare la un moment dat, tuneluri, interogări doar în citire și acces public.
updated: 2026-12-24
source: databases.md
source_hash: 8aaa4fd5d23410f5
translation: machine
---
# Baze de date

Fiecare mediu al unui proiect poate avea o singură bază de date: **Postgres** (17 sau 18, implicit 18), **MariaDB** (12) sau
**Valkey** (9). Postgres este inclus în toate planurile; MariaDB și Valkey sunt incluse în Pro, Studio și Agency ([prețuri](https://figala.dev/pricing.md)).
Baza de date rulează lângă aplicație, în același proiect, iar dimensiunea ei este cea prevăzută în plan.

## Crearea unei baze de date

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Sau în `figala.toml`, caz în care este creată la următoarea implementare (deployment):

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Prin MCP: `add_database`, apoi `database_status` cu `wait_seconds: 50` până când starea este `ready`.

## Variabilele pe care le primește aplicația

Când se creează o bază de date, mediul primește o variabilă care indică spre aceasta, dacă nu are deja una:
`DATABASE_URL` (Postgres, MariaDB) sau `REDIS_URL` (Valkey). Este o referință, `${{db.DATABASE_URL}}`, astfel încât valoarea este
întotdeauna cea actuală. Celelalte chei pot fi referite în același mod:

| Motor | Chei |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Toate sunt [secrete](secrets.md): listarea variabilelor nu le afișează valorile și niciun instrument MCP nu le returnează. Adresa
se află în interiorul rețelei proiectului; conexiunea folosește TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrări

Puneți comanda de migrare în `predeploy`. Aceasta rulează o singură dată, înainte ca noua versiune să primească trafic; dacă eșuează, versiunea
veche continuă să ruleze.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Backup și restaurare

| Motor | Backup | Restaurare |
|---|---|---|
| Postgres | continuu (jurnalul write-ahead la fiecare 60 de secunde) și un backup de bază zilnic, în stocarea de fișiere din UE; în planul gratuit, un backup zilnic păstrat 3 zile | la orice secundă din intervalul prevăzut în plan (Pro 14 zile, Business 30); în planul gratuit, la ultimul backup zilnic |
| MariaDB | un dump zilnic | la ultimul dump (se pierd datele din cel mult o zi) |
| Valkey | un snapshot la fiecare oră | la ultimul snapshot (cel mult o oră) |

O restaurare nu suprascrie niciodată baza de date care rulează. Creează una nouă lângă aceasta; dumneavoastră o verificați, apoi o puneți în locul celei vechi:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Pentru bazele de date din previzualizări nu se fac backupuri.

## Conectarea de pe calculatorul dumneavoastră

Nu aveți nevoie de acces public pentru a ajunge la baza de date: CLI deschide un tunel (un WebSocket către platformă) spre un port
local.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Interogări

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

O interogare este doar în citire, cu excepția cazului în care transmiteți `--write` (administrator, cere mai întâi confirmarea). Returnează implicit 200 de rânduri, cel mult 5000
(`--limit`), și se oprește după 15 secunde. Prin MCP, instrumentul este `query_database`, întotdeauna doar în citire. Numai pentru Postgres.

## Numai pentru Postgres

- **Extensii** (`extensions` în `figala.toml` sau `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  selectează imaginea PostGIS, așa că se alege la crearea bazei de date.
- **Pooler de conexiuni:** `figala db pool on` pune PgBouncer (în modul tranzacție) în fața bazei de date; `DATABASE_URL` indică apoi spre
  acesta, iar `DATABASE_URL_DIRECT` indică în continuare spre baza de date. Rulați apoi `figala redeploy`.
- **Acces public:** `figala db public on --allow 203.0.113.0/24` deschide `<db>--<project>.db.figala.app` pentru
  adresele pe care le specificați. Conectați-vă cu verificarea completă a certificatului: `figala db ca` salvează CA-ul bazei de date
  (`sslmode=verify-full`).
