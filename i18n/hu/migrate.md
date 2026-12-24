---
description: Költöztess át egy alkalmazást a Figalára a Heroku, a Render, a Railway, a Fly.io, a Vercel, a Netlify, a Coolify, a Koyeb, a Deno Deploy, a Val Town, a Lovable vagy a Bolt platformról: útmutató platformonként, a kompatibilitási jelentés, a változók, a Postgres-adatbázis a sorok számának ellenőrzésével, és a domain átállítása.
nav: Költöztetés más platformról
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Költöztetés más platformról

A költöztetés hat lépésből áll. A felhasználóidat az utolsó lépésig a régi platform szolgálja ki:

1. Válaszd ki a forrásplatformot és a repót.
2. Olvasd el a **kompatibilitási jelentést**: mi kötődik a kódban a régi platformhoz, és mi váltja ki a Figalán.
3. Illeszd be a változókat.
4. Másold át a Postgres-adatbázist. A Figala minden táblánál összehasonlítja a sorok számát.
5. Ellenőrizd az alkalmazást a Figala-címén.
6. Állítsd át a domaint, csak a jóváhagyásod után.

Az irányítópulton ez a szervezeted **Költöztetés** oldala (Első lépések → Költöztetéssel). Az alábbiak mindegyike
az [API-val](/docs/api) is működik, így egy ügynök is el tudja végezni ugyanezt.

## Útmutató platformonként

Mindegyik útmutató sorról sorra megfelelteti a régi platform konfigurációját a `figala.toml` fájlnak, leírja, hogyan nyerd ki a változókat és az adatbázist,
és felsorolja, mi más vagy mi hiányzik a Figalán:

| Honnan | Mi költözik |
|---|---|
| [Heroku](migrate/heroku.md) | a `Procfile`, a config vars változók, a Heroku Postgres, a Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, környezeti változók, Render Postgres, időzített feladatok, lemezek |
| [Railway](migrate/railway.md) | `railway.json` vagy `railway.toml`, változók, Postgres, kötetek, cron-ütemezések |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, titkok, Managed Postgres, kötetek, ütemezett feladatok |
| [Vercel](migrate/vercel.md) | függvények, `vercel.json`, időzített feladatok, környezeti változók, egy Marketplace-adatbázis |
| [Netlify](migrate/netlify.md) | `netlify.toml`, függvények, űrlapok, ütemezett függvények, környezeti változók |
| [Coolify](migrate/coolify.md) | alkalmazások, Docker Compose-erőforrások, adatbázisok, ütemezett feladatok |
| [Koyeb](migrate/koyeb.md) | szolgáltatások, környezeti változók, egy Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | `Deno.serve` alkalmazások, Deno KV, `Deno.cron`, egy Prisma Postgres-adatbázis |
| [Val Town](migrate/val-town.md) | HTTP- és cron-valok, `std/sqlite`, `std/blob` |
| Lovable vagy Bolt | [Lovable-alkalmazás üzemeltetése](choose/lovable-app-hosting.md) |
| Docker Compose-fájl bármilyen szerveren | [Telepítés Docker Compose-fájlból](/docs/docker-compose) |

A listában nem szereplő platformokról is ugyanez a három parancs működik: `npx figala deploy` a mappában, `figala env push .env` a
változókhoz, és `figala db shell -- -f dump.sql` egy Postgres-dumphoz.

## A kompatibilitási jelentés

A Figala beolvassa a repót, és felsorolja, mi nem fog ugyanúgy működni a régi platformon kívül. Minden találatnál szerepel a
minta, a fájlok és a helyettesítő megoldás:

