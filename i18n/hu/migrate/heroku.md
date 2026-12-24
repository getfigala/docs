---
description: Heroku-app átköltöztetése a Figalára lépésről lépésre: a Procfile mint figala.toml, a config varok, a Heroku Postgres sorszám-ellenőrzéssel, a Scheduler feladatai, a domain, és hogy mi működik másként.
nav: Herokuról
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Átköltözés a Herokuról

Egy Heroku-app változtatás nélkül költözik a Figalára: ugyanaz a kód, ugyanazokkal a parancsokkal indítva. A `Procfile` helyét a `figala.toml` veszi át, a
config varok két paranccsal átkerülnek, a Postgres-adatbázist pedig a Figala másolja át.

A régi app az utolsó lépésig kiszolgálja a felhasználóidat, így bármelyik ponton megállhatsz. Ezt az oldalt a Figala írta; amit
a Herokuról állít, azt a Heroku saját dokumentációjában olvastuk 2026. december 24-én ([források](#sources)).

## 1. Alakítsd át a Procfile-t figala.toml fájllá

| A Herokun | A Figalán |
|---|---|
| `web:` a `Procfile`-ban | egy szolgáltatás `primary = true` és `start` beállítással |
| `worker:` és más folyamattípusok | egy szolgáltatás `type = "worker"` beállítással (Pro csomagtól) |
| `release:` | `predeploy` a webszolgáltatáson: egyszer fut le az átváltás előtt, és ha hibára fut, a régi verzió marad |
| Heroku Scheduler | egy szolgáltatás `type = "cron"`, `schedule` (UTC) és `command` beállítással |
| Heroku Postgres | `[databases.db]` `engine = "postgres"` beállítással |
| Heroku Key-Value Store | `engine = "valkey"`, ha ez az egyetlen adatbázis, vagy egy Valkey-konténer a Postgres mellett |
| Buildpackek | a [Railpack](https://railpack.com) ismeri fel a lockfile alapján, vagy a saját `Dockerfile`-od |
| `heroku-postbuild` a `package.json`-ban | tedd át a parancsot a `build` scriptbe |
| Dyno mérete | a szolgáltatás `size` értéke; a csomag memóriáján a projekt szolgáltatásai osztoznak |

Ebből a `Procfile`-ból:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

ez a `figala.toml` lesz a repository gyökerében:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután `npx figala deploy`. Az app a Herokuhoz hasonlóan a `PORT` értékén figyel; kösd a `0.0.0.0` címre.

## 2. Vidd át a változókat

```bash
heroku config -a <app> -s > .env
```

Töröld a fájlból a `DATABASE_URL` és a `REDIS_URL` változót, valamint a többi kiegészítő címét: a Figalán ezek a projekt saját
erőforrásaiból jönnek. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. Ha a kód a `HEROKU_APP_NAME`, a `HEROKU_RELEASE_VERSION` vagy a `DYNO` változót olvassa, saját értéket kell megadnod. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres-adatbázist

A Heroku Postgres SSL-lel fogad kívülről érkező kapcsolatokat, kivéve a Private Space-ekben és a Shield csomagokon. Kérd le a címet:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

A Figala átmásolja helyetted az adatbázist, és minden táblában összeveti a sorok számát a két oldalon. A panelen ez a
**Migration** oldal; az API-val:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

Az `<id>` a kompatibilitási jelentés azonosítója ([így indíthatsz egyet](../migrate.md#the-compatibility-report)). A kapcsolati stringet
titkosítva tároljuk, és a másolás végén töröljük.

Kézzel, vagy Private Space-ből:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

A `figala db shell` a saját géped `psql` programját futtatja a Figala-adatbázison, egy alagúton keresztül; semmit sem kell megnyitni az
internet felé.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végleges másoláshoz tedd a régi appot csak olvasható vagy karbantartási módba,
vagy másolj egyszer teszteléshez, majd közvetlenül az átváltás előtt még egyszer, egy friss adatbázisba. Ha a régi adatbázis bővítményeket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

## 4. Ellenőrizd, majd állítsd át a domaint

Az app először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` előkészíti a tanúsítványt, mielőtt a forgalom átkerül ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál cseréld le a `….herokudns.com` címre mutató `CNAME` rekordot arra, amelyet a Figala kiír. Csupasz domainhez a Herokunak `ALIAS` vagy `ANAME`
rekord kell; hogy a Figalának mi kell, azt [a csupasz domain](../domains.md#the-apex-domain-examplecom) rész írja le.

Tartsd meg a régi appot néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Mi működik másként

- **Az ár projektenként rögzített.** A Pro havi €12 áfa nélkül, legfeljebb 3 szolgáltatással 1 GB memóriában, és az adatbázis is
  benne van. A [Figala és Heroku összehasonlítás](https://figala.dev/compare/heroku) három terhelést számol végig tételesen, azt is, ahol a Heroku olcsóbb.
- **Az ingyenes csomag** egy webszolgáltatást, egy időzített feladatot és egy Postgres-adatbázist futtat bankkártya nélkül; az app 15 perc
  kérés nélküli idő után elalszik.
- **A lemez:** a dyno fájlrendszere minden újraindításkor elvész. A Figalán egy szolgáltatásnak lehet tartós kötete (`volume`), a
  feltöltésekhez pedig ott a [fájltár](../storage.md).
- **Az e-mail** a platform része: az [app-levél](../email.md) kiváltja a tranzakciós levelekhez használt levelező kiegészítőt.
- **Egyetlen régió**, a németországi Nürnberg. A Herokun az Egyesült Államok és Európa közül választasz.
- **Nincs kiegészítő-piactér.** Ha egy szolgáltatást kiegészítőn keresztül használsz, az a saját címével és kulcsával továbbra is működik.
- A Heroku 2026-ban bejelentette, hogy új Enterprise Account szerződés csak korlátozott esetekben érhető el; a kártyával fizető
  ügyfeleknek nem jelentett be árváltozást.

## Két hónap jóváírás

Az utolsó Heroku-számláddal két hónapnyi Figala-díjat kapsz jóváírásként, szervezetenként egyszer: [így küldd
el](../migrate.md#migration-credit).

## AI-ügynökkel

Illeszd be ezt a Claude Code-ba, a Codexbe, a Cursorba vagy más ügynökbe, az app repositoryjában:

<!-- prompt -->

> Költöztesd át ezt az appot a Herokuról a Figalára. Előbb olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/heroku.md. Írd meg a
> figala.toml fájlt, telepítsd az appot, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Olvasva 2026. december 24-én:

- [A Heroku CLI parancsai](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Kapcsolódás a Heroku Postgreshez](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Heroku Postgres-adatbázisok importálása és exportálása](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [A Procfile](https://devcenter.heroku.com/articles/procfile)
- [Release fázis](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dynók: ideiglenes fájlrendszer](https://devcenter.heroku.com/articles/dynos)
- [Saját domainnevek](https://devcenter.heroku.com/articles/custom-domains)
- [Hírek a Herokuról](https://www.heroku.com/blog/an-update-on-heroku/)
