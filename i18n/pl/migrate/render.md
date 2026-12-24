---
description: Przenieś aplikację z Render do Figala: render.yaml jako figala.toml, zmienne środowiskowe, Render Postgres ze sprawdzeniem liczby wierszy, zadania cron, dyski, domena oraz różnice.
nav: Z Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Migracja z Render

Render i Figala opisują aplikację w ten sam sposób: usługi webowe, workery, zadania cron i baza danych Postgres, z poleceniem budowania,
poleceniem startowym i poleceniem wykonywanym przed wdrożeniem. Większość pliku `render.yaml` przenosi się wiersz po wierszu.

Stara aplikacja obsługuje użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Autorem tej strony jest Figala; informacje
o Render pochodzą z dokumentacji Render, odczytanej 24 grudnia 2026 ([źródła](#sources)).

## 1. Zamień render.yaml na figala.toml

| W `render.yaml` | W `figala.toml` |
|---|---|
| `type: web` | usługa z `primary = true` |
| `type: worker` | `type = "worker"` (od planu Pro wzwyż) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) i `command` |
| `type: pserv` (usługa prywatna) | `type = "worker"` z `port`: inne usługi mają do niej dostęp, internet nie |
| strona statyczna | `type = "static"` |
| `buildCommand` | `build`, tylko jeśli wykryte polecenie nie jest właściwe |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` z `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` z `engine = "postgres"` |
| `fromDatabase` | odwołanie `${{db.DATABASE_URL}}` |
| `envVars` z `sync: false` | `figala env set KEY=value` |
| `autoscaling` | niedostępne: `replicas` to stała liczba, od 0 do 10 |

Pełny przykład:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie uruchom `npx figala deploy`. Render oczekuje portu 10000, chyba że wskażesz inny; Figala ustawia `PORT`, więc odczytuj tę zmienną zamiast używać stałego
numeru i nasłuchuj na `0.0.0.0`.

## 2. Przenieś zmienne

Dokumentacja Render opisuje import pliku `.env`, ale nie opisuje eksportu: skopiuj wartości ze strony **Environment** usługi do
pliku `.env`. Pomiń adres bazy danych: w Figala pochodzi on z własnej bazy danych projektu. Następnie:

```bash
figala env push .env
```

Każda wartość jest przechowywana jako sekret; w przypadku agenta służy do tego `set_env`. Kod, który odczytuje `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` lub `RENDER_GIT_COMMIT`, wymaga ustawienia własnej wartości. Po zakończeniu usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

**Zewnętrzny URL** znajduje się na stronie Info bazy danych. Render domyślnie akceptuje połączenia z zewnątrz i odrzuca je bez SSL, więc zachowaj
`sslmode=require` na końcu; jeśli dozwolone adresy są ograniczone, zezwól na połączenie na czas kopiowania.

Figala kopiuje bazę danych za ciebie i porównuje liczbę wierszy w każdej tabeli po obu stronach. W panelu służy do tego
strona **Migration**; przez API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` to identyfikator raportu zgodności ([jak go uruchomić](../migrate.md#the-compatibility-report)). Ciąg połączenia jest
przechowywany w postaci zaszyfrowanej i usuwany po zakończeniu kopiowania.

Ręcznie:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` uruchamia `psql` z twojego komputera i łączy go z bazą danych Figala przez tunel; niczego nie trzeba otwierać na
internet.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Na czas ostatecznej kopii przełącz starą aplikację w tryb tylko do odczytu
lub tryb konserwacji albo wykonaj jedną kopię do testów i drugą tuż przed przełączeniem, do nowej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

Darmowa baza danych Render Postgres wygasa 30 dni po utworzeniu: skopiuj ją wcześniej. Darmowa baza danych Figala nie ma takiego
terminu.

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat przed przeniesieniem ruchu ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS zastąp `CNAME` wskazujący na `….onrender.com` rekordem, który wypisze Figala. W przypadku domeny głównej usuń rekord `A`
`216.24.57.1` i postępuj zgodnie z sekcją [domena główna (apex)](../domains.md#the-apex-domain-examplecom).

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co się różni

- **Cena dotyczy projektu, a nie usługi.** Pro kosztuje €12 miesięcznie bez VAT za maksymalnie 3 usługi w 1 GB pamięci, razem
  z bazą danych. W Render instancje, baza danych i ruch ponad limit planu to osobne pozycje.
  [Figala a Render](https://figala.dev/compare/render) wylicza trzy obciążenia pozycja po pozycji, także tam, gdzie Render jest tańszy.
- **Ruch nie jest rozliczany.** Przestrzeń robocza Hobby w Render obejmuje 5 GB, a każdy dodatkowy GB kosztuje $0.15.
- **Darmowy plan** obejmuje jedną usługę webową, jedno zadanie cron i bazę danych Postgres bez karty; aplikacja zasypia po 15 minutach
  bez żądań, tak jak darmowa usługa webowa Render.
- **Brak autoskalowania** i **jeden region**: Norymberga w Niemczech. Render ma regiony także w USA i w Azji.
- **E-mail** jest częścią platformy: [e-mail aplikacji](../email.md) przez SMTP, na portach, które są otwarte.

## Środki za dwa miesiące

Na podstawie ostatniej faktury z Render otrzymasz środki w wysokości dwóch miesięcy opłat za Figala, raz na organizację: [jak ją
przesłać](../migrate.md#migration-credit).

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Render do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/render.md. Napisz
> figala.toml, wdróż aplikację i powiadom mnie, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Odczytano 24 grudnia 2026:

- [Specyfikacja Blueprint](https://render.com/docs/blueprint-spec)
- [Zmienne środowiskowe](https://render.com/docs/configure-environment-variables)
- [Łączenie z Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Kopie zapasowe Render Postgres](https://render.com/docs/postgresql-backups)
- [Usługi webowe: port](https://render.com/docs/web-services)
- [Darmowe instancje](https://render.com/docs/free)
- [Własne domeny](https://render.com/docs/custom-domains)
- [Nowe plany przestrzeni roboczych](https://render.com/blog/better-pricing-for-fast-growing-teams)
