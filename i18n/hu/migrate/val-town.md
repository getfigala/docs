---
description: Költöztess át egy valt a Val Townról a Figalára 2027. január 10. előtt: szerezd meg a kódot, szolgáld ki a HTTP-handlert Denóval vagy Node-dal, cseréld le az std/sqlite, std/blob és std/email modult, a cron valokból pedig legyen cron szolgáltatás.
nav: Val Townról
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Költözés a Val Townról

A Val Town 2027. január 10-én leállítja a valok futtatását; a kód 2026. december 10. óta csak olvasható
([bejelentés](https://blog.val.town/winding-down), 2026. november 10.). Egy val kis Deno- vagy Node-appként költözik
a Figalára. A handler változatlan marad; csak az a sor új, amelyik kiszolgálja.

## 1. Szerezd meg a kódot

Klónozd az egyes valokat a Val Town `vt` CLI-jével (`deno install -grAf jsr:@valtown/vt`, majd `vt clone <val>`),
vagy használd a GitHub-szinkronját. A `https://esm.town/v/…` címekről származó importok a Val Townról töltődnek be, és vele együtt leállnak: ezeket a fájlokat
másold be a projektbe.

## 2. Szolgáld ki a HTTP-handlert

Egy val HTTP-fájlja egy olyan függvényt exportál, amely `Request` objektumból `Response` objektumot készít (egy Hono-app az
`app.fetch` függvényt exportálja). Tegyél mellé egy `main.ts` fájlt, és egy `deno.json` fájlt egy start feladattal:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Az `npm:` és a `jsr:` importok ugyanúgy működnek, mint a Val Townon. Telepítsd a mappát a `figala deploy` paranccsal (vagy a dashboard feltöltésével); a
build felismeri a `deno.json` fájlt. Hosszú távra maga a Val Town is a Node-ot ajánlja: a Deno csapata 2027 októberéig tartja karban a futtatókörnyezetet, utána
a csapat saját fejlesztése leáll, a Deno pedig nyílt forráskódú marad ([bejelentés](https://deno.com/blog/cloudflare)). Ugyanez a handler Node-on a
`@hono/node-server` csomaggal fut (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Cseréld le a Val Town standard könyvtárát

| A Val Townon | A Figalán |
|---|---|
| `std/sqlite` (libSQL) | egy [Postgres-adatbázis](../databases.md), Postgresre átírt sémával (egy SQLite-dump változtatás nélkül nem tölthető be a Postgresbe); vagy a `@libsql/client` csomag egy [köteten](../figala-toml.md) lévő SQLite-fájllal (`file:/data/app.db`) |
| `std/blob` | [fájltár](../storage.md) bármelyik S3-klienssel |
| `std/email` (küldés) | [app-levél](../email.md) SMTP-n keresztül; az egy címre (`@valtown.email`) érkező levelek fogadásának nincs megfelelője a Figalán |
| Cron valok | egy `cron` szolgáltatás a [`figala.toml`](../figala-toml.md) fájlban: az ütemezés UTC szerinti, ahogy a Val Townon is; a handlert a parancsból hívd meg, és ha a val használta a `lastRunAt` értéket, azt magad tárold |
| Környezeti változók | [változók](../variables.md) (`figala env set KEY=value`); a `Deno.env.get` olvassa be őket |

## 4. Költöztesd át a címet

Egy `*.val.run` cím már nem irányítható máshová (a Val Town átirányításait 2026. december 10-ig lehetett
beállítani). Az ezt használó webhookoknak és linkeknek az új címre van szükségük; a saját domain a
[Saját domainek](../domains.md) oldalon leírt módon költözik. Az ingyenes csomagban az app 15 perc kérés nélküli idő után elalszik, és
a következő kérésre felébred.

## AI-ügynökkel

Illeszd be ezt a Claude Code-ba, a Codexbe, a Cursorba vagy egy másik ügynökbe, a klónozott val mappájában:

<!-- prompt -->

> Költöztesd át ezt a valt a Val Townról a Figalára. Először olvasd el a https://figala.dev/agents.md és a https://figala.dev/docs/migrate/val-town.md oldalt. Tartsd meg a
> handlert, add hozzá az azt kiszolgáló fájlt és a figala.toml fájlt, telepítsd, és mondd meg, mely címeknek kell megváltozniuk.

<!-- /prompt -->

## Források

Olvasva 2026. december 24-én:

- [A Val Town leáll](https://blog.val.town/winding-down) (2026. november 10.), a dátumokkal
- [SQLite a Val Town standard könyvtárában](https://docs.val.town/reference/std/sqlite/usage)
- [A Deno csatlakozik a Cloudflare-hez](https://deno.com/blog/cloudflare) (2026. október 9.), a futtatókörnyezet jövőjéről
