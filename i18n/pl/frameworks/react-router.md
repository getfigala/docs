---
description: Wdróż aplikację React Router (tryb frameworka) na Figala: przetestowany figala.toml, baza danych, zmienne, limity i co zrobić, gdy coś pójdzie nie tak.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# Wdrażanie React Router (tryb frameworka) na Figala

Figala uruchamia twoją aplikację React Router jako serwer w UE, z opcjonalną bazą danych PostgreSQL, własnymi
domenami i e-mailem. Ten przewodnik sprawdzono z React Router 8.5 w dniu 2026-11-19.

## Wdrażanie

- **Z twojego folderu:** `npx figala deploy` (CLI pakuje folder bez `.env*`, `.git` i `node_modules`, wykonuje build
  i czeka, aż aplikacja zacznie działać na żywo). Bez konta i tak wdraża aplikację i wyświetla link do jej przejęcia.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z pomocą agenta AI:** poproś go, aby opublikował aplikację na Figala, i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy react-router --repo my-app`.

Figala wykonuje build za pomocą Railpack: wykrywa npm, pnpm, yarn lub bun na podstawie pliku lockfile, wersję Node z `engines.node`,
i uruchamia `install`, `build` oraz `start` z `package.json`. Aplikacja musi nasłuchiwać na porcie podanym w zmiennej `PORT`.

## Konfiguracja

Opcjonalny plik `figala.toml` w katalogu głównym repozytorium opisuje usługi, bazę danych i zmienne. Poniżej
znajduje się przetestowana konfiguracja szablonu:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (domyślny skrypt `start`) serwuje trasy renderowane po stronie serwera i zasoby klienta; odczytuje `PORT` i `HOST`.

Kontrola stanu (`health`) musi odpowiadać kodem 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.

## React Router na Figala

- **Renderowanie po stronie serwera:** pozostaw `ssr: true` w `react-router.config.ts`; loadery i akcje działają na Figala.
- **Trasa kontroli stanu:** trasa zasobu bez UI (plik `app/routes/health.ts` eksportujący `loader`, który zwraca JSON) to
  dobra kontrola stanu; dodaj ją do `app/routes.ts`.
- **Baza danych:** dodaj `[databases.db]` i odczytuj `process.env.DATABASE_URL` w loaderach i akcjach (w modułach działających tylko na serwerze).

## Zmienne środowiskowe

- Ustawiasz je poleceniem `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują
  zasoby projektu.
- Nowa zmienna jest sekretem (zamaskowanym, już nigdy niewyświetlanym), chyba że jej nazwa ma publiczny prefiks (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); zmienne z publicznym prefiksem są dostępne także podczas buildu, więc zmiana jednej z nich
  wymaga ponownego buildu (wynik o tym informuje).

## Limity

- **Żądania:** treść pojedynczego żądania może mieć najwyżej 100 MB, a odpowiedź musi się rozpocząć w ciągu 125 sekund (limit edge przed
  Figala). Długotrwałe operacje przesyłaj strumieniowo albo uruchamiaj jako zadanie (`figala job run`).
- **Build:** każdy build dostaje 2 vCPU i 2 GiB pamięci. Bardzo dużemu buildowi (duży bundle panelu administracyjnego, monorepo) może jej zabraknąć;
  komunikat o błędzie zawiera wtedy `build.oom`. Odchudź build lub go podziel.
- **Piaskownica:** aplikacje działają pod kontrolą gVisor. Surowe ICMP (ping) i Docker wewnątrz aplikacji nie są dostępne.
- **Pamięć:** pamięć z planu jest współdzielona przez usługi projektu (plan darmowy: 512 MB dla jednej aplikacji). Rozmiar usługi ustawisz w
  `figala.toml` (`size = "1gb"`).

## Ile to trwa

Szablon wdrożony z folderu zaczął działać na żywo po około 4 minutach przy buildzie od zera (11-19).

## Gdy coś się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na `localhost` zamiast na `0.0.0.0`, brakuje skryptu `start`, ścieżka
  kontroli stanu nie istnieje albo brakuje zmiennej potrzebnej podczas buildu.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
