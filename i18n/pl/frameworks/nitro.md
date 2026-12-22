---
description: Wdróż serwer Nitro na Figala: przetestowany figala.toml, baza danych, zmienne, limity i co zrobić, gdy coś pójdzie nie tak.
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Wdrażanie Nitro na Figala

Figala uruchamia twoją aplikację Nitro jako serwer w UE, z opcjonalną bazą danych PostgreSQL, własnymi
domenami i e-mailem. Ten przewodnik sprawdzono z Nitro 2.13 w dniu 2026-11-19.

## Wdrożenie

- **Z twojego folderu:** `npx figala deploy` (CLI pakuje folder bez `.env*`, `.git` i `node_modules`, buduje
  go i czeka, aż aplikacja zacznie działać). Bez konta wdrożenie i tak się odbywa, a CLI wypisuje link do przejęcia aplikacji.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  wdraża aplikację, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z twoim agentem AI:** poproś go, żeby opublikował aplikację online na Figala, i przekaż mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy nitro --repo my-app`.

Figala buduje za pomocą Railpack: wykrywa npm, pnpm, yarn lub bun na podstawie pliku lockfile, wersję Node na podstawie `engines.node`,
i uruchamia `install`, `build` i `start` z `package.json`. Aplikacja musi nasłuchiwać na porcie podanym w zmiennej `PORT`.

## Konfiguracja

Opcjonalny plik `figala.toml` w katalogu głównym repozytorium opisuje usługi, bazę danych i zmienne. Poniżej
znajduje się przetestowana konfiguracja szablonu:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Bez presetu Nitro buduje dla `node-server`; serwerem jest `.output/server/index.mjs`. Odczytuje on `PORT` i nasłuchuje na wszystkich interfejsach; zmienna `HOST` jest opcjonalna (pomiar z 2026-11-19).

Kontrola stanu (`health`) musi odpowiadać kodem 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.

## Nitro na Figala

- **Preset Figala nie jest potrzebny:** domyślne wyjście `node-server` to właśnie to, co uruchamia Figala.
- **Przechowywanie danych:** dane w `useStorage()` Nitro z domyślnym sterownikiem pamięci są osobne dla każdej instancji i giną przy restarcie. Dla danych, które
  muszą przetrwać, użyj bazy danych projektu (`DATABASE_URL`), magazynu plików (`[buckets.<name>]` w `figala.toml`, zmienne `S3_*`)
  lub usługi Valkey.
- **Zadania zaplanowane:** gdy działa więcej niż jedna instancja, wybierz usługę cron Figala (`type = "cron"`, `schedule`, `command`) zamiast
  harmonogramu Nitro działającego w procesie (w planie Business usługa web domyślnie działa w 2 instancjach).

## Zmienne środowiskowe

- Ustawiasz je poleceniem `figala env set KEY=value` lub przez `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu.
- Nowa zmienna jest sekretem (jest maskowana i nigdy więcej nie jest wyświetlana), chyba że jej nazwa ma publiczny prefiks (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); zmienne z publicznym prefiksem są dostępne także w czasie buildu, więc zmiana jednej z nich
  wymaga ponownego buildu (wynik o tym informuje).

## Limity

- **Żądania:** treść pojedynczego żądania może mieć najwyżej 100 MB, a odpowiedź musi się zacząć w ciągu 125 sekund (edge przed
  Figala). Wyniki długich operacji przesyłaj strumieniowo albo uruchom je jako zadanie (`figala job run`).
- **Build:** każdy build dostaje 2 vCPU i 2 GiB pamięci. Bardzo dużemu buildowi (duży pakiet panelu administracyjnego, monorepo) może jej zabraknąć;
  błąd zawiera wtedy `build.oom`. Odchudź build albo go podziel.
- **Piaskownica:** aplikacje działają pod kontrolą gVisor. Surowe ICMP (ping) i Docker wewnątrz aplikacji nie są dostępne.
- **Pamięć:** pamięć z planu jest współdzielona przez usługi projektu (darmowy plan: 512 MB dla jednej aplikacji). Rozmiar usługi ustawiasz w
  `figala.toml` (`size = "1gb"`).

## Ile to trwa

Szablon wdrażany z folderu zaczął działać po około 4,5 minuty przy zimnym buildzie (11-19).

## Gdy coś pójdzie nie tak

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na `localhost` zamiast na `0.0.0.0`, brakuje skryptu `start`,
  ścieżka kontroli stanu nie istnieje albo brakuje zmiennej potrzebnej w czasie buildu.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
