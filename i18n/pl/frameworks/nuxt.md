---
description: Wdróż aplikację Nuxt na Figala: przetestowany figala.toml, konfiguracja runtime, baza danych, zmienne, limity i co zrobić, gdy coś pójdzie nie tak.
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Wdrażanie Nuxt na Figala

Figala uruchamia twoją aplikację Nuxt jako serwer w UE, z opcjonalną bazą danych PostgreSQL, własnymi
domenami i e-mailem. Ten przewodnik sprawdzono z Nuxt 4.6 w dniu 2026-11-19.

## Wdrażanie

- **Z folderu:** `npx figala deploy` (CLI pakuje folder bez `.env*`, `.git` i `node_modules`, buduje
  i czeka, aż aplikacja zacznie działać). Bez konta i tak wdraża aplikację i wyświetla link do jej przejęcia.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`). Każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z agentem AI:** poproś go, aby umieścił aplikację online na Figala, i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy nuxt --repo my-app`.

Figala buduje za pomocą Railpack: wykrywa npm, pnpm, yarn lub bun na podstawie pliku lockfile, wersję Node z `engines.node`,
i uruchamia `install`, `build` i `start` z `package.json`. Aplikacja musi nasłuchiwać na porcie ze zmiennej `PORT`.

## Konfiguracja

Opcjonalny plik `figala.toml` w katalogu głównym repozytorium opisuje usługi, bazę danych i zmienne. Poniżej
znajduje się przetestowana konfiguracja szablonu:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

Nuxt buduje się z domyślnym presetem `node-server` z Nitro. Serwerem jest `.output/server/index.mjs`. Odczytuje on `PORT` i nasłuchuje na wszystkich interfejsach. `HOST` jest opcjonalny (aplikacja Nuxt bez tej zmiennej zaczęła działać 2026-11-19, szablon i tak ją ustawia).

Kontrola stanu (`health`) musi zwracać 2xx, gdy aplikacja jest gotowa. Do tego czasu żaden ruch nie jest przełączany na nową wersję.

## Nuxt na Figala

- **Konfiguracja runtime:** wartości `runtimeConfig` można nadpisać w czasie działania za pomocą zmiennych `NUXT_*`
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`). Zmienna `NUXT_PUBLIC_` jest też przekazywana do buildu.
- **Baza danych:** dodaj `[databases.db]` (`engine = "postgres"`) i odczytuj `process.env.DATABASE_URL` w trasach serwera
  (`server/api/*`), na przykład za pomocą Drizzle. Migracje umieść w `predeploy`.
- **Skrypt `postinstall`** (`nuxt prepare`) uruchamia się podczas buildu jak zwykle.

## Zmienne środowiskowe

- Ustaw je za pomocą `figala env set KEY=value` lub `set_env` (MCP). Odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu.
- Nowa zmienna jest sekretem (maskowana, nigdy więcej niewyświetlana), chyba że jej nazwa ma publiczny prefiks (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …). Zmienne z publicznym prefiksem są dostępne także podczas buildu, więc zmiana jednej z nich
  wymaga ponownego buildu (wynik o tym informuje).

## Limity

- **Żądania:** treść jednego żądania może mieć najwyżej 100 MB, a odpowiedź musi się rozpocząć w ciągu 125 sekund (edge przed
  Figala). Długą pracę przesyłaj strumieniowo albo uruchom ją jako zadanie jednorazowe (`figala job run`).
- **Build:** każdy build dostaje 2 vCPU i 2 GiB pamięci. Bardzo dużemu buildowi (duży bundle panelu administracyjnego, monorepo) może jej zabraknąć.
  Błąd zawiera wtedy `build.oom`. Odchudź build albo go podziel.
- **Piaskownica:** aplikacje działają pod gVisor. Surowe ICMP (ping) i Docker wewnątrz aplikacji nie są dostępne.
- **Pamięć:** pamięć z planu jest współdzielona przez usługi projektu (plan darmowy: 512 MB dla jednej aplikacji). Rozmiar usługi ustaw w
  `figala.toml` (`size = "1gb"`).

## Ile to trwa

Szablon wdrożony z folderu zaczął działać po około 5.5 minuty przy zimnym buildzie (11-19).

## Gdy coś pójdzie nie tak

- `figala deploy --json` zwraca przyczynę i poprawkę. Agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na `localhost` zamiast na `0.0.0.0`, brakuje skryptu `start`,
  ścieżka kontroli stanu nie istnieje albo brakuje zmiennej potrzebnej podczas buildu.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
