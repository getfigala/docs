---
description: Przenieś stronę lub aplikację z Netlify do Figala: netlify.toml, Netlify Functions i Forms, zmienne środowiskowe, funkcje uruchamiane według harmonogramu, baza danych, domena i różnice.
nav: Z Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Migracja z Netlify

Statyczną stronę przeniesiesz do Figala za pomocą dwóch linii konfiguracji. Aplikacja z częścią serwerową działa jako jeden stale uruchomiony serwer zamiast
funkcji. Funkcje, formularze i funkcje uruchamiane według harmonogramu wymagają niewielkiej zmiany w kodzie.

Stara aplikacja obsługuje użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Tę stronę napisała Figala; informacje
o Netlify pochodzą z dokumentacji samego Netlify, odczytanej 24 grudnia 2026 ([źródła](#sources)).

## 1. Sprawdź kod

Uruchom [raport zgodności](../migrate.md#the-compatibility-report): odczytuje on repozytorium i wypisuje każdy z poniższych elementów wraz z plikami.

| W Netlify | W Figala |
|---|---|
| `[build] command` | `build`, tylko jeśli wykryte polecenie nie jest właściwe |
| `[build] publish` statycznej strony | usługa z `type = "static"`; folder wyjściowy buildu jest rozpoznawany |
| `[build] base` | `root` |
| `netlify/functions/` | trasy aplikacji (route handlers w Next.js, Express, Hono) lub osobna usługa |
| `schedule` funkcji | usługa z `type = "cron"`, `schedule` (UTC w obu przypadkach) i `command`; limit 30 sekund znika |
| `netlify/edge-functions/` | middleware lub trasy w Node |
| `[[redirects]]`, `[[headers]]` | własne mechanizmy frameworka |
| Netlify Forms (`data-netlify="true"`) | trasa, która przyjmuje formularz i wysyła go przez [e-mail aplikacji](../email.md) |
| Netlify Blobs | [magazyn plików](../storage.md) z dowolnym klientem S3 |
| `URL`, `DEPLOY_PRIME_URL` | Twoja własna zmienna |

`figala.toml` dla statycznej strony:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Dla aplikacji z serwerem i zadaniem uruchamianym według harmonogramu:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie uruchom `npx figala deploy`. Usuń adapter Netlify używany przez framework (`@netlify/plugin-nextjs`, `@astrojs/netlify` i podobne) i użyj jego adaptera
Node; pokazują to [przewodniki po frameworkach](../frameworks/README.md).

## 2. Przenieś zmienne

```bash
netlify env:list --plain --context production > .env
```

Netlify nie zwraca wartości zmiennej oznaczonej jako sekret: pobierz takie wartości z ich pierwotnego źródła albo utwórz nowe. Następnie:

```bash
figala env push .env
```

Każda wartość jest przechowywana jako sekret; w przypadku agenta służy do tego `set_env`. Bez `--context production` Netlify zapisuje wartości z lokalnego środowiska deweloperskiego. Po zakończeniu usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

Jeśli Twoje dane są u innego dostawcy (Neon, Supabase), możesz je tam zostawić i przenieść tylko zmienną. W przypadku Netlify Database to polecenie pokazuje
connection string z hasłem:

```bash
netlify database status --branch production --show-credentials
```

Dokumentacja Netlify nie mówi, czy ten adres odpowiada spoza Netlify. Najpierw wypróbuj go za pomocą `psql`. Jeśli odpowiada:

Figala kopiuje bazę danych za Ciebie i porównuje liczbę wierszy w każdej tabeli po obu stronach. W panelu służy do tego strona
**Migracja**; przez API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` to identyfikator raportu zgodności ([jak go uruchomić](../migrate.md#the-compatibility-report)). Connection string jest
przechowywany w postaci zaszyfrowanej i usuwany po zakończeniu kopiowania.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie są przenoszone. Na czas ostatecznego kopiowania przełącz starą aplikację w tryb tylko do odczytu lub tryb konserwacji
albo skopiuj bazę raz na próbę i ponownie tuż przed przełączeniem, do nowej, pustej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat, zanim ruch zostanie przeniesiony ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS zastąp rekord `CNAME` wskazujący na `….netlify.app` rekordem, który wypisze Figala; w przypadku domeny głównej usuń rekord `A` `75.2.60.5`
i postępuj zgodnie z sekcją [domena główna (apex)](../domains.md#the-apex-domain-examplecom). Jeśli serwery nazw należą do Netlify, najpierw przenieś strefę do dostawcy DNS: Figala
nie prowadzi stref DNS.

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co się różni

- **Serwer, a nie funkcje:** WebSockety działają, pamięć zostaje zachowana między żądaniami, a żądanie nie jest przerywane po osiągnięciu limitu czasu funkcji;
  pierwszy bajt musi dotrzeć w ciągu 125 sekund.
- **Stała cena, bez kredytów.** Netlify rozlicza transfer, moc obliczeniową i żądania w kredytach. W Figala plan Pro kosztuje €12 miesięcznie bez VAT za projekt i obejmuje
  bazę danych, 2500 e-maili i 500 GB ruchu, bez opłat za przekroczenie limitów ([cennik](https://figala.dev/pricing.md)).
- **Jeśli masz tylko statyczną stronę**, darmowy plan Netlify może w zupełności wystarczyć: zatrzymuje się na 300 kredytach miesięcznie i serwuje treści z globalnej sieci.
  Figala serwuje pliki statyczne z Norymbergi przez edge Cloudflare.
- **Brak testów z podziałem ruchu (split testing), brak edytora wizualnego, brak usługi tożsamości.**

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Netlify do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/netlify.md. Napisz
> figala.toml, wdróż aplikację i daj mi znać, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Odczytano 24 grudnia 2026:

- [Konfiguracja oparta na plikach](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Zmienne środowiskowe](https://docs.netlify.com/build/environment-variables/get-started)
- [Wartości sekretów](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Funkcje uruchamiane według harmonogramu](https://docs.netlify.com/build/functions/scheduled-functions)
- [CLI Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [Zewnętrzny DNS](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Zmiany w cenniku, kwiecień 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
