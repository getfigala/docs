---
description: "Alkalmazás átköltöztetése a Figalára a Verceltől, a Netlifytól, a Railwaytől, a Rendertől, a Herokutól, a Koyebtől, a Lovable-től, a Bolttól vagy a Val Towntól: kompatibilitási jelentés, benne minden találathoz a helyettesítő megoldással, a változók, a Postgres-adatbázis a sorok számának ellenőrzésével, a figala.app cím és a domain átállítása."
nav: Költöztetés más platformról
updated: 2026-12-23
source: migrate.md
source_hash: 1c3519169a3d260d
translation: machine
---
# Költöztetés más platformról

A költöztetés hat lépésből áll. Az utolsó lépésig a régi platform szolgálja ki a felhasználóidat:

1. Válaszd ki a forrásplatformot és a repository-t.
2. Olvasd el a **kompatibilitási jelentést**: mi kötődik a kódban a régi platformhoz, és mi helyettesíti a Figalán.
3. Illeszd be a változókat.
4. Másold át a Postgres-adatbázist. A Figala minden táblánál összehasonlítja a sorok számát.
5. Ellenőrizd az alkalmazást a Figala-címén.
6. Állítsd át a domaint, csak a jóváhagyásod után.

A dashboardon ez a szervezeted **Költöztetés** oldala (Első lépések → Költöztetéssel). Az alábbiak mind
működnek az [API-val](/docs/api) is, így egy ügynök ugyanezt el tudja végezni.

## A kompatibilitási jelentés

A Figala beolvassa a repository-t, és felsorolja, mi nem fog ugyanúgy működni a régi platformon kívül. Minden találat tartalmazza
a mintát, a fájlokat és a helyettesítő megoldást:

