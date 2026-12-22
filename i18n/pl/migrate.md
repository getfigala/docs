---
description: "Przenieś aplikację do Figala z Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt lub Val Town: raport zgodności z zamiennikiem dla każdego znaleziska, zmienne, baza danych Postgres ze sprawdzeniem liczby wierszy, adres figala.app i przełączenie domeny."
nav: Migracja z innej platformy
updated: 2026-12-21
source: migrate.md
source_hash: f3bd7ea6c06df176
translation: machine
---
# Migracja z innej platformy

Migracja ma sześć kroków. Stara platforma obsługuje twoich użytkowników aż do ostatniego z nich:

1. Wybierz platformę źródłową i repozytorium.
2. Przeczytaj **raport zgodności**: co w kodzie jest związane ze starą platformą, wraz z zamiennikiem w Figala.
3. Wklej zmienne.
4. Skopiuj bazę danych Postgres. Figala porównuje liczbę wierszy każdej tabeli.
5. Sprawdź aplikację pod jej adresem Figala.
6. Przełącz domenę, dopiero gdy to zatwierdzisz.

W panelu jest to strona **Migracja** twojej organizacji (Rozpocznij → Przez migrację). Wszystko
poniżej działa też przez [API](/docs/api), więc agent może zrobić to samo.

## Raport zgodności

Figala czyta repozytorium i wymienia to, co poza starą platformą nie będzie działać tak samo. Każde znalezisko ma
wzorzec, pliki i zamiennik:

