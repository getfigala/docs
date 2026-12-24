---
description: Przenieś aplikację do Figala z Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable lub Bolt: przewodnik dla każdej platformy, raport zgodności, zmienne, baza danych Postgres ze sprawdzeniem liczby wierszy oraz przełączenie domeny.
nav: Migracja z innej platformy
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Migracja z innej platformy

Migracja składa się z sześciu kroków. Stara platforma obsługuje Twoich użytkowników aż do ostatniego z nich:

1. Wybierz platformę źródłową i repozytorium.
2. Przeczytaj **raport zgodności**: co w kodzie jest powiązane ze starą platformą, wraz z zamiennikiem w Figala.
3. Wklej zmienne.
4. Skopiuj bazę danych Postgres. Figala porównuje liczbę wierszy w każdej tabeli.
5. Sprawdź aplikację pod jej adresem w Figala.
6. Przełącz domenę, dopiero gdy to zatwierdzisz.

W panelu jest to strona **Migracja** Twojej organizacji (Rozpocznij → Przez migrację). Wszystko, co opisano
poniżej, działa też przez [API](/docs/api), więc agent może zrobić to samo.

## Przewodnik dla każdej platformy

Każdy przewodnik przekłada konfigurację starej platformy na `figala.toml` wiersz po wierszu, wyjaśnia, jak wyeksportować zmienne i bazę danych,
oraz wymienia, co w Figala działa inaczej lub czego brakuje:

| Z platformy | Co się przenosi |
|---|---|
| [Heroku](migrate/heroku.md) | `Procfile`, zmienne konfiguracyjne (config vars), Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, zmienne środowiskowe, Render Postgres, zadania cron, dyski |
| [Railway](migrate/railway.md) | `railway.json` lub `railway.toml`, zmienne, Postgres, woluminy, harmonogramy cron |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, sekrety, Managed Postgres, woluminy, zaplanowane zadania |
| [Vercel](migrate/vercel.md) | funkcje, `vercel.json`, zadania cron, zmienne środowiskowe, baza danych z Marketplace |
| [Netlify](migrate/netlify.md) | `netlify.toml`, funkcje, formularze, zaplanowane funkcje, zmienne środowiskowe |
| [Coolify](migrate/coolify.md) | aplikacje, zasoby Docker Compose, bazy danych, zaplanowane zadania |
| [Koyeb](migrate/koyeb.md) | usługi, zmienne środowiskowe, Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | aplikacje `Deno.serve`, Deno KV, `Deno.cron`, baza danych Prisma Postgres |
| [Val Town](migrate/val-town.md) | valy HTTP i cron, `std/sqlite`, `std/blob` |
| Lovable lub Bolt | [Hosting aplikacji Lovable](choose/lovable-app-hosting.md) |
| plik Docker Compose na dowolnym serwerze | [Wdrożenie z pliku Docker Compose](/docs/docker-compose) |

W przypadku platformy, której nie ma na liście, działają te same trzy polecenia: `npx figala deploy` w folderze, `figala env push .env` dla
zmiennych i `figala db shell -- -f dump.sql` dla zrzutu Postgres.

## Raport zgodności

Figala odczytuje repozytorium i wymienia, co poza starą platformą nie będzie działać tak samo. Każdy wykryty element ma podany
wzorzec, pliki i zamiennik:

