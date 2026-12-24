---
description: Railway-projekt átköltöztetése a Figalára: a railway.json vagy a railway.toml figala.toml fájlként, változók, Railway Postgres a sorok számának ellenőrzésével, kötetek, időzített feladatok, a domain, és az, hogy mi más.
nav: Railwayről
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Költözés a Railwayről

Egy Railway-projekt szolgáltatásonként költözik át a Figalára: ugyanaz az indítóparancs, ugyanaz a buildeszköz (mindkettő Railpacket használ), egy Postgres-adatbázis
és a változói.

A régi app az utolsó lépésig kiszolgálja a felhasználóidat, így bármelyik ponton megállhatsz. Ezt az oldalt a Figala írta; amit
a Railwayről állít, azt a Railway saját dokumentációjában olvastuk 2026. december 24-én ([források](#sources)).

## 1. Írd meg a figala.toml fájlt

A Railway 2027. január 1-jéig olvassa a `railway.json` és a `railway.toml` fájlt; utána csak az újabb `.railway/railway.ts` számít. Ha a fájlt
amúgy is át kell írnod, a Figalán ez lesz az egyes kulcsokból:

| A Railwayen | A `figala.toml` fájlban |
|---|---|
| a projekt egy szolgáltatása | `[services.<name>]`; a nyilvános kapja a `primary = true` beállítást |
| `build.buildCommand` | `build`, csak ha az észlelt nem megfelelő |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | egy szolgáltatás `type = "cron"`, `schedule` (UTC) és `command` kulccsal |
| `deploy.numReplicas` | `replicas` |
| egy kötet | `volume = { path = "/data", size = "1gb" }` |
| a Postgres szolgáltatás | `[databases.db]`, benne `engine = "postgres"` |
| a Redis szolgáltatás | `engine = "valkey"`, ha ez az egyetlen adatbázis, vagy egy Valkey-konténer a Postgres mellett |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: ugyanaz a szintaxis, azzal a névvel, amelyet az adatbázisnak adtál |
| privát hálózat (`<service>.railway.internal`) | `<service>` hosztnévként, a projekten belül |

Egy teljes példa:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután `npx figala deploy`. Ahogy a Railwayen, az app itt is a `PORT` porton figyel. A háttérfolyamathoz (worker) Pro csomag kell; az ingyenes csomag egy
webszolgáltatást és egy időzített feladatot futtat.

## 2. Vidd át a változókat

```bash
railway variable list --kv -s <service> > .env
```

Töröld a fájlból a `DATABASE_URL` változót és a Railway saját szolgáltatásainak többi címét: a Figalán ezek a projekt
saját erőforrásaiból jönnek. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. Ha a kódod a `RAILWAY_PUBLIC_DOMAIN`, a `RAILWAY_ENVIRONMENT_NAME` vagy a `RAILWAY_GIT_COMMIT_SHA` változót olvassa, saját értéket kell megadnod hozzá. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres-adatbázist

A Railway adatbázisai alapból privátok. A másoláshoz add hozzá a **Public Access** lehetőséget a Postgres szolgáltatás Settings lapján, a Networking alatt; a
cím ezután a `DATABASE_PUBLIC_URL` változóban van. A Railway a tőle kimenő forgalmat kiszámlázza. Az átállás után kapcsold ki újra
a hozzáférést.

A Figala átmásolja helyetted az adatbázist, és minden táblánál összeveti a sorok számát a két oldalon. A panelen ez a
**Költöztetés** oldal; az API-val:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

Az `<id>` a kompatibilitási jelentés azonosítója ([így indíthatsz egyet](../migrate.md#the-compatibility-report)). A kapcsolati karakterlánc
titkosítva tárolódik, és a másolás végén törlődik.

Kézzel:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

A `figala db shell` a saját géped `psql` programját futtatja a Figala-adatbázison, egy alagúton keresztül; semmit sem kell megnyitni az
internet felé.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végső másoláshoz tedd a régi appot csak olvasható vagy karbantartási
módba, vagy másolj egyszer teszteléshez, majd újra közvetlenül az átállás előtt, egy friss adatbázisba. Ha a régi adatbázis bővítményeket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

## 4. Ellenőrizz, majd állítsd át a domaint

Az app először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` előkészíti a tanúsítványt, mielőtt a forgalom átkerül ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál cseréld le a Railwayre mutató `CNAME` rekordot arra, amelyet a Figala kiír, és az átállás után
töröld a Railway saját ellenőrző `TXT` rekordját.

Tartsd meg a régi appot néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Miben más

- **Fix ár a használatalapú helyett.** A Railway a memóriát, a processzort, a kötetet és a forgalmat használat alapján számlázza. A Figalán a Pro projektenként havi 12 €
  áfa nélkül, az adatbázissal együtt, és nem nő: a korlátnál az app lelassul vagy újraindul, 80%-nál pedig értesítést kapsz.
  A [Figala és a Railway összehasonlítása](https://figala.dev/compare/railway) három terhelést számol végig tételesen, azt is megmutatva, hol olcsóbb a Railway.
- **A memóriának felső határa van.** A Railway hagyja, hogy egy szolgáltatás a terheléssel együtt nőjön. A Figalán a projekt szolgáltatásai a csomag memóriáján osztoznak: ez a Pro csomagban 1 GB,
  a Business csomagban 4 GB. Egy rövid, magas csúcsokkal működő app jobban járhat a használatalapú számlázással.
- **Egy régió**, a németországi Nürnberg.
- **Az e-mail** a platform része: [app-levél](../email.md) SMTP-n keresztül.
- **Ügynökök:** a Figalának van [hosztolt MCP-szervere](../mcp.md) és JSON-kimenetű CLI-je; egy ügynök már azelőtt telepíthet, hogy bárki belépett volna, te pedig
  egy linkkel [átveszed az appot](../claim.md).

## Két hónap jóváírás

Az utolsó Railway-számláddal két havi Figala-díjat kapsz jóváírásként, szervezetenként egyszer: [így küldd
be](../migrate.md#migration-credit).

## AI-ügynökkel

Illeszd be ezt a Claude Code-ba, a Codexbe, a Cursorba vagy egy másik ügynökbe, az app repositoryjában:

<!-- prompt -->

> Költöztesd át ezt az appot a Railwayről a Figalára. Először olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/railway.md . Írd meg a
> figala.toml fájlt, telepítsd az appot, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Megtekintve 2026. december 24-én:

- [Infrastruktúra kódként, a railway.json és a railway.toml megszűnésével](https://docs.railway.com/infrastructure-as-code)
- [A kódként kezelt konfiguráció referenciája](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL a Railwayen](https://docs.railway.com/databases/postgresql)
- [Állapot-ellenőrzések és a PORT változó](https://docs.railway.com/deployments/healthchecks)
- [Domainek kezelése](https://docs.railway.com/networking/domains/working-with-domains)
- [Változók referenciája](https://docs.railway.com/variables/reference)
