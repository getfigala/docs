---
description: Przenieś aplikację Next.js lub inną z Vercel do Figala: co zmienia się w kodzie, zmienne środowiskowe, baza danych Postgres, zadania cron, domena oraz co działa inaczej na stale działającym serwerze.
nav: Z Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Migracja z Vercel

Na Vercel twoje trasy działają jako funkcje; na Figala aplikacja to jeden stale działający serwer Node. Większość aplikacji Next.js można przenieść bez zmian w kodzie. Pracy
wymaga to, co zbudowano na własnych usługach Vercel.

Stara aplikacja obsługuje twoich użytkowników aż do ostatniego kroku, więc możesz przerwać w dowolnym momencie. Tę stronę napisał zespół Figala; to, co
mówi ona o Vercel, pochodzi z dokumentacji Vercel, według stanu z 24 grudnia 2026 ([źródła](#sources)).

## 1. Sprawdź kod

Uruchom [raport zgodności](../migrate.md#the-compatibility-report): odczytuje on repozytorium i wymienia każdy z poniższych elementów wraz z plikami.

| Na Vercel | Na Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | własny serwer frameworka; zobacz [przewodniki po frameworkach](../frameworks/README.md) |
| `export const runtime = "edge"` | usuń tę linię: trasa działa na Node |
| funkcje `api/` bez frameworka | trasy małego serwera (Express, Hono) |
| `crons` w `vercel.json` | usługa z `type = "cron"`, `schedule` (UTC w obu przypadkach) i `command`; Vercel wywołuje ścieżkę, Figala uruchamia polecenie |
| `redirects`, `rewrites`, `headers` w `vercel.json` | własne ustawienia frameworka (`next.config`) |
| `maxDuration` | niepotrzebne: pierwszy bajt musi dotrzeć w ciągu 125 sekund, a zadanie może działać przez godzinę |
| `@vercel/postgres` | pakiet `pg` z `DATABASE_URL` |
| `@vercel/kv` | Valkey z `REDIS_URL` |
| `@vercel/blob` | [magazyn plików](../storage.md) z dowolnym klientem S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | usuń je lub wdróż szablon Umami |
| `VERCEL_URL`, `VERCEL_ENV` | twoja własna zmienna |
| wdrożenia podglądowe | [podglądy](../previews.md) dla każdego pull requesta, od planu Pro |

`figala.toml` dla aplikacji Next.js z codziennym zadaniem:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Następnie `npx figala deploy`. Szczegóły zawiera [przewodnik po Next.js](../frameworks/nextjs.md): obrazy, pamięć podręczna, tryb standalone.

## 2. Przenieś zmienne

```bash
vercel env pull .env --environment=production
```

Vercel nie zwraca wartości **sekretu**: w pliku jest w tym miejscu symbol zastępczy. Pobierz takie wartości tam, skąd pochodzą (Stripe, twój
dostawca poczty e-mail), albo utwórz nowe, co jest dobrą okazją do ich rotacji. Usuń też `DATABASE_URL` lub `POSTGRES_URL`, jeśli przenosisz bazę danych. Następnie:

```bash
figala env push .env
```

Każda wartość jest przechowywana jako sekret; w przypadku agenta służy do tego `set_env`. Wartości `NEXT_PUBLIC_*` są wbudowywane w kod przeglądarki: wymagają buildu, a `figala deploy` go wykonuje. Po zakończeniu usuń plik `.env`.

## 3. Skopiuj bazę danych Postgres

Od grudnia 2024 Vercel nie ma własnej bazy Postgres: twoja baza danych znajduje się w Neon, Supabase lub u innego dostawcy z Marketplace. Możesz ją tam
zostawić i przenieść tylko zmienną. Jeśli chcesz mieć ją obok aplikacji, użyj **bezpośredniego** adresu dostawcy, a nie adresu z pulą połączeń:

Figala kopiuje bazę danych za ciebie i porównuje liczbę wierszy w każdej tabeli po obu stronach. W panelu jest to strona
**Migration**; przez API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` to identyfikator raportu zgodności ([jak go uruchomić](../migrate.md#the-compatibility-report)). Parametry połączenia (connection string) są
przechowywane w postaci zaszyfrowanej i usuwane po zakończeniu kopiowania.

Kopia jest migawką: wiersze zapisane w starej bazie danych po jej wykonaniu nie zostaną przeniesione. Na czas ostatecznego kopiowania przełącz starą aplikację w tryb tylko do odczytu lub tryb
konserwacji albo skopiuj raz na potrzeby testów i ponownie tuż przed przełączeniem, do nowej, pustej bazy danych. Jeśli stara baza danych używa rozszerzeń
(`pgvector`, `postgis`), najpierw wymień je w `figala.toml` ([Bazy danych](../databases.md#postgres-only)).

## 4. Sprawdź, a potem przełącz domenę

Aplikacja działa najpierw pod adresem `<project>.figala.app`. Gdy wszystko tam działa:

```bash
figala domains add www.example.com --migration
```

`--migration` przygotowuje certyfikat przed przeniesieniem ruchu ([przenoszenie działającej domeny](../domains.md#moving-a-live-domain-without-downtime)). U swojego dostawcy DNS zastąp rekord `CNAME` Vercel, albo jego rekord `A` w przypadku domeny głównej, tym, co wypisze Figala. Jeśli serwery nazw domeny należą
do Vercel, najpierw przenieś strefę do dostawcy DNS: Figala nie prowadzi stref DNS.

Zachowaj starą aplikację przez kilka dni. Aby wrócić, ponownie skieruj rekord na stary adres.

## Co jest inne

- **Serwer, a nie funkcje.** Pamięć jest zachowywana między żądaniami, połączenia WebSocket działają, a w płatnym planie nie ma zimnego startu. Proces,
  w którym wycieka pamięć, też da się zauważyć: po osiągnięciu limitu uruchamia się ponownie.
- **Brak sieci edge dla twojego kodu.** Żądania docierają przez edge Cloudflare; kod działa w jednym miejscu, w Norymberdze w Niemczech.
- **Stała cena za projekt, a nie za miejsce w zespole.** Pro kosztuje €12 miesięcznie bez VAT, z bazą danych w cenie.
  [Figala a Vercel](https://figala.dev/compare/vercel) zawiera wyliczenie trzech obciążeń pozycja po pozycji, również tam, gdzie Vercel jest tańszy.
- **Darmowy plan dopuszcza użytek komercyjny.** Plan Hobby w Vercel jest przeznaczony do użytku osobistego, niekomercyjnego.

## Środki za dwa miesiące

Na podstawie ostatniej faktury z Vercel otrzymasz środki w wysokości dwóch miesięcy opłat Figala, raz na organizację: [jak ją
wysłać](../migrate.md#migration-credit).

## Z agentem AI

Wklej to do Claude Code, Codex, Cursor lub innego agenta, w repozytorium aplikacji:

<!-- prompt -->

> Przenieś tę aplikację z Vercel do Figala. Najpierw przeczytaj https://figala.dev/agents.md i https://figala.dev/docs/migrate/vercel.md. Napisz
> figala.toml, wdróż aplikację i powiedz mi, zanim skopiujesz bazę danych lub zmienisz DNS.

<!-- /prompt -->

## Źródła

Stan z 24 grudnia 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Wrażliwe zmienne środowiskowe](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres na Vercel](https://vercel.com/docs/postgres)
- [Zadania cron](https://vercel.com/docs/cron-jobs)
- [Czas działania funkcji](https://vercel.com/docs/functions/configuring-functions/duration)
- [Systemowe zmienne środowiskowe](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Dodawanie domeny](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Warunki korzystania z usługi: plan Hobby](https://vercel.com/legal/terms)
