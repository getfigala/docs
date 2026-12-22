---
description: Költöztesd át az appodat a Figalára a Vercelről, a Netlifyról, a Railwayről, a Renderről, a Herokuról, a Koyebről, a Lovable-ről, a Boltról vagy a Val Townról. Az oldal leírja a kompatibilitási jelentést az egyes találatok helyettesítőjével, a változókat, a Postgres-adatbázis másolását a sorok számának ellenőrzésével, a figala.app címet és a domain átállítását.
nav: Költözés másik platformról
updated: 2026-12-21
source: migrate.md
source_hash: f3bd7ea6c06df176
translation: machine
---
# Költözés másik platformról

A költözés hat lépésből áll. Az utolsó lépésig a régi platform szolgálja ki a felhasználóidat:

1. Válaszd ki a forrásplatformot és a repositoryt.
2. Olvasd el a **kompatibilitási jelentést**: mi kötődik a kódban a régi platformhoz, és mi a helyettesítője a Figalán.
3. Illeszd be a változókat.
4. Másold át a Postgres-adatbázist. A Figala minden táblánál összeveti a sorok számát.
5. Ellenőrizd az appot a Figala-címén.
6. Állítsd át a domaint, de csak miután jóváhagytad.

A vezérlőpulton ezt a szervezeted **Költözés** oldalán találod (Kezdés → Költözéssel). Az alábbiak mind
működnek az [API](/docs/api)-val is, így egy ügynök is elvégezheti ugyanezt.

## A kompatibilitási jelentés

A Figala beolvassa a repositoryt, és felsorolja, mi nem fog ugyanúgy működni a régi platformon kívül. Minden találatnál
szerepel a minta, a fájlok és a helyettesítő:

