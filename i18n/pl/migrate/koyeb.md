---
description: Przenieś aplikację z Koyeb do Figala: usługi i porty jako figala.toml, zmienne środowiskowe, baza danych Postgres, domena oraz co zmieniło się w Koyeb w 2026 roku.
nav: Z Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Migracja z Koyeb

Koyeb dołączył do Mistral AI w lutym 2026 roku i ogłosił, że plan Starter znika dla nowych użytkowników, a istniejące organizacje zachowują
to, co mają. Jeśli chcesz przenieść aplikację webową i jej bazę danych Postgres, tak wygląda droga do Figala.

Stara aplikacja obsługuje użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Tę stronę napisała Figala; to, co
mówi ona o Koyeb, pochodzi z dokumentacji Koyeb przeczytanej 24 grudnia 2026 ([źródła](#sources)).

## 1. Napisz figala.toml

Koyeb przechowuje ustawienia usługi w swoim panelu, a nie w pliku, więc spisz je raz:

| W Koyeb | W `figala.toml` |
|---|---|
| Web Service | usługa z `primary = true` |
| Worker | `type = "worker"` (plan Pro i wyższe) |
| Build command, Run command | `build`, `start`; pomiń je tam, gdzie wykryte polecenie jest prawidłowe |
| `web:` w pliku `Procfile` | `start` |
| udostępniony port | `port` albo nasłuchiwanie na `PORT` |
| kontrola stanu HTTP | `health` |
| Volume | `volume = { path = "/data", size = "1gb" }` |
| Database Service | `[databases.db]` z `engine = "postgres"` |
| Secret | `figala env set KEY=value` |
| Autoskalowanie, więcej regionów | niedostępne: `replicas` to stała liczba, w jednym regionie |
| Instancje GPU | niedostępne |

Kompletny przykład:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie uruchom `npx figala deploy`. Dokumentacja Koyeb nie opisuje polecenia wykonywanego przed wdrożeniem ani zadań cron; w Figala są to `predeploy` oraz usługa z
`type = "cron"`.

## 2. Przenieś zmienne

W ustawieniach usługi (Settings), w sekcji **Environment variables and files**, otwórz **Bulk Edit**: pokazuje zmienne jako wiersze `NAME=VALUE`. Skopiuj
je do pliku `.env`. Wartość, która pochodzi z sekretu Koyeb, pokaże polecenie `koyeb secrets reveal <name>`. Pomiń adres
bazy danych, który w Figala pochodzi z własnej bazy danych projektu. Następnie:

```bash
figala env push .env
```

Każda wartość jest zapisywana jako sekret; w przypadku agenta służy do tego `set_env`. Kod, który odczytuje `KOYEB_PUBLIC_DOMAIN` lub `KOYEB_APP_NAME`, wymaga ustawienia własnej wartości. Po zakończeniu usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

Parametry połączenia (connection string) znajdziesz na karcie **Connection Details** usługi Database Service; ikona oka pokazuje hasło. Zachowaj `sslmode=require` na końcu.

Figala kopiuje bazę danych za Ciebie i porównuje liczbę wierszy w każdej tabeli po obu stronach. W panelu służy do tego strona
**Migration**; przez API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` to identyfikator raportu zgodności ([jak go rozpocząć](../migrate.md#the-compatibility-report)). Parametry połączenia są
przechowywane w postaci zaszyfrowanej i usuwane po zakończeniu kopiowania.

Ręcznie:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` uruchamia `psql` z Twojego komputera i łączy się z bazą danych Figala przez tunel; niczego nie trzeba otwierać na
internet.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Na czas ostatecznego kopiowania przełącz starą aplikację w tryb tylko do odczytu lub tryb
konserwacji albo skopiuj raz na próbę i ponownie tuż przed przełączeniem, do nowej, pustej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat, zanim ruch zostanie przeniesiony ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U dostawcy DNS zastąp rekord `CNAME` wskazujący na `….cname.koyeb.app` tym, który wypisze Figala.

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co się różni

- **Stała cena za projekt.** Pro kosztuje €12 miesięcznie bez VAT za maksymalnie 3 usługi w 1 GB pamięci, razem z bazą danych
  ([cennik](https://figala.dev/pricing.md)).
- **Darmowy plan** obejmuje jedną usługę webową, jedno zadanie cron i bazę danych Postgres bez karty, także do użytku komercyjnego; aplikacja usypia po 15
  minutach bez żądań.
- **Jeden region**, Norymberga w Niemczech, i brak GPU. Do serwowania modeli AI Koyeb nadal pasuje lepiej.
- **E-mail** jest częścią platformy: [e-mail aplikacji](../email.md) przez SMTP.

## Dwa miesiące w formie środków

Za ostatnią fakturę z Koyeb otrzymasz równowartość dwóch miesięcy opłat Figala w formie środków na koncie, raz na organizację: [jak ją
wysłać](../migrate.md#migration-credit).

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Koyeb do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/koyeb.md. Napisz
> figala.toml, wdróż aplikację i powiedz mi, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Przeczytane 24 grudnia 2026:

- [Koyeb dołącza do Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Zmienne środowiskowe](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build z Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Bazy danych](https://www.koyeb.com/docs/databases)
- [Dokumentacja Koyeb CLI](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domeny](https://www.koyeb.com/docs/run-and-scale/domains)
