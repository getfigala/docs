---
description: Mutați un val din Val Town pe Figala înainte de 10 ianuarie 2027: obțineți codul, serviți handlerul HTTP cu Deno sau Node, înlocuiți std/sqlite, std/blob și std/email, transformați val-urile cron în servicii cron.
nav: De la Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Migrarea de la Val Town

Val Town încetează să ruleze val-uri la 10 ianuarie 2027; codul este doar în citire din 10 decembrie 2026
([anunț](https://blog.val.town/winding-down), 10 noiembrie 2026). Un val se mută pe Figala ca o mică aplicație Deno sau
Node. Handlerul rămâne așa cum este; doar linia care îl servește este nouă.

## 1. Obțineți codul

Clonați fiecare val cu CLI-ul `vt` al Val Town (`deno install -grAf jsr:@valtown/vt`, apoi `vt clone <val>`)
sau folosiți sincronizarea cu GitHub a acestuia. Importurile din `https://esm.town/v/…` se încarcă din Val Town și nu vor mai funcționa odată cu închiderea acestuia: copiați fișierele respective
în proiect.

## 2. Serviți handlerul HTTP

Fișierul HTTP al unui val exportă o funcție de la `Request` la `Response` (o aplicație Hono exportă
`app.fetch`). Adăugați `main.ts` lângă el și un `deno.json` cu un task de pornire:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importurile `npm:` și `jsr:` funcționează ca în Val Town. Implementați (deploy) folderul cu `figala deploy` (sau prin încărcarea din panoul de control);
procesul de build recunoaște fișierul `deno.json`. Val Town însuși recomandă Node pe termen lung: echipa Deno întreține runtime-ul până în octombrie 2027, apoi
își oprește propria dezvoltare, în timp ce Deno rămâne open source ([anunț](https://deno.com/blog/cloudflare)). Același handler rulează pe Node cu
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Înlocuiți biblioteca standard a Val Town

| În Val Town | Pe Figala |
|---|---|
| `std/sqlite` (libSQL) | o [bază de date Postgres](../databases.md), cu schema rescrisă pentru Postgres (un dump SQLite nu se încarcă în Postgres ca atare); sau pachetul `@libsql/client` cu un fișier SQLite pe un [volum](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [stocare de fișiere](../storage.md) cu orice client S3 |
| `std/email` (trimitere) | [e-mail al aplicației](../email.md) prin SMTP; primirea de e-mailuri la o adresă (`@valtown.email`) nu are echivalent pe Figala |
| Val-uri cron | un serviciu `cron` în [`figala.toml`](../figala-toml.md): programarea este în UTC, ca în Val Town; apelați handlerul din comandă și păstrați dumneavoastră `lastRunAt` dacă val-ul îl folosea |
| Variabile de mediu | [variabile](../variables.md) (`figala env set KEY=value`); `Deno.env.get` le citește |

## 4. Mutați adresa

O adresă `*.val.run` nu mai poate fi direcționată în altă parte (redirecționările Val Town au putut fi setate până la
10 decembrie 2026). Webhook-urile și linkurile care o folosesc au nevoie de noua adresă; un domeniu propriu se mută așa cum este descris în
[Domenii proprii](../domains.md). În planul gratuit, aplicația intră în repaus după 15 minute fără cereri și se reactivează la
următoarea cerere.

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în folderul val-ului clonat:

<!-- prompt -->

> Mută acest val din Val Town pe Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/val-town.md. Păstrează
> handlerul, adaugă fișierul care îl servește și figala.toml, implementează (deploy) aplicația și spune-mi ce adrese trebuie schimbate.

<!-- /prompt -->

## Surse

Consultate la 24 decembrie 2026:

- [Val Town își încetează activitatea](https://blog.val.town/winding-down) (10 noiembrie 2026), cu datele calendaristice
- [SQLite în biblioteca standard a Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [Deno se alătură Cloudflare](https://deno.com/blog/cloudflare) (9 octombrie 2026), pentru viitorul runtime-ului
