---
description: Wdrażanie aplikacji Next.js na Figala z PostgreSQL i Drizzle: przetestowany figala.toml, migracje, zmienne, limity oraz co zrobić, gdy coś się nie powiedzie.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Wdrażanie Next.js na Figala

Figala uruchamia twoją aplikację Next.js jako serwer w UE, z opcjonalną bazą danych PostgreSQL, własnymi
domenami i e-mailem. Ten przewodnik sprawdzono z Next.js 16.4 w dniu 2026-11-19.

## Wdrażanie

- **Z folderu:** `npx figala deploy` (CLI pakuje folder bez `.env*`, `.git` i `node_modules`, wykonuje build
  i czeka, aż aplikacja zacznie działać na żywo). Bez konta i tak wdraża aplikację i wyświetla link do jej przejęcia.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z agentem AI:** poproś go o udostępnienie aplikacji online na Figala i przekaż mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy nextjs --repo my-app` tworzy twoje repozytorium z szablonu Next.js + Drizzle.

Figala wykonuje build za pomocą Railpack: rozpoznaje npm, pnpm, yarn lub bun na podstawie pliku lockfile, wersję Node na podstawie `engines.node`
i uruchamia `install`, `build` i `start` z `package.json`. Aplikacja musi nasłuchiwać na porcie podanym w zmiennej `PORT`.

## Konfiguracja

Opcjonalny plik `figala.toml` w katalogu głównym repozytorium opisuje usługi, bazę danych i zmienne. Poniższy
plik to przetestowana konfiguracja szablonu:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`next start` (domyślny skrypt `start`) nasłuchuje na `PORT`; `output: "standalone"` nie jest potrzebne.

Kontrola stanu (`health`) musi zwracać 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.

## Next.js na Figala

- **Server Actions i wdrożenia:** Figala ustawia `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` raz dla każdej usługi (taki sam w
  każdym buildzie) i `NEXT_DEPLOYMENT_ID` dla każdego buildu, dzięki czemu Server Actions działają między kolejnymi wdrożeniami i instancjami.
- **Renderowanie dynamiczne:** Next.js 16 domyślnie renderuje statycznie. Strona, która odczytuje bazę danych w momencie żądania, musi
  to jawnie włączyć, na przykład przez `await connection()` z `next/server` przed zapytaniem; w przeciwnym razie build odczyta
  bazę danych tylko raz.
- **Obrazy:** `next/image` optymalizuje obrazy na serwerze (za pomocą sharp); zoptymalizowane obrazy wliczają się do pamięci i
  tymczasowej przestrzeni dyskowej aplikacji.
- **ISR z więcej niż jedną instancją:** domyślna pamięć podręczna jest osobna dla każdej instancji. Przy `replicas > 1` (w planie Business domyślnie
  2) użyj współdzielonej pamięci podręcznej (usługi Valkey i handlera pamięci podręcznej) albo ustaw `replicas = 1`.
- **Migracje:** umieść je w `predeploy` (`npm run db:migrate` dla Drizzle, `npx prisma migrate deploy` dla Prisma):
  uruchamiają się raz na wdrożenie, z nowym obrazem, przed przełączeniem ruchu; jeśli się nie powiodą, ruch nadal
  obsługuje stara wersja.

## Zmienne środowiskowe

- Ustawiasz je poleceniem `figala env set KEY=value` lub przez `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują
  zasoby projektu.
- Nowa zmienna jest sekretem (zamaskowana, nigdy więcej niewyświetlana), chyba że jej nazwa ma publiczny prefiks (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); zmienne z publicznym prefiksem są dostępne także podczas buildu, więc zmiana takiej zmiennej
  wymaga ponownego buildu (informuje o tym wynik).

## Limity

- **Żądania:** treść pojedynczego żądania może mieć najwyżej 100 MB, a odpowiedź musi się rozpocząć w ciągu 125 sekund (edge przed
  Figala). Wyniki długich operacji przesyłaj strumieniowo albo uruchamiaj je jako zadanie (`figala job run`).
- **Build:** każdy build dostaje 2 vCPU i 2 GiB pamięci. Bardzo duży build (duży bundle panelu administracyjnego, monorepo) może wyczerpać tę pamięć;
  błąd zawiera wtedy `build.oom`. Odchudź build albo go podziel.
- **Piaskownica:** aplikacje działają pod gVisor. Surowe ICMP (ping) i Docker wewnątrz aplikacji nie są dostępne.
- **Pamięć:** pamięć z planu jest współdzielona przez usługi projektu (plan darmowy: 512 MB na jedną aplikację). Rozmiar usługi ustawisz w
  `figala.toml` (`size = "1gb"`).

## Ile to trwa

Szablon (Next.js 16 + Drizzle + PostgreSQL) zaczął działać na żywo, wdrożony z folderu, po 6 minutach przy zimnym buildzie (11-19); kolejne buildy ponownie wykorzystują pamięć podręczną.

## Gdy coś się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na `localhost` zamiast na `0.0.0.0`, brakuje skryptu `start`, ścieżka
  kontroli stanu nie istnieje albo brakuje zmiennej potrzebnej podczas buildu.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
