---
description: Przenieś aplikację do Figala z Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt lub Val Town: raport zgodności z zamiennikiem dla każdego znaleziska, zmienne, baza danych Postgres ze sprawdzeniem liczby wierszy, adres figala.app i przełączenie domeny.
nav: Migracja z innej platformy
updated: 2026-12-23
source: migrate.md
source_hash: 1c3519169a3d260d
translation: machine
---
# Migracja z innej platformy

Migracja ma sześć kroków. Stara platforma obsługuje Twoich użytkowników aż do ostatniego z nich:

1. Wybierz platformę źródłową i repozytorium.
2. Przeczytaj **raport zgodności**: co w kodzie jest związane ze starą platformą, wraz z zamiennikiem w Figala.
3. Wklej zmienne.
4. Skopiuj bazę danych Postgres. Figala porównuje liczbę wierszy każdej tabeli.
5. Sprawdź aplikację pod jej adresem Figala.
6. Przełącz domenę, dopiero po Twoim zatwierdzeniu.

W panelu jest to strona **Migracja** Twojej organizacji (Rozpocznij → Przez migrację). Wszystko
poniżej działa też przez [API](/docs/api), więc agent może zrobić to samo.

## Raport zgodności

Figala czyta repozytorium i wypisuje, co poza starą platformą nie będzie działać tak samo. Każde znalezisko zawiera
wzorzec, pliki i zamiennik:

