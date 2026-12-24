---
description: Statikus oldal vagy app költöztetése Netlify-ról Figalára: netlify.toml, Netlify Functions és Forms, környezeti változók, időzített függvények, az adatbázis, a domain, és ami más.
nav: Netlify-ról
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Költöztetés Netlify-ról

Egy statikus oldal két sor konfigurációval átköltözik Figalára. A szerveroldali résszel is rendelkező app függvények helyett
egyetlen, folyamatosan futó szerverként működik. A függvényekhez, az űrlapokhoz és az időzített függvényekhez kis módosítás kell a kódban.

A régi app az utolsó lépésig kiszolgálja a felhasználóidat, így bármikor megállhatsz. Ezt az oldalt a Figala írta; amit
a Netlify-ról állít, azt a Netlify saját dokumentációjában olvastuk 2026. december 24-én ([források](#sources)).

## 1. Ellenőrizd a kódot

Indíts egy [kompatibilitási jelentést](../migrate.md#the-compatibility-report): beolvassa a repót, és az alábbiak mindegyikét felsorolja a fájlokkal együtt.

| Netlify-on | Figalán |
|---|---|
| `[build] command` | `build`, csak ha a felismert parancs nem jó |
| statikus oldal `[build] publish` értéke | egy szolgáltatás `type = "static"` beállítással; a build kimeneti mappáját a Figala felismeri |
| `[build] base` | `root` |
| `netlify/functions/` | az app útvonalai (Next.js route handlerek, Express, Hono) vagy külön szolgáltatás |
| egy függvény `schedule` értéke | egy szolgáltatás `type = "cron"`, `schedule` (mindkettőnél UTC) és `command` beállítással; a 30 másodperces korlát megszűnik |
| `netlify/edge-functions/` | middleware vagy útvonalak Node-on |
| `[[redirects]]`, `[[headers]]` | a keretrendszer saját megoldása |
| Netlify Forms (`data-netlify="true"`) | egy útvonal, amely fogadja az űrlapot, és [app-levélben](../email.md) elküldi |
| Netlify Blobs | [fájltár](../storage.md) bármelyik S3-klienssel |
| `URL`, `DEPLOY_PRIME_URL` | egy saját változó |

A `figala.toml` egy statikus oldalhoz:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Szervert és időzített feladatot tartalmazó apphoz:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután `npx figala deploy`. Távolítsd el a keretrendszer Netlify-adapterét (`@netlify/plugin-nextjs`, `@astrojs/netlify` és hasonlók), és használd
a Node-adapterét; a [keretrendszer-útmutatók](../frameworks/README.md) megmutatják, hogyan.

## 2. Vidd át a változókat

```bash
netlify env:list --plain --context production > .env
```

A Netlify nem adja vissza a titokként megjelölt változók értékét: ezeket szerezd be onnan, ahonnan származnak, vagy hozz létre újakat. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. A `--context production` nélkül a Netlify a helyi fejlesztés értékeit írja ki. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres-adatbázist

Ha az adataid más szolgáltatónál vannak (Neon, Supabase), ott is hagyhatod őket, és elég csak a változót átvinned. Netlify Database esetén ez a parancs
jeleníti meg a kapcsolati sztringet a jelszóval együtt:

```bash
netlify database status --branch production --show-credentials
```

A Netlify dokumentációja nem írja, hogy ez a cím a Netlify-on kívülről is válaszol-e. Előbb próbáld ki a `psql` paranccsal. Ha válaszol:

A Figala átmásolja helyetted az adatbázist, és mindkét oldalon összehasonlítja a sorok számát minden táblában. A panelen ez
a **Költöztetés** oldal; az API-val:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

Az `<id>` a kompatibilitási jelentés azonosítója ([így indíthatsz egyet](../migrate.md#the-compatibility-report)). A kapcsolati sztringet
titkosítva tároljuk, és a másolás végén töröljük.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végső másoláshoz állítsd a régi appot csak olvasható vagy karbantartási
módba, vagy másolj egyszer tesztelésre, majd közvetlenül az átállás előtt még egyszer, egy friss adatbázisba. Ha a régi adatbázis bővítményeket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

## 4. Ellenőrizz, majd állítsd át a domaint

Az app először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` előkészíti a tanúsítványt, mielőtt a forgalom átkerül ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál cseréld le a `….netlify.app` címre mutató `CNAME` rekordot arra, amelyet a Figala kiír; csupasz domainnél töröld a `75.2.60.5` értékű `A` rekordot,
és kövesd [a csupasz domain](../domains.md#the-apex-domain-examplecom) leírását. Ha a névszerverek a Netlify névszerverei, előbb vidd át a zónát egy DNS-szolgáltatóhoz: a Figala
nem üzemeltet DNS-zónákat.

Tartsd meg a régi appot néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Ami más

- **Szerver a függvények helyett:** a WebSocket működik, a memória megmarad a kérések között, és a kérést nem szakítja meg egy függvény időkorlátja; az
  első bájtnak 125 másodpercen belül meg kell érkeznie.
- **Fix ár, kreditek nélkül.** A Netlify kreditekben számolja a sávszélességet, a számítási kapacitást és a kéréseket. A Figalán a Pro projektenként havi €12 áfa nélkül, ebben
  benne van az adatbázis, 2500 levél és 500 GB forgalom, és nincs túlhasználati díj ([árak](https://figala.dev/pricing.md)).
- **Ha csak statikus oldalad van**, lehet, hogy a Netlify ingyenes csomagja is elég neked: havi 300 kreditnél megáll, és globális hálózatról szolgál ki.
  A Figala a statikus fájlokat Nürnbergből, a Cloudflare peremén keresztül szolgálja ki.
- **Nincs A/B tesztelés, nincs vizuális szerkesztő, nincs identitásszolgáltatás.**

## AI-ügynökkel

Illeszd be ezt a Claude Code, a Codex, a Cursor vagy más ügynök felületére, az app repójában:

<!-- prompt -->

> Költöztesd át ezt az appot Netlify-ról Figalára. Először olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/netlify.md . Írd meg
> a figala.toml fájlt, telepítsd az appot, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Olvasva 2026. december 24-én:

- [Fájlalapú konfiguráció](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Környezeti változók](https://docs.netlify.com/build/environment-variables/get-started)
- [Titkos értékek](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Időzített függvények](https://docs.netlify.com/build/functions/scheduled-functions)
- [Netlify Database CLI](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [Külső DNS](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Árazási változások, 2026. április](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
