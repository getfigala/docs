---
description: Next.js- vagy más app átköltöztetése a Vercelről a Figalára: mi változik a kódban, a környezeti változók, a Postgres-adatbázis, az időzített feladatok, a domain, és mi más egy folyamatosan futó szerveren.
nav: Vercelről
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Költözés a Vercelről

A Vercelen az útvonalaid függvényekként futnak; a Figalán az app egyetlen, folyamatosan futó Node-szerver. A legtöbb Next.js-app kódmódosítás nélkül átköltözik. Azzal
van munka, ami a Vercel saját szolgáltatásaira épült.

A régi app az utolsó lépésig kiszolgálja a felhasználóidat, így bármelyik ponton megállhatsz. Ezt az oldalt a Figala írta; amit
a Vercelről állít, azt a Vercel saját dokumentációjában olvastuk 2026. december 24-én ([források](#sources)).

## 1. Ellenőrizd a kódot

Indíts egy [kompatibilitási jelentést](../migrate.md#the-compatibility-report): beolvassa a repót, és az alábbiak mindegyikét felsorolja a fájlokkal együtt.

| A Vercelen | A Figalán |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | a keretrendszer saját szervere; lásd a [keretrendszer-útmutatókat](../frameworks/README.md) |
| `export const runtime = "edge"` | töröld a sort: az útvonal Node-on fut |
| `api/` függvények keretrendszer nélkül | egy kis szerver útvonalai (Express, Hono) |
| `crons` a `vercel.json` fájlban | egy szolgáltatás `type = "cron"` beállítással, `schedule` értékkel (mindkét helyen UTC) és egy `command` paranccsal; a Vercel egy útvonalat hív meg, a Figala egy parancsot futtat |
| `redirects`, `rewrites`, `headers` a `vercel.json` fájlban | a keretrendszer sajátja (`next.config`) |
| `maxDuration` | nem kell: az első bájtnak 125 másodpercen belül meg kell érkeznie, egy feladat egy órán át futhat |
| `@vercel/postgres` | a `pg` csomag a `DATABASE_URL` változóval |
| `@vercel/kv` | Valkey a `REDIS_URL` változóval |
| `@vercel/blob` | [fájltár](../storage.md) bármelyik S3-klienssel |
| `@vercel/analytics`, `@vercel/speed-insights` | távolítsd el őket, vagy telepítsd az Umami sablont |
| `VERCEL_URL`, `VERCEL_ENV` | egy saját változó |
| előnézeti telepítések | [előnézetek](../previews.md) pull requestenként, a Pro csomagtól |

`figala.toml` egy Next.js-apphoz, napi feladattal:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ezután `npx figala deploy`. A részletek a [Next.js-útmutatóban](../frameworks/nextjs.md) vannak: képek, gyorsítótárazás, standalone kimenet.

## 2. Vidd át a változókat

```bash
vercel env pull .env --environment=production
```

A Vercel a **titok** értékét nem adja vissza: a fájlban helyőrző áll a helyén. Ezeket szerezd be onnan, ahonnan származnak (Stripe, az
e-mail-szolgáltatód), vagy készíts újakat, ez jó alkalom a cseréjükre. Ha az adatbázis is költözik, a `DATABASE_URL` vagy a `POSTGRES_URL` változót is vedd ki. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. A `NEXT_PUBLIC_*` értékek beépülnek a böngészőben futó kódba: buildre van szükségük, és a `figala deploy` készít egyet. Ha végeztél, töröld a `.env` fájlt.

## 3. Másold át a Postgres-adatbázist

A Vercelnek 2024 decembere óta nincs saját Postgres-szolgáltatása: az adatbázisod a Neonnál, a Supabase-nél vagy a Marketplace egy másik szolgáltatójánál van. Ott is
hagyhatod, és elég csak a változót átvinned. Ha az app mellett szeretnéd tudni, a szolgáltató **közvetlen** címét használd, ne a poolozottat:

A Figala átmásolja helyetted az adatbázist, és minden táblánál összeveti a sorok számát a két oldalon. A panelen ez a
**Migráció** oldal; az API-val:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

Az `<id>` a kompatibilitási jelentés azonosítója ([így indíthatsz egyet](../migrate.md#the-compatibility-report)). A kapcsolati sztringet
titkosítva tároljuk, és a másolás végén töröljük.

A másolat pillanatkép: a régi adatbázisba utána írt sorok nem kerülnek át. A végső másoláshoz állítsd a régi appot csak olvasható vagy karbantartási
módba, vagy másolj egyszer teszteléshez, majd közvetlenül az átállás előtt még egyszer, egy friss adatbázisba. Ha a régi adatbázis bővítményeket használ
(`pgvector`, `postgis`), előbb sorold fel őket a `figala.toml` fájlban ([Adatbázisok](../databases.md#postgres-only)).

## 4. Ellenőrizd, majd állítsd át a domaint

Az app először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` még a forgalom átállása előtt előkészíti a tanúsítványt ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál cseréld le a Vercel `CNAME` rekordját, csupasz domainnél az `A` rekordját arra, amit a Figala kiír. Ha a domain a Vercel
névszervereit használja, előbb vidd át a zónát egy DNS-szolgáltatóhoz: a Figala nem üzemeltet DNS-zónákat.

A régi appot tartsd meg még néhány napig. Ha vissza akarsz térni rá, irányítsd a rekordot újra a régi címre.

## Mi más

- **Szerver a függvények helyett.** A memória megmarad a kérések között, a WebSocket működik, és fizetős csomagon nincs hidegindítás. Az is
  meglátszik, ha egy folyamat memóriát szivárogtat: a korlátnál újraindul.
- **Nincs peremhálózat a kódodhoz.** A kérések a Cloudflare peremén át érkeznek; a kód egy helyen fut, a németországi Nürnbergben.
- **Projektenként fix ár, felhasználónkénti díj nélkül.** A Pro havi 12 € áfa nélkül, és az adatbázis is benne van.
  A [Figala és a Vercel összehasonlítása](https://figala.dev/compare/vercel) három terhelést számol végig tételesen, ott is, ahol a Vercel olcsóbb.
- **Az ingyenes csomag kereskedelmi célra is használható.** A Vercel Hobby csomagja személyes, nem kereskedelmi használatra szól.

## Két hónap jóváírás

Az utolsó Vercel-számláddal két hónapnyi Figala-díjat kapsz jóváírásként, szervezetenként egyszer: [így küldd
el](../migrate.md#migration-credit).

## AI-ügynökkel

Illeszd be ezt a Claude Code-ba, a Codexbe, a Cursorba vagy egy másik ügynökbe, az app repójában:

<!-- prompt -->

> Költöztesd át ezt az appot a Vercelről a Figalára. Először olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/vercel.md. Írd meg
> a figala.toml fájlt, telepítsd az appot, és szólj, mielőtt átmásolod az adatbázist vagy módosítod a DNS-t.

<!-- /prompt -->

## Források

Olvasva 2026. december 24-én:

- [vercel env](https://vercel.com/docs/cli/env)
- [Érzékeny környezeti változók](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres a Vercelen](https://vercel.com/docs/postgres)
- [Időzített feladatok](https://vercel.com/docs/cron-jobs)
- [Függvények futási ideje](https://vercel.com/docs/functions/configuring-functions/duration)
- [Rendszerszintű környezeti változók](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Domain hozzáadása](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Szolgáltatási feltételek: a Hobby csomag](https://vercel.com/legal/terms)