| Találat | Helyettesítés a Figalán |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | A `pg` csomag a `DATABASE_URL` változóval, egy Valkey-adatbázis a `REDIS_URL` változóval, fájltár bármilyen S3-klienssel |
| `@vercel/analytics`, `@vercel/speed-insights` | Csak a Vercelen mérnek: távolítsd el őket, vagy telepítsd az Umami-sablont |
| `export const runtime = 'edge'` | Töröld a sort: a Figala Node-ot futtat, az útvonal ugyanúgy működik |
| `vercel.json` átirányítások, átírások, fejlécek | A keretrendszer sajátja (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| `vercel.json` időzített feladatok | Időzített feladatot futtató szolgáltatás a `figala.toml` fájlban |
| `api/` függvények (Vercel, Next.js nélkül), `netlify/functions/` | Az alkalmazás útvonalai vagy egy külön szolgáltatás |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; az űrlapot az alkalmazás kezeli, a levél [app-levélként](/docs/email) megy ki |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Szolgáltatások és adatbázisok a [`figala.toml`](/docs/figala-toml) fájlban |
| `docker-compose.yml` | A Figala átalakítja neked `figala.toml` fájllá: [Telepítés Docker Compose-fájlból](/docs/docker-compose) |
| `process.env.VERCEL_URL` és más platformváltozók | A saját változód vagy a szolgáltatás címe |

Indíts jelentést egy olyan repóból, amely a szervezeted GitHub-telepítésében szerepel (a Figala csak olvassa):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Vagy küldd el magukat a fájlokat (`files`: útvonal → tartalom, legfeljebb 300 fájl és 2 MB), például egy olyan helyi mappából,
amely nincs fent a GitHubon. A jelentést bármikor újra lekérheted a `GET /v1/imports/{id}/report` hívással; a találatok a
`findings` mezőben vannak, mindegyikben `id`, `rule`, `severity` (`warning` vagy `info`), `pattern`, `files` és `replacement` szerepel (angolul;
az irányítópult a te nyelveden mutatja).

## Változók

Illeszd be a régi platform `.env` fájlját egy szolgáltatásba a `POST /v1/imports/{id}/variables` hívással
(`{"service_id": "…", "env": "KEY=value\n…"}`). A Figala minden értéket titokként tárol. A régi platform saját változói
kimaradnak: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` és
`FIGALA_*`. A válasz a kulcsokat sorolja fel, az értékeket soha. A következő telepítés már ezekkel indul.

## Adatbázis

A Figala a `pg_dump` és a `pg_restore` segítségével másol át egy Postgres-adatbázist a projekt egyik Postgres-adatbázisába:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- A céladatbázisnak készen kell állnia. Az azonos nevű táblái felülíródnak, ezért friss adatbázisba másolj.
- A séma, az adatok, a szekvenciák, az indexek, a nézetek és a megszorítások átjönnek. A tulajdonosok és a jogosultságok nem:
  minden az adatbázis saját felhasználójáé lesz.
- Ha a forrás bővítményeket használ, előbb kapcsold be őket a céladatbázisban ([Adatbázisok](/docs/databases)).
- A régi adatbázisnak jelszóval fogadnia kell a kapcsolatokat az internet felől (a legtöbb szolgáltató ad ehhez kapcsolati
  sztringet).
- Az importálás a háttérben fut. A `GET /v1/imports/{id}` válaszában a `database.status` mutatja az állapotot: `queued`, `running`, majd `done`
  a táblák és a sorok számával mindkét oldalon, vagy `failed` a hibával. Ha egy táblában eltér a sorok száma, a tábla
  bekerül a listába, és az importálás sikertelennek számít.
- A Figala a kapcsolati sztringet titkosítva tárolja, és az importálás végén törli.

Ha a régi adatbázis nem érhető el az internet felől, készíts dumpot ott, ahol elérhető
(`pg_dump --no-owner --no-acl -f dump.sql …`), és töltsd be alagúton keresztül: `figala db shell -- -f dump.sql`.

A MariaDB, a Valkey és más adatbázisok másolása nem így működik: exportálj a régi szolgáltatónál, és importálj az
adatbázis saját eszközeivel.

## Előbb a figala.app cím, aztán a domain

Az alkalmazás a Figala-címén fut (`<service>--<project>.figala.app`), miközben a domaint továbbra is a régi platform szolgálja ki.
Ha ott már minden működik, add hozzá a domaint a szolgáltatáshoz, és módosítsd a rekordokat a
[Saját domainek](/docs/domains) oldal leírása szerint. Amíg ezt nem teszed meg, semmi sem költözik át.

## Leálló platformok

- A **Val Town** 2027. január 10-én leállítja a valok futtatását. Egy val kis Deno- vagy Node-alkalmazásként költözik a Figalára, a kezelőfüggvénye változatlan marad:
  [Költöztetés a Val Townról](migrate/val-town.md).
- A **Deno Deploy** 2027 áprilisában leáll. Az alkalmazásban megmarad a `Deno.serve`; a Deno KV egy szkripttel költözik Postgresbe:
  [Költöztetés a Deno Deployról](migrate/deno-deploy.md).

## Költöztetési jóváírás

Töltsd fel a régi szolgáltató utolsó számláját (PDF, legfeljebb 5 MB) a `PUT /v1/imports/{id}/invoice` hívással
(`content-type: application/pdf`, tulajdonosi vagy számlázási szerepkörrel). Miután egy Figala-adminisztrátor jóváhagyta, két havi díjat kapsz
jóváírásként: havi csomagnál 100% kedvezményt két hónapra, éves csomagnál két havi díjat az egyenlegedre. Ez szervezetenként
egyszer jár.

## Ügynökkel

Add oda az ügynöködnek a jelentést és ezt az oldalt, például így: „Olvasd el a figala.dev/docs/migrate oldalt, és végezd el ebben a repóban a Figala
kompatibilitási jelentésében szereplő módosításokat; a jelentés: `GET /v1/imports/<id>/report`.” Az irányítópulton ez a mondat
másolásra készen áll. A domain átállítása a te kezedben marad.
