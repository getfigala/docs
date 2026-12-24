---
description: Przenieś aplikację z Fly.io do Figala: fly.toml jako figala.toml, sekrety, Managed Postgres przez fly mpg proxy, woluminy, zaplanowane zadania, domena i różnice.
nav: Z Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Migracja z Fly.io

Aplikacja na Fly.io to zwykle Dockerfile i `fly.toml`. Figala buduje ten sam Dockerfile; `fly.toml` staje się plikiem `figala.toml`, a
baza danych jest przenoszona przez własne proxy Fly.

Stara aplikacja obsługuje użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Tę stronę napisała Figala; to, co
mówi ona o Fly.io, pochodzi z dokumentacji Fly.io w stanie z 24 grudnia 2026 ([źródła](#sources)).

## 1. Zamień fly.toml na figala.toml

Jeśli pliku nie ma w repozytorium, zapisze go polecenie `fly config save -a <app>`.

| W `fly.toml` | W `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; plik o nazwie `Dockerfile` w katalogu głównym zostanie znaleziony bez tego |
| `[http_service] internal_port` | `port` albo pomiń to ustawienie i nasłuchuj na `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | po jednej usłudze na proces: proces webowy z `primary = true`, pozostałe z `type = "worker"` (plan Pro i wyższe) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, zaplanowane Machines | usługa z `type = "cron"`, `schedule` (UTC) i `command` |
| Managed Postgres | `[databases.db]` z `engine = "postgres"` |
| `<app>.internal` | nazwa usługi jako nazwa hosta, wewnątrz projektu |
| `primary_region`, `fly scale count` w większej liczbie regionów | niedostępne: jeden region, `replicas` dla większej liczby instancji |

Pełny przykład:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie `npx figala deploy`.

## 2. Przenieś zmienne

Fly pokazuje nazwę sekretu, nigdy jego wartość. Działająca aplikacja ma te wartości w swoim środowisku:

```bash
fly ssh console -a <app> -C printenv > .env
```

Zostaw w pliku tylko własne zmienne: usuń `FLY_*`, `PATH`, `HOME` i podobne, a także `DATABASE_URL`, która na Figala pochodzi z własnej
bazy danych projektu. Następnie:

```bash
figala env push .env
```

Każda wartość jest zapisywana jako sekret; w przypadku agenta służy do tego `set_env`. Kod, który odczytuje `FLY_REGION`, `FLY_APP_NAME` lub `PRIMARY_REGION`, potrzebuje wartości ustawionej przez ciebie albo można usunąć ten wiersz. Po zakończeniu usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

Managed Postgres od Fly nie jest dostępny z internetu, więc skopiuj bazę z własnego komputera. W jednym terminalu:

```bash
fly mpg proxy <cluster id>
```

Proxy nasłuchuje na `localhost:16380`. W drugim terminalu, z użytkownikiem, hasłem i nazwą bazy danych klastra:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` uruchamia `psql` z twojego komputera i łączy go z bazą danych Figala przez tunel; niczego nie trzeba otwierać na
internet.

W przypadku starszego, niezarządzanego Fly Postgres jest to `fly proxy 5432 -a <database app>`.

Następnie porównaj liczbę wierszy w najważniejszych tabelach: `figala db query "select count(*) from users"`.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Na czas ostatecznego kopiowania przełącz starą aplikację w tryb tylko do odczytu lub tryb konserwacji
albo skopiuj bazę raz na próbę i ponownie tuż przed przełączeniem, do świeżej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat, zanim ruch zostanie przeniesiony ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS usuń rekordy `A` i `AAAA` Fly dla tej nazwy i ustaw `CNAME`, który wypisuje Figala. W przypadku domeny głównej zobacz
[domena główna (apex)](../domains.md#the-apex-domain-examplecom).

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co jest inne

- **Jeden region.** Jeśli twoja aplikacja działa blisko użytkowników na kilku kontynentach, to jest to mocna strona Fly i Figala jej nie zastępuje. Figala
  działa w Norymberdze w Niemczech, za edge Cloudflare.
- **Stała cena zamiast opłat za zużycie.** Pro kosztuje €12 miesięcznie bez VAT za projekt, razem z bazą danych.
  [Figala a Fly.io](https://figala.dev/compare/fly) wylicza trzy obciążenia pozycja po pozycji, także tam, gdzie Fly.io jest tańsze.
- **Brak maszyny wirtualnej:** aplikacje działają jako kontenery pod gVisor. Nie ma dostępu przez `ssh` do aplikacji; [zadania jednorazowe](../cli.md#figala-job) uruchamiają polecenie
  z obrazem i zmiennymi wersji działającej na żywo.
- **Tylko HTTP, WebSocket i SSE** są przyjmowane z internetu: usługi korzystającej z surowego TCP lub UDP nie można przenieść.
- **Baza danych** ma w planie Pro przywracanie do punktu w czasie: do dowolnej sekundy z ostatnich 14 dni.

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Fly.io do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/fly-io.md. Napisz
> figala.toml, wdróż aplikację i powiedz mi, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Stan z 24 grudnia 2026:

- [Dokumentacja referencyjna fly.toml](https://docs.fly.io/reference/configuration)
- [Sekrety](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: tworzenie i łączenie](https://docs.fly.io/postgres/create-and-connect)
- [Planowanie zadań](https://docs.fly.io/blueprints/task-scheduling)
- [Własne domeny](https://docs.fly.io/networking/custom-domain)
