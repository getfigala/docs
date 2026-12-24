---
description: Przenieś aplikacje z samodzielnie hostowanego serwera Coolify na Figala: zasoby jako usługi, Docker Compose, zmienne środowiskowe, baza danych Postgres, zaplanowane zadania, domena oraz kiedy zostać przy Coolify.
nav: Z Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Migracja z Coolify

Coolify uruchamia Twoje aplikacje na serwerze, który sam utrzymujesz. Po przejściu na Figala serwer, jego aktualizacje, kopie zapasowe i monitoring nie są już
Twoim zadaniem. Same aplikacje zmieniają się niewiele: Figala buduje ten sam Dockerfile, ten sam plik Compose i te same projekty Railpack.

Stara aplikacja obsługuje Twoich użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Tę stronę napisała Figala; to, co
mówi ona o Coolify, pochodzi z dokumentacji samego Coolify, przeczytanej 24 grudnia 2026 ([źródła](#sources)).

## 1. Napisz figala.toml

| W Coolify | W Figala |
|---|---|
| aplikacja z Git, budowana za pomocą Nixpacks lub Railpack | usługa; Railpack ją wykrywa, przeważnie bez konfiguracji |
| aplikacja z plikiem Dockerfile | ten sam `Dockerfile` |
| zasób Docker Compose | `figala init --from docker-compose.yml` zapisuje `figala.toml` ([Docker Compose](../docker-compose.md)) |
| gotowy obraz | `type = "image"` z dokładnym tagiem |
| Ports Exposes | `port` albo nasłuchiwanie na `PORT` |
| Pre-deployment command | `predeploy`: działa w nowym obrazie przed przełączeniem; Coolify uruchamia je w starym kontenerze |
| Post-deployment command | [zadanie jednorazowe](../cli.md#figala-job) |
| Scheduled Tasks | usługa z `type = "cron"`, `schedule` i `command`; harmonogram w Figala jest w UTC, a w Coolify zależy od strefy czasowej serwera |
| Persistent storage | `volume = { path = "/data", size = "1gb" }` albo [magazyn plików](../storage.md) |
| zasób Postgres | `[databases.db]` z `engine = "postgres"` |
| usługa instalowana jednym kliknięciem (n8n, Umami, …) | jeden z [szablonów](https://figala.dev/templates) albo jej obraz |

Kompletny przykład:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie uruchom `npx figala deploy`. Jeden projekt Figala to jedna aplikacja z jej usługami i jedną bazą danych; utwórz osobny projekt dla każdej aplikacji na serwerze.

## 2. Przenieś zmienne

Na stronie **Environment Variables** zasobu przełącz się na widok Developer: pokazuje on wszystkie wartości w formacie `.env`. Skopiuj je do
pliku `.env`. Zablokowanej wartości nie da się odczytać: weź ją ze źródła, z którego pochodzi, albo utwórz nową. Usuń adres bazy danych, bo w Figala
pochodzi on z własnej bazy danych projektu. Następnie:

```bash
figala env push .env
```

Każda wartość jest przechowywana jako sekret; w przypadku agenta służy do tego `set_env`. Kod, który odczytuje `COOLIFY_URL`, `COOLIFY_FQDN` lub zmienną `SERVICE_FQDN_…`, potrzebuje wartości ustawionej przez Ciebie. Na koniec usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

Masz dostęp do serwera, więc niczego nie trzeba otwierać. Przez SSH, z nazwą kontenera bazy danych:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` uruchamia `psql` z Twojego komputera i łączy go z bazą danych Figala przez tunel; niczego nie trzeba otwierać na
internet.

Potem porównaj liczbę wierszy w najważniejszych tabelach: `figala db query "select count(*) from users"`. Plik kopii zapasowej
utworzony przez Coolify jest w niestandardowym formacie (custom) programu `pg_dump`; `pg_restore --no-owner --no-acl -f dump.sql <file>` zamienia go na SQL.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Na czas ostatecznego kopiowania przełącz starą aplikację w tryb tylko do odczytu lub tryb
konserwacji albo skopiuj dane raz na potrzeby testów i ponownie tuż przed przełączeniem, do świeżej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat, zanim ruch zostanie przeniesiony ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS usuń rekord `A`, który wskazuje na Twój serwer, i ustaw `CNAME`, który wypisuje Figala. W przypadku domeny głównej zobacz
[domena główna (apex)](../domains.md#the-apex-domain-examplecom).

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Kiedy zostać przy Coolify

- **Wiele małych aplikacji na jednym serwerze:** serwer kosztuje tyle samo niezależnie od tego, ile aplikacji na nim działa. Dla agencji z dziesięcioma małymi stronami Coolify jest
  tańsze; [Figala a Coolify](https://figala.dev/compare/coolify) pokazuje liczby.
- **Potrzebujesz uprawnień roota**, surowych portów TCP lub UDP, GPU albo oprogramowania, które wymaga całej maszyny.
- **Lubisz prowadzić serwery**, a ktoś Cię zastępuje, gdy jesteś na urlopie.

Co Figala robi za Ciebie: aktualizacje systemu i bazy danych, kopie zapasowe z testem przywracania, certyfikaty, monitoring, izolacja
aplikacji od siebie za pomocą gVisor i dostarczanie poczty. Pro kosztuje €12 miesięcznie bez VAT za projekt.

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Coolify na Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/coolify.md. Napisz
> figala.toml, wdróż aplikację i powiedz mi, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Przeczytane 24 grudnia 2026:

- [Zmienne środowiskowe](https://coolify.io/docs/applications/configuration/environment-variables)
- [Konfiguracja ogólna: build packi, polecenia przed wdrożeniem i po wdrożeniu](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Kopie zapasowe](https://coolify.io/docs/databases/backups)
- [Zaplanowane zadania](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domeny](https://coolify.io/docs/core/networking/domains)
