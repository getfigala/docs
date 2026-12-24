---
description: Przenieś aplikację z Heroku do Figala krok po kroku: Procfile jako figala.toml, zmienne konfiguracyjne, Heroku Postgres z kontrolą liczby wierszy, zadania Scheduler, domena i różnice.
nav: Z Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Migracja z Heroku

Aplikacja z Heroku przechodzi do Figala bez zmian: ten sam kod, uruchamiany tymi samymi poleceniami. `Procfile` staje się plikiem `figala.toml`,
zmienne konfiguracyjne przenosisz dwoma poleceniami, a bazę danych Postgres kopiuje Figala.

Stara aplikacja obsługuje użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Autorem tej strony jest Figala; informacje
o Heroku pochodzą z dokumentacji samego Heroku, odczytanej 24 grudnia 2026 ([źródła](#sources)).

## 1. Zamień Procfile na figala.toml

| W Heroku | W Figala |
|---|---|
| `web:` w pliku `Procfile` | usługa z `primary = true` i `start` |
| `worker:` i inne typy procesów | usługa z `type = "worker"` (plan Pro i wyższe) |
| `release:` | `predeploy` w usłudze web: uruchamia się raz przed przełączeniem, a jeśli się nie powiedzie, zostaje stara wersja |
| Heroku Scheduler | usługa z `type = "cron"`, `schedule` (UTC) i `command` |
| Heroku Postgres | `[databases.db]` z `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"`, jeśli to jedyna baza danych, albo kontener Valkey obok Postgres |
| Buildpacki | wykrywane przez [Railpack](https://railpack.com) na podstawie pliku lockfile albo Twój `Dockerfile` |
| `heroku-postbuild` w `package.json` | przenieś polecenie do skryptu `build` |
| Rozmiar dyno | `size` usługi; pamięć planu jest współdzielona przez usługi projektu |

Ten `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

staje się takim plikiem `figala.toml` w katalogu głównym repozytorium:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie uruchom `npx figala deploy`. Tak jak w Heroku, aplikacja nasłuchuje na `PORT`; powiąż ją z adresem `0.0.0.0`.

## 2. Przenieś zmienne

```bash
heroku config -a <app> -s > .env
```

Usuń z pliku `DATABASE_URL`, `REDIS_URL` i adresy pozostałych dodatków: w Figala pochodzą one z własnych zasobów
projektu. Następnie:

```bash
figala env push .env
```

Każda wartość jest zapisywana jako sekret; w przypadku agenta służy do tego `set_env`. Kod, który odczytuje `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` lub `DYNO`, wymaga Twojej własnej wartości. Na koniec usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

Heroku Postgres przyjmuje połączenia z zewnątrz przez SSL, z wyjątkiem Private Spaces i planów Shield. Pobierz adres:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala kopiuje bazę danych za Ciebie i porównuje liczbę wierszy w każdej tabeli po obu stronach. W panelu służy do tego strona
**Migration**; przez API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` to identyfikator raportu zgodności ([jak go rozpocząć](../migrate.md#the-compatibility-report)). Parametry połączenia (connection string) są
przechowywane w postaci zaszyfrowanej i usuwane po zakończeniu kopiowania.

Ręcznie lub z Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` uruchamia `psql` z Twojego komputera na bazie danych w Figala przez tunel; niczego nie trzeba otwierać na
internet.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Na czas ostatecznej kopii przełącz starą aplikację w tryb tylko do odczytu lub tryb konserwacji
albo skopiuj bazę raz na próbę i ponownie tuż przed przełączeniem, do nowej, pustej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat, zanim ruch zostanie przeniesiony ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS zastąp rekord `CNAME` wskazujący na `….herokudns.com` rekordem, który wypisze Figala. Heroku wymaga rekordu `ALIAS` lub `ANAME` dla domeny
głównej; czego wymaga Figala, opisuje sekcja [domena główna (apex)](../domains.md#the-apex-domain-examplecom).

Zachowaj starą aplikację jeszcze przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co się różni

- **Cena jest stała dla projektu.** Pro kosztuje €12 miesięcznie bez VAT za maksymalnie 3 usługi w 1 GB pamięci, razem z bazą
  danych. [Figala a Heroku](https://figala.dev/compare/heroku) wylicza trzy scenariusze pozycja po pozycji, także tam, gdzie Heroku jest tańsze.
- **Darmowy plan** obejmuje jedną usługę web, jedno zadanie cron i bazę danych Postgres bez podawania karty; aplikacja usypia po 15 minutach
  bez żądań.
- **Dysk:** system plików dyno jest kasowany przy każdym restarcie. W Figala usługa może mieć trwały `volume`, a na przesyłane pliki
  jest [magazyn plików](../storage.md).
- **E-mail** jest częścią platformy: [e-mail aplikacji](../email.md) zastępuje dodatek do wysyłki wiadomości transakcyjnych.
- **Jeden region**, Norymberga w Niemczech. W Heroku wybierasz między Stanami Zjednoczonymi a Europą.
- **Nie ma marketplace'u z dodatkami.** Usługa, z której korzystasz przez dodatek, nadal działa z własnym adresem i kluczem.
- Heroku ogłosiło w 2026, że nowe umowy Enterprise Account są dostępne tylko w ograniczonych przypadkach; dla klientów płacących
  kartą nie ogłosiło zmiany cen.

## Dwa miesiące w formie środków

Na podstawie ostatniej faktury z Heroku otrzymasz równowartość dwóch miesięcy opłat Figala jako środki na koncie, raz na organizację: [jak ją
wysłać](../migrate.md#migration-credit).

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Heroku do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/heroku.md. Napisz
> figala.toml, wdróż aplikację i daj mi znać, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Odczytane 24 grudnia 2026:

- [Polecenia Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Łączenie z Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Importowanie i eksportowanie baz danych Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [Procfile](https://devcenter.heroku.com/articles/procfile)
- [Faza release](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dyno: nietrwały system plików](https://devcenter.heroku.com/articles/dynos)
- [Własne nazwy domen](https://devcenter.heroku.com/articles/custom-domains)
- [Aktualne informacje o Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
