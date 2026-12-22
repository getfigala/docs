---
description: Postgres, MariaDB i Valkey w Figala: tworzenie bazy danych, zmienne, które dostaje aplikacja, kopie zapasowe, przywracanie do punktu w czasie, tunele, zapytania tylko do odczytu i dostęp publiczny.
updated: 2026-11-20
source: databases.md
source_hash: c0ec5bb47fce182e
translation: machine
---
# Bazy danych

Każde środowisko projektu może mieć jedną bazę danych: **Postgres** (17 lub 18, domyślnie 18), **MariaDB** (12) lub
**Valkey** (9). Postgres jest dostępny w każdym planie; MariaDB i Valkey w planach Pro, Studio i Agency ([cennik](https://figala.dev/pricing.md)).
Baza danych działa obok aplikacji, w tym samym projekcie, a jej rozmiar wynika z planu.

## Tworzenie bazy

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Albo w `figala.toml`, wtedy baza zostanie utworzona przy następnym wdrożeniu:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Przez MCP: `add_database`, a potem `database_status` z `wait_seconds: 50`, aż stan będzie `ready`.

## Zmienne, które dostaje aplikacja

Po utworzeniu bazy danych środowisko dostaje jedną zmienną, która na nią wskazuje, o ile jeszcze takiej nie ma:
`DATABASE_URL` (Postgres, MariaDB) lub `REDIS_URL` (Valkey). Jest to referencja, `${{db.DATABASE_URL}}`, więc wartość jest
zawsze aktualna. W ten sam sposób możesz odwołać się do pozostałych kluczy:

| Silnik | Klucze |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Wszystkie są sekretami: ich wartości nigdy nie są zwracane przez API, CLI ani narzędzie MCP. Adres znajduje się w sieci
projektu; połączenie używa TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migracje

Umieść polecenie migracji w `predeploy`. Uruchamia się ono raz, zanim nowa wersja zacznie otrzymywać ruch; jeśli się nie powiedzie, stara
wersja działa dalej.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Kopie zapasowe i przywracanie

| Silnik | Kopia zapasowa | Przywracanie |
|---|---|---|
| Postgres | ciągła (dziennik zapisu z wyprzedzeniem, write-ahead log, co 60 sekund) oraz codzienna kopia bazowa, w magazynie plików w UE; w planie darmowym codzienna kopia przechowywana 3 dni | do dowolnej sekundy w oknie planu (Pro 14 dni, Business 30); w planie darmowym do ostatniej codziennej kopii |
| MariaDB | codzienny zrzut | do ostatniego zrzutu (utrata danych z co najwyżej jednego dnia) |
| Valkey | cogodzinna migawka | do ostatniej migawki (co najwyżej jedna godzina) |

Przywracanie nigdy nie nadpisuje działającej bazy danych. Tworzy nową bazę obok niej; sprawdzasz ją, a potem podmieniasz:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Bazy danych podglądów nie mają kopii zapasowych.

## Łączenie z własnego komputera

Nie potrzebujesz dostępu publicznego, żeby dostać się do bazy danych: CLI otwiera tunel (WebSocket do platformy) do lokalnego
portu.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Zapytania

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

Zapytanie działa tylko do odczytu, chyba że przekażesz `--write` (tylko administrator, najpierw prosi o potwierdzenie). Domyślnie zwraca 200 wierszy, maksymalnie 5000
(`--limit`), i jest przerywane po 15 sekundach. W MCP służy do tego `query_database`, zawsze tylko do odczytu. Tylko Postgres.

## Tylko Postgres

- **Rozszerzenia** (`extensions` w `figala.toml` lub `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  wybiera obraz PostGIS, dlatego trzeba go wybrać przy tworzeniu bazy danych.
- **Pooler połączeń:** `figala db pool on` umieszcza przed bazą PgBouncer (tryb transakcyjny); `DATABASE_URL` wskazuje wtedy na
  niego, a `DATABASE_URL_DIRECT` nadal na bazę danych. Potem uruchom `figala redeploy`.
- **Dostęp publiczny:** `figala db public on --allow 203.0.113.0/24` otwiera `<db>--<project>.db.figala.app` dla
  podanych adresów. Łącz się z pełną weryfikacją certyfikatu: `figala db ca` zapisuje CA bazy danych
  (`sslmode=verify-full`).