| Találat | Helyettesítő a Figalán |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | A `pg` csomag a `DATABASE_URL` változóval, egy Valkey-adatbázis a `REDIS_URL` változóval, fájltár bármilyen S3-klienssel |
| `@vercel/analytics`, `@vercel/speed-insights` | Csak a Vercelen mérnek: távolítsd el őket, vagy telepítsd az Umami sablont |
| `export const runtime = 'edge'` | Töröld a sort: a Figala Node-ot futtat, az útvonal ugyanúgy működik |
| A `vercel.json` átirányításai, átírásai, fejlécei | A keretrendszer saját megoldásai (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| A `vercel.json` időzített feladatai | Egy cron szolgáltatás a `figala.toml` fájlban |
| `api/` függvények (Vercel, Next.js nélkül), `netlify/functions/` | Az app útvonalai, vagy egy külön szolgáltatás |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; az űrlapot az app kezeli, a levél [app-levélként](/docs/email) megy ki |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Szolgáltatások és adatbázisok a [`figala.toml`](/docs/figala-toml) fájlban |
| `process.env.VERCEL_URL` és más platformváltozók | Saját változó, vagy a szolgáltatás címe |

Indíts jelentést egy olyan repositoryból, amely a szervezeted GitHub-bekötésében szerepel (a Figala csak olvassa):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Elküldheted magukat a fájlokat is (`files`: útvonal → tartalom, legfeljebb 300 fájl és 2 MB), például egy olyan helyi
mappából, amely nincs a GitHubon. A jelentést bármikor újra lekérheted a `GET /v1/imports/{id}/report` hívással; a találatok
a `findings` mezőben vannak, mindegyikben `id`, `rule`, `severity` (`warning` vagy `info`), `pattern`, `files` és
`replacement` (angolul; a vezérlőpult a te nyelveden mutatja).

## Változók

Illeszd be a régi platform `.env` fájlját egy szolgáltatásra a `POST /v1/imports/{id}/variables` hívással
(`{"service_id": "…", "env": "KEY=value\n…"}`). Minden érték titokként tárolódik. A régi platform saját változói
kimaradnak: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV`, valamint a
`FIGALA_*`. A válasz a kulcsokat sorolja fel, az értékeket soha. A következő telepítés már ezekkel indul.

## Adatbázis

A Figala a `pg_dump` és a `pg_restore` segítségével egy Postgres-adatbázist a projekt egyik Postgres-adatbázisába másol:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- A céladatbázisnak készen kell állnia. Az azonos nevű táblái lecserélődnek, ezért friss adatbázisba másolj.
- Átkerül a séma, az adatok, a szekvenciák, az indexek, a nézetek és a megszorítások. A tulajdonosok és a jogosultságok nem:
  minden az adatbázis saját felhasználójához tartozik.
- Ha a forrás bővítményeket használ, előbb kapcsold be őket a céladatbázisban ([Adatbázisok](/docs/databases)).
- A régi adatbázisnak jelszóval el kell fogadnia az internetről érkező kapcsolatokat (a legtöbb szolgáltató ad erre
  kapcsolati karakterláncot).
- Az importálás a háttérben fut. A `GET /v1/imports/{id}` mutatja a `database.status` értékét: `queued`, `running`, majd
  `done` a táblák és a sorok számával mindkét oldalon, vagy `failed` a hibával. Ha egy tábla sorainak száma eltér, a tábla
  felkerül a listára, és az importálás sikertelennek számít.
- A kapcsolati karakterlánc titkosítva tárolódik, és az importálás végén törlődik.

A MariaDB, a Valkey és más adatbázisok nem így másolódnak át: exportáld őket a régi szolgáltatónál, és importáld az
adatbázis saját eszközeivel.

## Előbb a figala.app cím, aztán a domain

Az app a Figala-címén fut (`<service>--<project>.figala.app`), miközben a domaint továbbra is a régi platform szolgálja ki.
Ha ott minden működik, add hozzá a domaint a szolgáltatáshoz, és módosítsd a rekordokat a
[Saját domainek](/docs/domains) oldal leírása szerint. Amíg ezt meg nem teszed, semmi sem költözik át.

## Költözés a Val Townról

A Val Town 2027. január 10-én leállítja a valok futtatását; a kód 2026. december 10. óta csak olvasható
([bejelentés](https://blog.val.town/winding-down), 2026. november 10.). Egy val kis Deno- vagy Node-appként költözik a
Figalára. A kezelőfüggvény változatlan marad; csak az a sor új, amely kiszolgálja.

**1. Szerezd meg a kódot.** Klónozd az összes valt a Val Town `vt` CLI-jével (`deno install -grAf jsr:@valtown/vt`, majd
`vt clone <val>`), vagy használd a GitHub-szinkronizálását. A `https://esm.town/v/…` címről származó importok a Val Townról
töltődnek be, és vele együtt leállnak: másold be ezeket a fájlokat a projektbe.

**2. Szolgáld ki a HTTP-kezelőfüggvényt.** Egy val HTTP-fájlja egy `Request`-ből `Response`-t előállító függvényt exportál
(egy Hono-app az `app.fetch` függvényt exportálja). Tegyél mellé egy `main.ts` fájlt, valamint egy `deno.json` fájlt egy indító taskkal:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Az `npm:` és a `jsr:` importok ugyanúgy működnek, mint a Val Townon. Telepítsd a mappát a `figala deploy` paranccsal (vagy a
vezérlőpult feltöltési funkciójával); a build felismeri a `deno.json` fájlt. Hosszú távra maga a Val Town is a Node-ot ajánlja,
mert a Deno saját tárhelyszolgáltatása is megszűnőben van: ugyanez a kezelőfüggvény Node-on is fut a `@hono/node-server`
csomaggal (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Mi helyettesíti a Val Town standard könyvtárát:**

| A Val Townon | A Figalán |
|---|---|
| `std/sqlite` (libSQL) | egy [Postgres-adatbázis](/docs/databases), Postgreshez átírt sémával (egy SQLite-dump változatlanul nem tölthető be a Postgresbe); vagy a `@libsql/client` csomag egy SQLite-fájllal egy [köteten](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [fájltár](/docs/storage) bármilyen S3-klienssel |
| `std/email` (küldés) | [app-levél](/docs/email) SMTP-n keresztül; egy címre (`@valtown.email`) érkező levelek fogadásának nincs megfelelője a Figalán |
| Cron valok | egy `cron` szolgáltatás a [`figala.toml`](/docs/figala-toml) fájlban: az ütemezés UTC szerinti, ahogy a Val Townon is; a parancsból hívd meg a kezelőfüggvényt, és ha a val használta a `lastRunAt` értéket, azt magadnak kell nyilvántartanod |
| Környezeti változók | [változók](/docs/variables) (`figala env set KEY=value`); a `Deno.env.get` olvassa őket |

**4. A cím.** Egy `*.val.run` cím már nem irányítható át máshová (a Val Town átirányításait 2026. december 10-ig lehetett
beállítani). Az ezt a címet használó webhookokat és linkeket át kell írni az új címre; a saját domain a
[Saját domainek](/docs/domains) oldal leírása szerint költözik. Az ingyenes csomagban az app 15 perc kérés nélküli idő után
elalszik, és a következő kérésre felébred.

## Költözési jóváírás

Töltsd fel a régi szolgáltató utolsó számláját (PDF, legfeljebb 5 MB) a `PUT /v1/imports/{id}/invoice` hívással
(`content-type: application/pdf`, tulajdonosi vagy számlázási szerepkörrel). Miután egy Figala-adminisztrátor jóváhagyta,
két hónapnyi díjat kapsz jóváírásként: havi csomagnál két hónapig 100% kedvezményt, éves csomagnál két havi díjnak megfelelő
összeget az egyenlegedre. Ez szervezetenként egyszer jár.

## Ügynökkel

Add oda az ügynöködnek a jelentést és ezt az oldalt, például így: „Olvasd el a figala.dev/docs/migrate oldalt, és végezd el
ebben a repositoryban a Figala kompatibilitási jelentésében szereplő módosításokat; a jelentés: `GET /v1/imports/<id>/report`.”
A vezérlőpulton ez a mondat másolásra készen megtalálható. A domain átállítása a te feladatod marad.
