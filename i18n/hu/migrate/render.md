---
description: Render-alkalmazás átköltöztetése a Figalára: a render.yaml figala.toml fájlként, környezeti változók, Render Postgres sorszám-ellenőrzéssel, időzített feladatok, lemezek, a domain, és ami eltér.
nav: Renderről
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Költözés a Renderről

A Render és a Figala ugyanúgy ír le egy alkalmazást: webes szolgáltatások, háttérfolyamatok (workerek), időzített feladatok és egy Postgres adatbázis,
build paranccsal, indítóparanccsal és telepítés előtti paranccsal. A `render.yaml` nagy része sorról sorra átvihető.

A régi alkalmazás az utolsó lépésig kiszolgálja a felhasználóidat, így bármikor megállhatsz. Ezt az oldalt a Figala írta; amit
a Renderről állít, azt a Render saját dokumentációjában olvastuk 2026. december 24-én ([források](#sources)).

## 1. Alakítsd át a render.yaml fájlt figala.toml fájllá

| A `render.yaml` fájlban | A `figala.toml` fájlban |
|---|---|
| `type: web` | egy szolgáltatás `primary = true` beállítással |
| `type: worker` | `type = "worker"` (a Pro csomagtól felfelé) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) és `command` |
| `type: pserv` (privát szolgáltatás) | `type = "worker"`, megadott `port` értékkel: a többi szolgáltatás eléri, az internet nem |
| statikus webhely | `type = "static"` |
| `buildCommand` | `build`, csak akkor, ha a felismert parancs nem megfelelő |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk`, benne `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]`, benne `engine = "postgres"` |
| `fromDatabase` | a `${{db.DATABASE_URL}}` hivatkozás |
| `envVars`, `sync: false` beállítással | `figala env set KEY=value` |
| `autoscaling` | nem érhető el: a `replicas` rögzített szám, 0 és 10 között |

Egy teljes példa:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután futtasd: `npx figala deploy`. A Render a 10000-es portot várja, hacsak mást nem adsz meg; a Figala beállítja a `PORT` változót, ezért rögzített
szám helyett azt olvasd ki, és a `0.0.0.0` címen figyelj.

## 2. Vidd át a változókat

A Render dokumentációja a `.env` fájl importálását írja le, exportot nem: másold át az értékeket a szolgáltatás **Environment** oldaláról egy
`.env` fájlba. Az adatbázis címét hagyd ki: a Figalán az a projekt saját adatbázisából jön. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. Ha a kód a `RENDER_EXTERNAL_URL`, a `RENDER_EXTERNAL_HOSTNAME` vagy a `RENDER_GIT_COMMIT` változót olvassa, ahhoz saját értéket kell megadnod. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres adatbázist

A **külső URL** az adatbázis Info oldalán található. A Render alapértelmezés szerint fogad külső kapcsolatokat, SSL nélkül viszont elutasítja őket, ezért hagyd a végén az
`sslmode=require` részt; ha korlátoztad a címeket, a másolás idejére engedélyezd a hozzáférést.

A Figala átmásolja helyetted az adatbázist, és minden táblánál összeveti a sorok számát a két oldalon. A panelen ez a
**Költöztetés** oldal; az API-val:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

Az `<id>` a kompatibilitási jelentés azonosítója ([így indíthatsz egyet](../migrate.md#the-compatibility-report)). A kapcsolati karakterlánc
titkosítva tárolódik, és a másolás végén törlődik.

Kézzel:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

A `figala db shell` a saját gépeden lévő `psql` programot futtatja a Figala-adatbázison egy alagúton keresztül; semmit sem kell megnyitni az
internet felé.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végső másolás idejére állítsd a régi alkalmazást csak olvasható vagy karbantartási
módba, vagy másolj egyszer a teszteléshez, majd közvetlenül az átállás előtt újra, egy friss adatbázisba. Ha a régi adatbázis kiterjesztéseket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

Az ingyenes Render Postgres adatbázis a létrehozása után 30 nappal lejár: még előtte másold át. A Figala ingyenes adatbázisának nincs ilyen
határideje.

## 4. Ellenőrizd, majd állítsd át a domaint

Az alkalmazás először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` előkészíti a tanúsítványt, mielőtt a forgalom átkerül ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál cseréld le a `….onrender.com` címre mutató `CNAME` rekordot arra, amelyet a Figala kiír. Csupasz domainnél töröld a
`216.24.57.1` értékű `A` rekordot, és kövesd [a csupasz domain](../domains.md#the-apex-domain-examplecom) leírását.

A régi alkalmazást tartsd meg még néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Mi a különbség

- **Az ár projektenként értendő, nem szolgáltatásonként.** A Pro havi €12 áfa nélkül, legfeljebb 3 szolgáltatásra 1 GB memóriában,
  az adatbázissal együtt. A Renderen a példányok, az adatbázis és a csomag keretén felüli forgalom külön tétel.
  A [Figala és a Render összehasonlítása](https://figala.dev/compare/render) három terhelést számol végig tételesen, ott is, ahol a Render olcsóbb.
- **A forgalomért nem számítunk fel díjat.** A Render Hobby munkaterülete 5 GB-ot tartalmaz, az efölötti forgalom ára GB-onként $0.15.
- **Az ingyenes csomag** egy webes szolgáltatást, egy időzített feladatot és egy Postgres adatbázist futtat bankkártya nélkül; az alkalmazás 15 perc
  kérés nélküli idő után elalszik, ahogy az ingyenes Render webes szolgáltatás is.
- **Nincs automatikus skálázás**, és **egy régió** van: Nürnberg, Németország. A Rendernek az Egyesült Államokban és Ázsiában is vannak régiói.
- **Az e-mail** a platform része: [app-levél](../email.md) SMTP-n keresztül, nyitott portokon.

## Két hónap jóváírás

Az utolsó Render-számláddal két hónapnyi Figala-díjat kapsz jóváírásként, szervezetenként egyszer: [így küldd
el](../migrate.md#migration-credit).

## AI-ügynökkel

Illeszd be ezt a Claude Code, a Codex, a Cursor vagy más ügynök felületére, az alkalmazás repositoryjában:

<!-- prompt -->

> Költöztesd át ezt az alkalmazást a Renderről a Figalára. Előbb olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/render.md. Írd
> meg a figala.toml fájlt, telepítsd az alkalmazást, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Az olvasás dátuma 2026. december 24.:

- [Blueprint-specifikáció](https://render.com/docs/blueprint-spec)
- [Környezeti változók](https://render.com/docs/configure-environment-variables)
- [Csatlakozás a Render Postgreshez](https://render.com/docs/postgresql-creating-connecting)
- [A Render Postgres biztonsági mentései](https://render.com/docs/postgresql-backups)
- [Webes szolgáltatások: a port](https://render.com/docs/web-services)
- [Ingyenes példányok](https://render.com/docs/free)
- [Saját domainek](https://render.com/docs/custom-domains)
- [Új munkaterület-csomagok](https://render.com/blog/better-pricing-for-fast-growing-teams)
