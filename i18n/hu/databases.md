---
description: Postgres, MariaDB és Valkey a Figalán: adatbázis létrehozása, az alkalmazásnak átadott változók, mentések, időpontra visszaállítás, alagutak, csak olvasható lekérdezések és nyilvános elérés.
updated: 2026-12-24
source: databases.md
source_hash: 8aaa4fd5d23410f5
translation: machine
---
# Adatbázisok

Egy projekt minden környezetének egy adatbázisa lehet: **Postgres** (17 vagy 18, az alapértelmezett a 18), **MariaDB** (12) vagy
**Valkey** (9). A Postgres minden csomagban benne van; a MariaDB és a Valkey a Pro, a Studio és az Agency csomagban érhető el ([árak](https://figala.dev/pricing.md)).
Az adatbázis az alkalmazás mellett fut, ugyanabban a projektben, a méretét pedig a csomag határozza meg.

## Adatbázis létrehozása

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Vagy a `figala.toml` fájlban, ekkor a következő telepítéskor jön létre:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

MCP-vel: `add_database`, majd `database_status` a `wait_seconds: 50` paraméterrel, amíg az állapot `ready` nem lesz.

## Az alkalmazásnak átadott változók

Amikor létrejön egy adatbázis, a környezet kap egy rá mutató változót, ha még nincs ilyen változója:
`DATABASE_URL` (Postgres, MariaDB) vagy `REDIS_URL` (Valkey). Ez egy hivatkozás, `${{db.DATABASE_URL}}`, így az értéke
mindig az aktuális. A többi kulcsra ugyanígy hivatkozhatsz:

| Adatbázismotor | Kulcsok |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Mindegyik [titok](secrets.md): a változók listázása nem mutatja az értéküket, és egyetlen MCP-eszköz sem adja vissza őket. A
cím a projekt hálózatán belül van; a kapcsolat TLS-t használ.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrációk

A migrációs parancsot a `predeploy` kulcsban add meg. Egyszer fut le, mielőtt az új verzió forgalmat kap; ha hibával leáll, a régi
verzió fut tovább.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Mentések és visszaállítás

| Adatbázismotor | Mentés | Visszaállítás |
|---|---|---|
| Postgres | folyamatos (a write-ahead log 60 másodpercenként) és napi alapmentés, EU-s fájltárban; az ingyenes csomagban napi mentés, amely 3 napig marad meg | a csomag időablakán belül bármelyik másodpercre (Pro 14 nap, Business 30); az ingyenes csomagban az utolsó napi mentésre |
| MariaDB | napi dump | az utolsó dumpra (legfeljebb egynapi adat vész el) |
| Valkey | óránkénti pillanatkép | az utolsó pillanatképre (legfeljebb egyórányi adat vész el) |

A visszaállítás soha nem írja felül a futó adatbázist. Egy újat hoz létre mellette; ezt ellenőrzöd, majd becseréled a régi helyére:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Az előnézetek adatbázisairól nem készül mentés.

## Csatlakozás a saját gépedről

Az adatbázis eléréséhez nincs szükséged nyilvános elérésre: a CLI alagutat nyit (egy WebSocket-kapcsolatot a platformhoz) egy helyi
portra.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Lekérdezések

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

A lekérdezés csak olvasható, hacsak meg nem adod a `--write` kapcsolót (admin jog kell hozzá, és előbb rákérdez). Alapértelmezés szerint 200 sort ad vissza, legfeljebb 5000-et
(`--limit`), és 15 másodperc után leáll. MCP-vel ez a `query_database`, amely mindig csak olvasható. Csak Postgres esetén érhető el.

## Csak Postgres esetén

- **Bővítmények** (`extensions` a `figala.toml` fájlban, vagy `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. A `postgis`
  a PostGIS-lemezképet választja ki, ezért az adatbázis létrehozásakor kell kiválasztani.
- **Kapcsolatpooler:** a `figala db pool on` a PgBouncert (tranzakciós módban) teszi az adatbázis elé; a `DATABASE_URL` ezután
  erre mutat, a `DATABASE_URL_DIRECT` továbbra is az adatbázisra. Utána futtasd a `figala redeploy` parancsot.
- **Nyilvános elérés:** a `figala db public on --allow 203.0.113.0/24` megnyitja a `<db>--<project>.db.figala.app` címet az
  általad felsorolt címek számára. Teljes tanúsítvány-ellenőrzéssel csatlakozz: a `figala db ca` elmenti az adatbázis CA-ját
  (`sslmode=verify-full`).