| Znalezisko | Zamiennik w Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Pakiet `pg` z `DATABASE_URL`, baza danych Valkey z `REDIS_URL`, magazyn plików z dowolnym klientem S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Mierzą tylko na Vercel: usuń je albo wdróż szablon Umami |
| `export const runtime = 'edge'` | Usuń tę linię: Figala uruchamia Node, trasa działa tak samo |
| `vercel.json`: przekierowania, przepisania adresów, nagłówki | Własne mechanizmy frameworka (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| `vercel.json`: zadania cron | Usługa cron w `figala.toml` |
| Funkcje `api/` (Vercel, bez Next.js), `netlify/functions/` | Trasy aplikacji albo osobna usługa |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; formularz obsługiwany przez aplikację, poczta wysyłana przez [e-mail aplikacji](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Usługi i bazy danych w [`figala.toml`](/docs/figala-toml) |
| `process.env.VERCEL_URL` i inne zmienne platformy | Twoja własna zmienna albo adres usługi |

Uruchom raport z repozytorium w instalacji GitHub twojej organizacji (Figala tylko je czyta):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Możesz też wysłać same pliki (`files`: ścieżka → zawartość, najwyżej 300 plików i 2 MB), na przykład z lokalnego folderu,
którego nie ma na GitHub. Raport możesz w każdej chwili przeczytać ponownie przez `GET /v1/imports/{id}/report`; znaleziska są w
`findings`, każde z `id`, `rule`, `severity` (`warning` lub `info`), `pattern`, `files` i `replacement` (po angielsku;
panel pokazuje go w twoim języku).

## Zmienne

Wklej plik `.env` starej platformy do usługi przez `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Każda wartość jest zapisywana jako sekret. Własne zmienne starej platformy
są pomijane: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV`, a także
`FIGALA_*`. Odpowiedź wymienia klucze, nigdy wartości. Następne wdrożenie uruchamia się już z nimi.

## Baza danych

Figala kopiuje bazę danych Postgres do bazy danych Postgres projektu za pomocą `pg_dump` i `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Baza docelowa musi być gotowa. Jej tabele o tych samych nazwach są zastępowane, więc kopiuj do nowej bazy danych.
- Przenoszone są schemat, dane, sekwencje, indeksy, widoki i ograniczenia. Właściciele i uprawnienia nie są przenoszeni:
  wszystko należy do własnego użytkownika bazy danych.
- Jeśli źródło używa rozszerzeń, najpierw włącz je w bazie docelowej ([Bazy danych](/docs/databases)).
- Stara baza danych musi przyjmować połączenia z internetu z hasłem (większość dostawców ma do tego ciąg
  połączenia).
- Import działa w tle. `GET /v1/imports/{id}` pokazuje `database.status`: `queued`, `running`, a potem `done`
  z liczbą tabel i wierszy po obu stronach albo `failed` z błędem. Tabela, której liczba wierszy się różni, jest
  wymieniona, a import uznaje się za nieudany.
- Ciąg połączenia jest przechowywany w postaci zaszyfrowanej i usuwany po zakończeniu importu.

Bazy MariaDB, Valkey i inne nie są kopiowane w ten sposób: wyeksportuj dane u starego dostawcy i zaimportuj je
własnymi narzędziami danej bazy.

## Najpierw adres figala.app, potem domena

Aplikacja działa pod swoim adresem Figala (`<service>--<project>.figala.app`), a stara platforma nadal obsługuje domenę.
Gdy wszystko tam działa, dodaj domenę do usługi i zmień rekordy tak, jak opisuje to strona
[Własne domeny](/docs/domains). Dopóki tego nie zrobisz, nic nie zostaje przeniesione.

## Z Val Town

Val Town przestaje uruchamiać vale 10 stycznia 2027; kod jest tylko do odczytu od 10 grudnia 2026
([ogłoszenie](https://blog.val.town/winding-down), 10 listopada 2026). Val przenosi się do Figala jako mała aplikacja Deno
lub Node. Handler pozostaje bez zmian; nowa jest tylko linia, która go serwuje.

**1. Pobierz kod.** Sklonuj każdy val za pomocą CLI `vt` od Val Town (`deno install -grAf jsr:@valtown/vt`, potem `vt clone <val>`)
albo użyj synchronizacji Val Town z GitHub. Importy z `https://esm.town/v/…` są ładowane z Val Town i przestaną działać razem z nim: skopiuj te pliki
do projektu.

**2. Serwuj handler HTTP.** Plik HTTP vala eksportuje funkcję przyjmującą `Request` i zwracającą `Response` (aplikacja Hono eksportuje
`app.fetch`). Dodaj obok niego `main.ts` oraz `deno.json` z zadaniem startowym:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importy `npm:` i `jsr:` działają tak samo jak na Val Town. Wdróż folder poleceniem `figala deploy` (albo przez przesyłanie w panelu); build
rozpoznaje `deno.json`. Samo Val Town zaleca na dłuższą metę Node, bo własny hosting Deno również jest wygaszany:
ten sam handler działa na Node z `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Co zastępuje bibliotekę standardową Val Town:**

| Na Val Town | W Figala |
|---|---|
| `std/sqlite` (libSQL) | [baza danych Postgres](/docs/databases), ze schematem przepisanym dla Postgres (zrzut SQLite nie wczyta się do Postgres bez zmian); albo pakiet `@libsql/client` z plikiem SQLite na [woluminie](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [magazyn plików](/docs/storage) z dowolnym klientem S3 |
| `std/email` (wysyłanie) | [e-mail aplikacji](/docs/email) przez SMTP; odbieranie poczty na adres (`@valtown.email`) nie ma odpowiednika w Figala |
| Vale cron | usługa `cron` w [`figala.toml`](/docs/figala-toml): harmonogram jest w UTC, tak jak na Val Town; wywołaj handler z polecenia i sam przechowuj `lastRunAt`, jeśli val go używał |
| Zmienne środowiskowe | [zmienne](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` je odczytuje |

**4. Adres.** Adresu `*.val.run` nie można już skierować gdzie indziej (przekierowania Val Town można było ustawić do
10 grudnia 2026). Webhooki i linki, które go używają, potrzebują nowego adresu; własna domena przenosi się tak, jak opisuje
[Własne domeny](/docs/domains). W darmowym planie aplikacja zasypia po 15 minutach bez żądań i budzi się przy następnym żądaniu.

## Środki za migrację

Prześlij ostatnią fakturę od starego dostawcy (PDF, najwyżej 5 MB) przez `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rola właściciela lub rozliczeń). Gdy administrator Figala ją zatwierdzi, otrzymasz równowartość dwóch miesięcy opłat
w postaci środków: w planie miesięcznym 100% zniżki przez dwa miesiące, w planie rocznym opłaty za dwa miesiące na saldzie. Przysługuje to raz
na organizację.

## Z agentem

Daj swojemu agentowi raport i tę stronę, na przykład: „Przeczytaj figala.dev/docs/migrate i wprowadź w tym repozytorium zmiany
z raportu zgodności Figala; raport to `GET /v1/imports/<id>/report`.” Panel ma to zdanie gotowe do skopiowania. Przełączenie domeny
pozostaje po twojej stronie.
