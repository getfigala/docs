---
description: Wdróż stronę Astro z renderowaniem po stronie serwera na Figala: adapter Node, HOST, przetestowany figala.toml, limity i co zrobić, gdy coś się nie uda.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Wdrażanie Astro (renderowanie po stronie serwera) na Figala

Figala uruchamia twoją aplikację Astro jako serwer w UE, z opcjonalną bazą danych PostgreSQL, własnymi
domenami i e-mailem. Ten przewodnik sprawdzono z Astro 7.4 w dniu 2026-11-19.

## Wdrażanie

- **Z twojego folderu:** `npx figala deploy` (CLI pakuje folder bez `.env*`, `.git` i `node_modules`, wykonuje build
  i czeka, aż aplikacja zacznie działać). Bez konta i tak wdraża aplikację i wyświetla link do jej przejęcia.
- **Przez GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`). Każdy push do gałęzi
  wdraża aplikację, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z twoim agentem AI:** poproś go, żeby udostępnił aplikację online na Figala, i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy astro --repo my-app`.

Figala wykonuje build za pomocą Railpack: rozpoznaje npm, pnpm, yarn lub bun na podstawie pliku lockfile, wersję Node na podstawie `engines.node`,
i uruchamia `install`, `build` oraz `start` z `package.json`. Aplikacja musi nasłuchiwać na porcie ze zmiennej `PORT`.

## Konfiguracja

Opcjonalny plik `figala.toml` w katalogu głównym repozytorium opisuje usługi, bazę danych i zmienne. Poniższy
plik to przetestowana konfiguracja szablonu:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Przy `output: 'server'` i `@astrojs/node` w trybie `standalone` serwerem jest `dist/server/entry.mjs`; odczytuje on `PORT` i `HOST`. Ustaw `HOST = "0.0.0.0"` (w przeciwnym razie serwer w trybie standalone nasłuchuje na hoście z `astro.config.mjs`, który domyślnie nie jest osiągalny spoza kontenera).

Kontrola stanu (`health`) musi odpowiadać kodem 2xx, gdy aplikacja jest gotowa; do tego czasu żaden ruch nie jest przełączany na nową wersję.

## Astro na Figala

- **Adapter:** `@astrojs/node` z `mode: 'standalone'` (zobacz `astro.config.mjs`); ten przewodnik dotyczy renderowania
  po stronie serwera.
- **Zmienne:** zmienne `PUBLIC_` są przekazywane do buildu; pozostałe są odczytywane w czasie działania na serwerze
  (`import.meta.env` / `process.env` w kodzie serwerowym).
- **Baza danych:** dodaj `[databases.db]` i odczytuj `process.env.DATABASE_URL` w endpointach serwerowych i w server islands.

## Zmienne środowiskowe

- Ustawiasz je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu.
- Nowa zmienna jest sekretem (zamaskowana, nigdy więcej niewyświetlana), chyba że jej nazwa ma publiczny prefiks (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …). Zmienne z publicznym prefiksem są dostępne także w czasie buildu, więc zmiana takiej zmiennej
  wymaga ponownego buildu (wynik o tym informuje).

## Limity

- **Żądania:** treść jednego żądania może mieć najwyżej 100 MB, a odpowiedź musi się rozpocząć w ciągu 125 sekund (edge przed
  Figala). Długie operacje przesyłaj strumieniowo albo uruchamiaj jako zadanie (`figala job run`).
- **Build:** każdy build dostaje 2 vCPU i 2 GiB pamięci. Bardzo dużemu buildowi (duży bundle panelu administracyjnego, monorepo) może zabraknąć pamięci;
  komunikat błędu zawiera wtedy `build.oom`. Odchudź build albo go podziel.
- **Piaskownica:** aplikacje działają pod gVisor. Surowe ICMP (ping) i Docker wewnątrz aplikacji nie są dostępne.
- **Pamięć:** pamięć z planu jest współdzielona przez usługi projektu (darmowy plan: 512 MB dla jednej aplikacji). Rozmiar usługi ustawisz w
  `figala.toml` (`size = "1gb"`).

## Ile to trwa

Szablon wdrożony z folderu zaczął działać po około 4,5 minuty przy zimnym buildzie (11-19).

## Gdy coś się nie uda

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na `localhost` zamiast na `0.0.0.0`, brakuje skryptu `start`, ścieżka
  kontroli stanu nie istnieje albo brakuje zmiennej potrzebnej w czasie buildu.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