| Wykryty element | Zamiennik w Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Pakiet `pg` z `DATABASE_URL`, baza danych Valkey z `REDIS_URL`, magazyn plików z dowolnym klientem S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Mierzą tylko w Vercel: usuń je albo wdróż szablon Umami |
| `export const runtime = 'edge'` | Usuń ten wiersz: Figala uruchamia Node, trasa działa tak samo |
| Przekierowania, przepisania i nagłówki w `vercel.json` | Mechanizmy samego frameworka (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Zadania cron w `vercel.json` | Usługa cron w `figala.toml` |
| Funkcje w `api/` (Vercel, bez Next.js), `netlify/functions/` | Trasy aplikacji lub osobna usługa |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; formularz obsługiwany przez aplikację, wiadomość wysyłana przez [e-mail aplikacji](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Usługi i bazy danych w [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Konwertowany za Ciebie na `figala.toml`: [Wdrożenie z pliku Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` i inne zmienne platformy | Własna zmienna lub adres usługi |

Uruchom raport dla repozytorium z instalacji GitHub Twojej organizacji (Figala tylko je odczytuje):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Możesz też wysłać same pliki (`files`: ścieżka → zawartość, najwyżej 300 plików i 2 MB), na przykład z lokalnego folderu,
którego nie ma na GitHub. Raport możesz w każdej chwili odczytać ponownie przez `GET /v1/imports/{id}/report`; wykryte elementy są w
`findings`, każdy z polami `id`, `rule`, `severity` (`warning` lub `info`), `pattern`, `files` i `replacement` (po angielsku;
panel pokazuje go w Twoim języku).

## Zmienne

Wklej `.env` ze starej platformy do usługi przez `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Każda wartość jest zapisywana jako sekret. Własne zmienne starej platformy
są pomijane: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` oraz
`FIGALA_*`. Odpowiedź zawiera listę kluczy, nigdy wartości. Następne wdrożenie uruchamia się już z nimi.

## Baza danych

Figala kopiuje bazę danych Postgres do bazy danych Postgres w projekcie za pomocą `pg_dump` i `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Docelowa baza danych musi być gotowa. Jej tabele o tych samych nazwach zostaną zastąpione, więc kopiuj do nowej, pustej bazy danych.
- Przenoszone są schemat, dane, sekwencje, indeksy, widoki i ograniczenia. Właściciele i uprawnienia nie są przenoszone:
  wszystko należy do własnego użytkownika bazy danych.
- Jeśli źródło używa rozszerzeń, najpierw włącz je w docelowej bazie danych ([Bazy danych](/docs/databases)).
- Stara baza danych musi przyjmować połączenia z internetu z użyciem hasła (większość dostawców ma do tego
  parametry połączenia w postaci connection string).
- Import działa w tle. `GET /v1/imports/{id}` pokazuje `database.status`: `queued`, `running`, a potem `done`
  z liczbą tabel i wierszy po obu stronach albo `failed` z błędem. Tabela, w której liczba wierszy się różni, jest
  wymieniona, a import jest uznawany za nieudany.
- Connection string jest przechowywany w postaci zaszyfrowanej i usuwany po zakończeniu importu.

Jeśli stara baza danych nie jest dostępna z internetu, wykonaj zrzut w miejscu, z którego jest dostępna
(`pg_dump --no-owner --no-acl -f dump.sql …`), i załaduj go przez tunel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey i inne bazy danych nie są kopiowane w ten sposób: wyeksportuj dane u starego dostawcy i zaimportuj je
własnymi narzędziami danej bazy danych.

## Najpierw adres figala.app, potem domena

Aplikacja działa pod swoim adresem w Figala (`<service>--<project>.figala.app`), a stara platforma nadal obsługuje domenę.
Gdy wszystko tam działa, dodaj domenę do usługi i zmień rekordy zgodnie z opisem na stronie
[Własne domeny](/docs/domains). Dopóki tego nie zrobisz, nic się nie przenosi.

## Platformy, które kończą działalność

- **Val Town** przestaje uruchamiać valy 10 stycznia 2027. Val przenosi się do Figala jako mała aplikacja Deno lub Node, a jego handler pozostaje bez zmian:
  [Migracja z Val Town](migrate/val-town.md).
- **Deno Deploy** kończy działanie w kwietniu 2027. Aplikacja zachowuje `Deno.serve`; Deno KV przenosi się do Postgres za pomocą skryptu:
  [Migracja z Deno Deploy](migrate/deno-deploy.md).

## Środki za migrację

Prześlij ostatnią fakturę od starego dostawcy (PDF, najwyżej 5 MB) przez `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rola właściciela lub rozliczeniowa). Gdy administrator Figala ją zatwierdzi, otrzymasz środki w wysokości opłat za dwa
miesiące: w planie miesięcznym 100% zniżki przez dwa miesiące, w planie rocznym opłaty za dwa miesiące dopisane do salda. Przysługuje to raz na
organizację.

## Z agentem

Przekaż agentowi raport i tę stronę, na przykład: „Przeczytaj figala.dev/docs/migrate i wprowadź w tym repozytorium zmiany z raportu
zgodności Figala; raport jest pod `GET /v1/imports/<id>/report`.” W panelu to zdanie jest
gotowe do skopiowania. Przełączenie domeny pozostaje po Twojej stronie.