| Találat | Helyettesítő megoldás a Figalán |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | A `pg` csomag a `DATABASE_URL` változóval, egy Valkey-adatbázis a `REDIS_URL` változóval, fájltár bármilyen S3-klienssel |
| `@vercel/analytics`, `@vercel/speed-insights` | Csak a Vercelen mérnek: távolítsd el őket, vagy telepítsd az Umami sablont |
| `export const runtime = 'edge'` | Töröld a sort: a Figala Node-ot futtat, a route ugyanúgy működik |
| `vercel.json`: redirects, rewrites, headers | A keretrendszer saját megoldása (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| `vercel.json`: crons | Egy cron szolgáltatás a `figala.toml` fájlban |
| `api/` függvények (Vercel, Next.js nélkül), `netlify/functions/` | Az alkalmazás route-jai vagy egy külön szolgáltatás |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; az űrlapot az alkalmazás kezeli, a levelet [app-levél](/docs/email) küldi |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Szolgáltatások és adatbázisok a [`figala.toml`](/docs/figala-toml) fájlban |
| `docker-compose.yml` | A Figala átalakítja neked `figala.toml` fájllá: [Telepítés Docker Compose fájlból](/docs/docker-compose) |
| `process.env.VERCEL_URL` és más platformváltozók | Saját változó vagy a szolgáltatás címe |

Jelentést a szervezeted GitHub-telepítésében lévő repository-ból indíthatsz (a Figala csak olvassa):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Vagy küldd el magukat a fájlokat (`files`: útvonal → tartalom, legfeljebb 300 fájl és 2 MB), például egy olyan helyi mappából,
amely nincs fent a GitHubon. A jelentést bármikor újra lekérheted a `GET /v1/imports/{id}/report` hívással; a találatok a
`findings` mezőben vannak, mindegyikben `id`, `rule`, `severity` (`warning` vagy `info`), `pattern`, `files` és `replacement` (angolul;
a dashboard a saját nyelveden mutatja).

## Változók

A régi platform `.env` fájlját a `POST /v1/imports/{id}/variables` hívással illesztheted be egy szolgáltatásba
(`{"service_id": "…", "env": "KEY=value\n…"}`). Minden érték titokként tárolódik. A régi platform saját változói
kimaradnak: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` és
`FIGALA_*`. A válasz a kulcsokat sorolja fel, az értékeket soha. A következő telepítés már ezekkel indul.

## Adatbázis

A Figala a `pg_dump` és a `pg_restore` segítségével másol át egy Postgres-adatbázist a projekt egyik Postgres-adatbázisába:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- A céladatbázisnak készen kell állnia. Az azonos nevű táblái lecserélődnek, ezért friss adatbázisba másolj.
- A séma, az adatok, a szekvenciák, az indexek, a nézetek és a megszorítások átkerülnek. A tulajdonosok és a jogosultságok nem:
  minden az adatbázis saját felhasználójához tartozik.
- Ha a forrás bővítményeket használ, előbb kapcsold be őket a céladatbázisban ([Adatbázisok](/docs/databases)).
- A régi adatbázisnak jelszóval kell kapcsolatokat fogadnia az internetről (a legtöbb szolgáltatónál van
  erre való kapcsolati sztring).
- Az importálás a háttérben fut. A `GET /v1/imports/{id}` a `database.status` mezőben mutatja az állapotot: `queued`, `running`, majd `done`
  a táblák és a sorok számával mindkét oldalon, vagy `failed` a hibával. Az a tábla, amelynél eltér a sorok száma, megjelenik
  a listában, és az importálás sikertelennek számít.
- A kapcsolati sztring titkosítva tárolódik, és az importálás végén törlődik.

A MariaDB, a Valkey és más adatbázisok nem így másolódnak: exportálj a régi szolgáltatónál, és importálj az
adatbázis saját eszközeivel.

## Először a figala.app cím, aztán a domain

Az alkalmazás a Figala-címén fut (`<service>--<project>.figala.app`), miközben a domaint továbbra is a régi platform szolgálja ki.
Ha ott minden működik, add hozzá a domaint a szolgáltatáshoz, és módosítsd a rekordokat a
[Saját domainek](/docs/domains) oldal leírása szerint. Amíg ezt nem teszed meg, semmi nem költözik.

## A Val Townról

A Val Town 2027. január 10-én leállítja a valok futtatását; a kód 2026. december 10. óta csak olvasható
([bejelentés](https://blog.val.town/winding-down), 2026. november 10.). Egy val kis Deno- vagy Node-alkalmazásként
költözik a Figalára. A kezelőfüggvény változatlan marad; csak az a sor új, amely kiszolgálja.

**1. Szerezd meg a kódot.** Klónozd az egyes valokat a Val Town `vt` CLI-jével (`deno install -grAf jsr:@valtown/vt`, majd `vt clone <val>`),
vagy használd a GitHub-szinkronizálását. A `https://esm.town/v/…` címről származó importok a Val Townról töltődnek be, és vele együtt leállnak: másold át ezeket a fájlokat
a projektbe.

**2. Szolgáld ki a HTTP-kezelőt.** Egy val HTTP-fájlja egy olyan függvényt exportál, amely `Request` objektumból `Response` objektumot készít (egy Hono-alkalmazás az
`app.fetch` függvényt exportálja). Tedd mellé a `main.ts` fájlt és egy `deno.json` fájlt egy start feladattal:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Az `npm:` és a `jsr:` importok ugyanúgy működnek, mint a Val Townon. Telepítsd a mappát a `figala deploy` paranccsal (vagy a dashboard feltöltésével); a
build felismeri a `deno.json` fájlt. Hosszú távra maga a Val Town is a Node-ot ajánlja, mert a Deno saját tárhelyszolgáltatása is
megszűnőben van: ugyanaz a kezelőfüggvény Node-on a `@hono/node-server` csomaggal fut (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Mi helyettesíti a Val Town szabványos könyvtárát:**

| A Val Townon | A Figalán |
|---|---|
| `std/sqlite` (libSQL) | egy [Postgres-adatbázis](/docs/databases), Postgresre átírt sémával (egy SQLite-dump változtatás nélkül nem tölthető be a Postgresbe); vagy a `@libsql/client` csomag egy [köteten](/docs/figala-toml) lévő SQLite-fájllal (`file:/data/app.db`) |
| `std/blob` | [fájltár](/docs/storage) bármilyen S3-klienssel |
| `std/email` (küldés) | [app-levél](/docs/email) SMTP-n keresztül; a levelek fogadására egy címen (`@valtown.email`) nincs megfelelő a Figalán |
| Cron valok | egy `cron` szolgáltatás a [`figala.toml`](/docs/figala-toml) fájlban: az ütemezés UTC szerinti, ahogy a Val Townon is; hívd meg a kezelőfüggvényt a parancsból, és tárold magad a `lastRunAt` értékét, ha a val használta |
| Környezeti változók | [változók](/docs/variables) (`figala env set KEY=value`); a `Deno.env.get` olvassa őket |

**4. A cím.** Egy `*.val.run` cím már nem irányítható át máshová (a Val Town átirányításait 2026. december 10-ig
lehetett beállítani). Az ezt használó webhookoknak és linkeknek az új címre van szükségük; a saját domain a
[Saját domainek](/docs/domains) oldal leírása szerint költözik. Az ingyenes csomagban az alkalmazás 15 perc kérés nélküli idő után elalszik, és a
következő kérésre felébred.

## Költöztetési jóváírás

Töltsd fel a régi szolgáltató utolsó számláját (PDF, legfeljebb 5 MB) a `PUT /v1/imports/{id}/invoice` hívással
(`content-type: application/pdf`, tulajdonosi vagy számlázási szerepkör). Miután egy Figala-adminisztrátor jóváhagyta, két havi díjat kapsz
jóváírásként: havi csomagnál 100% kedvezményt két hónapra, éves csomagnál két havi díjat az egyenlegeden. Ez szervezetenként
egyszer jár.

## Ügynökkel

Add oda az ügynöködnek a jelentést és ezt az oldalt, például így: „Olvasd el a figala.dev/docs/migrate oldalt, és végezd el ebben a repository-ban a Figala
kompatibilitási jelentésében szereplő módosításokat; a jelentés: `GET /v1/imports/<id>/report`.” A dashboardon ez a mondat
másolásra készen megtalálható. A domain átállítása a te kezedben marad.
