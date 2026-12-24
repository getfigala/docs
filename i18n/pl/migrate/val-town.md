---
description: Przenieś val z Val Town do Figala przed 10 stycznia 2027: pobierz kod, serwuj handler HTTP za pomocą Deno lub Node, zastąp std/sqlite, std/blob i std/email, zamień vale cron na usługi cron.
nav: Z Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Migracja z Val Town

Val Town przestaje uruchamiać vale 10 stycznia 2027; od 10 grudnia 2026 kod jest tylko do odczytu
([ogłoszenie](https://blog.val.town/winding-down), 10 listopada 2026). Val przenosi się do Figala jako mała aplikacja Deno lub Node.
Handler pozostaje bez zmian; nowy jest tylko wiersz, który go serwuje.

## 1. Pobierz kod

Sklonuj każdy val za pomocą CLI `vt` od Val Town (`deno install -grAf jsr:@valtown/vt`, a potem `vt clone <val>`)
albo użyj synchronizacji Val Town z GitHub. Importy z `https://esm.town/v/…` są ładowane z Val Town i przestaną działać razem z nim: skopiuj te pliki
do projektu.

## 2. Serwuj handler HTTP

Plik HTTP vala eksportuje funkcję, która przyjmuje `Request` i zwraca `Response` (aplikacja Hono eksportuje
`app.fetch`). Dodaj obok niego `main.ts` oraz `deno.json` z zadaniem startowym:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importy `npm:` i `jsr:` działają tak samo jak w Val Town. Wdróż folder poleceniem `figala deploy` (lub przesyłając go w panelu);
build rozpoznaje `deno.json`. Samo Val Town zaleca na dłuższą metę Node: zespół Deno utrzymuje środowisko uruchomieniowe do października 2027, a potem
kończy własne prace nad jego rozwojem, przy czym Deno pozostaje open source ([ogłoszenie](https://deno.com/blog/cloudflare)). Ten sam handler działa w Node z
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Zastąp bibliotekę standardową Val Town

| W Val Town | W Figala |
|---|---|
| `std/sqlite` (libSQL) | [baza danych Postgres](../databases.md) ze schematem przepisanym dla Postgres (zrzutu SQLite nie da się załadować do Postgres bez zmian); albo pakiet `@libsql/client` z plikiem SQLite na [woluminie](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [magazyn plików](../storage.md) z dowolnym klientem S3 |
| `std/email` (wysyłanie) | [e-mail aplikacji](../email.md) przez SMTP; odbieranie e-maili pod adresem (`@valtown.email`) nie ma odpowiednika w Figala |
| Vale cron | usługa `cron` w [`figala.toml`](../figala-toml.md): harmonogram jest w UTC, tak jak w Val Town; wywołaj handler z polecenia i samodzielnie przechowuj `lastRunAt`, jeśli val z niego korzystał |
| Zmienne środowiskowe | [zmienne](../variables.md) (`figala env set KEY=value`); odczytuje je `Deno.env.get` |

## 4. Przenieś adres

Adresu `*.val.run` nie można już skierować w inne miejsce (przekierowania Val Town można było ustawić do
10 grudnia 2026). Webhooki i linki, które go używają, wymagają nowego adresu; własną domenę przenosi się tak, jak opisano w sekcji
[Własne domeny](../domains.md). W planie darmowym aplikacja usypia po 15 minutach bez żądań i wybudza się przy
następnym.

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w folderze sklonowanego vala:

<!-- prompt -->

> Przenieś ten val z Val Town do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/val-town.md. Zachowaj
> handler, dodaj plik, który go serwuje, oraz figala.toml, wdróż aplikację i powiedz mi, które adresy trzeba zmienić.

<!-- /prompt -->

## Źródła

Odczytano 24 grudnia 2026:

- [Val Town kończy działalność](https://blog.val.town/winding-down) (10 listopada 2026), z datami
- [SQLite w bibliotece standardowej Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [Deno dołącza do Cloudflare](https://deno.com/blog/cloudflare) (9 października 2026), o przyszłości środowiska uruchomieniowego