| Znalezisko | Zamiennik w Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Pakiet `pg` z `DATABASE_URL`, baza danych Valkey z `REDIS_URL`, magazyn plików z dowolnym klientem S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Mierzą tylko na Vercel: usuń je albo wdróż szablon Umami |
| `export const runtime = 'edge'` | Usuń tę linię: Figala uruchamia Node, trasa działa tak samo |
| Przekierowania, przepisywanie adresów i nagłówki w `vercel.json` | Własne mechanizmy frameworka (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Zadania cron w `vercel.json` | Usługa cron w `figala.toml` |
| Funkcje `api/` (Vercel, bez Next.js), `netlify/functions/` | Trasy aplikacji albo osobna usługa |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; formularz obsługiwany przez aplikację, wiadomość wysyłana przez [e-mail aplikacji](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Usługi i bazy danych w [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Konwertowany za Ciebie na `figala.toml`: [Wdrożenie z pliku Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` i inne zmienne platformy | Własna zmienna albo adres usługi |

Uruchom raport dla repozytorium z instalacji GitHub Twojej organizacji (Figala tylko je odczytuje):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Możesz też wysłać same pliki (`files`: ścieżka → zawartość, najwyżej 300 plików i 2 MB), na przykład z lokalnego folderu,
którego nie ma na GitHub. Raport możesz w każdej chwili odczytać ponownie przez `GET /v1/imports/{id}/report`; znaleziska są w
`findings`, a każde ma `id`, `rule`, `severity` (`warning` lub `info`), `pattern`, `files` i `replacement` (po angielsku;
panel pokazuje go w Twoim języku).

## Zmienne

Wklej plik `.env` ze starej platformy do usługi przez `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Każda wartość jest przechowywana jako sekret. Własne zmienne starej platformy
są pomijane: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` oraz
`FIGALA_*`. Odpowiedź zawiera listę kluczy, nigdy wartości. Następne wdrożenie uruchamia się już z nimi.

## Baza danych

Figala kopiuje bazę danych Postgres do bazy danych Postgres w projekcie za pomocą `pg_dump` i `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Docelowa baza musi być gotowa. Jej tabele o tych samych nazwach zostaną zastąpione, więc kopiuj do nowej, pustej bazy danych.
- Przenoszone są schemat, dane, sekwencje, indeksy, widoki i ograniczenia. Właściciele i uprawnienia nie są przenoszone:
  wszystko należy do własnego użytkownika bazy danych.
- Jeśli źródło używa rozszerzeń, najpierw włącz je w bazie docelowej ([Bazy danych](/docs/databases)).
- Stara baza danych musi przyjmować połączenia z internetu z użyciem hasła (większość dostawców ma do tego
  parametry połączenia w postaci adresu URL).
- Import działa w tle. `GET /v1/imports/{id}` pokazuje `database.status`: `queued`, `running`, a potem `done`
  z liczbą tabel i wierszy po obu stronach albo `failed` z błędem. Tabela, której liczba wierszy się różni, jest
  wymieniona na liście, a import uznaje się za nieudany.
- Adres URL połączenia jest przechowywany w postaci zaszyfrowanej i usuwany po zakończeniu importu.

MariaDB, Valkey i inne bazy danych nie są kopiowane w ten sposób: wyeksportuj dane u starego dostawcy i zaimportuj je
własnymi narzędziami danej bazy danych.

## Najpierw adres figala.app, potem domena

Aplikacja działa pod swoim adresem Figala (`<service>--<project>.figala.app`), a stara platforma nadal obsługuje domenę.
Gdy wszystko tam działa, dodaj domenę do usługi i zmień rekordy tak, jak opisuje strona
[Własne domeny](/docs/domains). Dopóki tego nie zrobisz, nic się nie przenosi.

## Z Val Town

Val Town przestaje uruchamiać vale 10 stycznia 2027; kod jest tylko do odczytu od 10 grudnia 2026
([ogłoszenie](https://blog.val.town/winding-down), 10 listopada 2026). Val przenosi się do Figala jako mała aplikacja Deno lub Node.
Handler zostaje bez zmian; nowa jest tylko linia, która go udostępnia.

**1. Pobierz kod.** Sklonuj każdy val za pomocą CLI `vt` od Val Town (`deno install -grAf jsr:@valtown/vt`, potem `vt clone <val>`)
albo użyj synchronizacji z GitHub. Importy z `https://esm.town/v/…` są ładowane z Val Town i przestaną działać razem z nim: skopiuj te pliki
do projektu.

**2. Udostępnij handler HTTP.** Plik HTTP vala eksportuje funkcję z `Request` do `Response` (aplikacja Hono eksportuje
`app.fetch`). Dodaj obok niego `main.ts` oraz `deno.json` z zadaniem startowym:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importy `npm:` i `jsr:` działają tak jak w Val Town. Wdróż folder poleceniem `figala deploy` (albo przez przesłanie plików w panelu);
build rozpoznaje `deno.json`. Samo Val Town zaleca na dłuższą metę Node, ponieważ własny hosting Deno również jest
wygaszany: ten sam handler działa w Node z `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Co zastępuje bibliotekę standardową Val Town:**

| W Val Town | W Figala |
|---|---|
| `std/sqlite` (libSQL) | [baza danych Postgres](/docs/databases) ze schematem przepisanym dla Postgres (zrzut SQLite nie ładuje się do Postgres bez zmian); albo pakiet `@libsql/client` z plikiem SQLite na [woluminie](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [magazyn plików](/docs/storage) z dowolnym klientem S3 |
| `std/email` (wysyłanie) | [e-mail aplikacji](/docs/email) przez SMTP; odbieranie e-maili pod adresem (`@valtown.email`) nie ma odpowiednika w Figala |
| Vale cron | usługa `cron` w [`figala.toml`](/docs/figala-toml): harmonogram jest w UTC, tak jak w Val Town; wywołaj handler z polecenia i samodzielnie przechowuj `lastRunAt`, jeśli val go używał |
| Zmienne środowiskowe | [zmienne](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` je odczytuje |

**4. Adres.** Adresu `*.val.run` nie można już skierować gdzie indziej (przekierowania Val Town można było ustawiać do
10 grudnia 2026). Webhooki i linki, które go używają, wymagają nowego adresu; własną domenę przenosi się tak, jak opisuje strona
[Własne domeny](/docs/domains). W planie darmowym aplikacja zasypia po 15 minutach bez żądań i budzi się przy
następnym.

## Środki za migrację

Prześlij ostatnią fakturę od starego dostawcy (PDF, najwyżej 5 MB) przez `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rola właściciela lub rozliczeniowa). Gdy administrator Figala ją zatwierdzi, otrzymasz równowartość opłat za dwa miesiące
jako środki: w planie miesięcznym 100% zniżki przez dwa miesiące, w planie rocznym opłaty za dwa miesiące na saldo. Przysługuje to raz na
organizację.

## Z agentem

Przekaż agentowi raport i tę stronę, na przykład: „Przeczytaj figala.dev/docs/migrate i wprowadź w tym repozytorium zmiany z raportu
zgodności Figala; raport jest pod `GET /v1/imports/<id>/report`.” W panelu to zdanie jest
gotowe do skopiowania. Przełączenie domeny pozostaje po Twojej stronie.
