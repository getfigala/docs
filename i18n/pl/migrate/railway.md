---
description: "Przenieś projekt z Railway do Figala: railway.json lub railway.toml jako figala.toml, zmienne, Postgres z Railway ze sprawdzeniem liczby wierszy, woluminy, cron, domena i różnice."
nav: Z Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Migracja z Railway

Projekt z Railway przenosi się do Figala usługa po usłudze: to samo polecenie startowe, to samo narzędzie do buildów (obie platformy używają Railpack), jedna baza danych
Postgres i jej zmienne.

Stara aplikacja obsługuje użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Tę stronę napisała Figala; to, co
mówi ona o Railway, pochodzi z dokumentacji samego Railway, przeczytanej 24 grudnia 2026 ([źródła](#sources)).

## 1. Napisz figala.toml

Railway odczytuje `railway.json` i `railway.toml` do 1 stycznia 2027; później liczy się tylko nowszy plik `.railway/railway.ts`. Jeśli i tak musisz
przepisać ten plik, oto czym staje się każdy klucz w Figala:

| W Railway | W `figala.toml` |
|---|---|
| usługa projektu | `[services.<name>]`; usługa publiczna dostaje `primary = true` |
| `build.buildCommand` | `build`, tylko jeśli wykryte polecenie nie jest właściwe |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | usługa z `type = "cron"`, `schedule` (UTC) i `command` |
| `deploy.numReplicas` | `replicas` |
| wolumin | `volume = { path = "/data", size = "1gb" }` |
| usługa Postgres | `[databases.db]` z `engine = "postgres"` |
| usługa Redis | `engine = "valkey"`, jeśli to jedyna baza danych, albo kontener Valkey obok Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: ta sama składnia, z nazwą nadaną przez ciebie bazie danych |
| sieć prywatna (`<service>.railway.internal`) | `<service>` jako nazwa hosta, wewnątrz projektu |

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

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie uruchom `npx figala deploy`. Tak jak w Railway, aplikacja nasłuchuje na `PORT`. Worker wymaga planu Pro; darmowy plan uruchamia jedną usługę
webową i jedno zadanie cron.

## 2. Przenieś zmienne

```bash
railway variable list --kv -s <service> > .env
```

Usuń z pliku `DATABASE_URL` i pozostałe adresy usług samego Railway: w Figala pochodzą one z własnych
zasobów projektu. Następnie:

```bash
figala env push .env
```

Każda wartość jest przechowywana jako sekret; w przypadku agenta służy do tego `set_env`. Kod, który odczytuje `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` lub `RAILWAY_GIT_COMMIT_SHA`, wymaga ustawienia własnej wartości. Po zakończeniu usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

Bazy danych w Railway są domyślnie prywatne. Na czas kopiowania dodaj **Public Access** w ustawieniach (Settings) usługi Postgres, w sekcji Networking;
adres znajdziesz wtedy w zmiennej `DATABASE_PUBLIC_URL`. Railway nalicza opłaty za ruch wychodzący z bazy. Po przełączeniu ponownie wyłącz ten
dostęp.

Figala kopiuje bazę danych za ciebie i porównuje liczbę wierszy w każdej tabeli po obu stronach. W panelu służy do tego strona
**Migration**; przez API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` to identyfikator raportu zgodności ([jak go rozpocząć](../migrate.md#the-compatibility-report)). Connection string jest
przechowywany w postaci zaszyfrowanej i usuwany po zakończeniu kopiowania.

Ręcznie:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` uruchamia `psql` z twojego komputera i łączy go z bazą danych w Figala przez tunel; niczego nie trzeba otwierać na
internet.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Na czas ostatecznego kopiowania przełącz starą aplikację w tryb tylko do odczytu lub tryb konserwacji
albo skopiuj bazę raz na potrzeby testów i ponownie tuż przed przełączeniem, do nowej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat, zanim ruch zostanie przeniesiony ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS zastąp rekord `CNAME` wskazujący na Railway tym, który wypisze Figala, a po przełączeniu usuń
rekord weryfikacyjny `TXT` samego Railway.

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co się różni

- **Stała cena zamiast opłat za zużycie.** Railway nalicza opłaty za pamięć, procesor, wolumin i ruch według zużycia. W Figala plan Pro kosztuje €12 miesięcznie
  bez VAT za projekt, razem z bazą danych, i ta kwota nie rośnie: po osiągnięciu limitu aplikacja zwalnia lub uruchamia się ponownie, a przy 80% dostajesz powiadomienie.
  [Figala a Railway](https://figala.dev/compare/railway) wylicza trzy obciążenia pozycja po pozycji, także tam, gdzie Railway jest tańszy.
- **Pamięć ma górną granicę.** Railway pozwala usłudze rosnąć wraz z obciążeniem. W Figala usługi projektu współdzielą pamięć planu: 1 GB w Pro,
  4 GB w Business. Dla aplikacji z krótkimi, wysokimi szczytami obciążenia lepsze może być rozliczanie według zużycia.
- **Jeden region**, Norymberga w Niemczech.
- **E-mail** jest częścią platformy: [e-mail aplikacji](../email.md) przez SMTP.
- **Agenci:** Figala ma [hostowany serwer MCP](../mcp.md) i CLI z wyjściem w formacie JSON; agent może wdrożyć aplikację, zanim ktokolwiek się zaloguje, a ty
  [przejmujesz aplikację](../claim.md) za pomocą linku.

## Dwa miesiące w formie środków na koncie

Na podstawie ostatniej faktury z Railway dostajesz równowartość dwóch miesięcy opłat Figala jako środki na koncie, raz na organizację: [jak ją
wysłać](../migrate.md#migration-credit).

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Railway do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/railway.md. Napisz
> figala.toml, wdróż aplikację i daj mi znać, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Przeczytane 24 grudnia 2026:

- [Infrastructure as Code, z informacją o końcu obsługi railway.json i railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Dokumentacja referencyjna Config as Code](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL w Railway](https://docs.railway.com/databases/postgresql)
- [Kontrole stanu i zmienna PORT](https://docs.railway.com/deployments/healthchecks)
- [Praca z domenami](https://docs.railway.com/networking/domains/working-with-domains)
- [Dokumentacja referencyjna zmiennych](https://docs.railway.com/variables/reference)
