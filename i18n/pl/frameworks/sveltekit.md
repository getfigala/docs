---
description: Wdróż aplikację SvelteKit z renderowaniem po stronie serwera na serwerach w UE: adapter-node, przetestowany figala.toml, akcje formularzy za proxy, baza danych PostgreSQL, limity i co zrobić, gdy coś się nie powiedzie.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# Wdrażanie SvelteKit na Figala

Figala uruchamia Twoją aplikację SvelteKit jako serwer Node w UE, z opcjonalną bazą danych PostgreSQL, własnymi domenami i e-mailem.
Ten przewodnik sprawdzono ze SvelteKit 3.3 i adapter-node 6 na Node 24 w dniu 2026-11-19.

Darmowy plan obejmuje jedną aplikację z własną bazą PostgreSQL, bez karty; aplikacja usypia po 15 minutach bez żądań i wybudza się
przy następnym. Pro kosztuje €12 miesięcznie za projekt bez VAT: bez usypiania, z własną domeną i przywracaniem do dowolnej sekundy z ostatnich 14 dni
([cennik](https://figala.dev/pricing.md)).

## Wdrożenie

- **Z Twojego folderu:** `npx figala deploy`. CLI pakuje folder bez `.env*`, `.git` i zainstalowanych pakietów, buduje go i
  czeka, aż aplikacja zacznie działać. Bez konta również ją wdraża i wypisuje link do przejęcia aplikacji.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z Twoim agentem AI:** poproś go o umieszczenie aplikacji online na Figala i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy sveltekit --repo my-app`.

Figala buduje aplikację za pomocą Railpack: wykrywa npm, pnpm, yarn lub bun na podstawie pliku lockfile, wersję Node na podstawie `engines.node`
i uruchamia `install` oraz `build` z `package.json`.

## Konfiguracja

Ten plik `figala.toml` w katalogu głównym repozytorium jest tym, którego używa szablon:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

Kontrola stanu (`health`) musi zwrócić odpowiedź 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.
## SvelteKit na Figala

- **Adapter:** `npm i -D @sveltejs/adapter-node`, a następnie przekaż go do wtyczki w `vite.config.ts` (SvelteKit 3; w
  SvelteKit 2 umieszcza się go w `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  `adapter-auto` nie tworzy serwera dla Figala, więc build kończy się bez niczego, co można by uruchomić.
- **Port i adres:** zbudowany serwer odczytuje `PORT` i domyślnie nasłuchuje na `0.0.0.0`; nie trzeba nic ustawiać.
- **Akcje formularzy:** adapter-node pobiera adres z nagłówka `host` i zakłada `https`, co jest prawidłowe za proxy
  Figala. Jeśli widzisz komunikat „Cross-site POST form submissions are forbidden”, ustaw `ORIGIN` na pełny adres aplikacji.
- **Ścieżka kontroli stanu:** trasa, która zwraca 200, na przykład `src/routes/health/+server.ts` z
  `export const GET = () => new Response("ok");`.
- **Baza danych:** dodaj `[databases.db]` z `engine = "postgres"`, ustaw `DATABASE_URL = "${{db.DATABASE_URL}}"` w sekcji
  `[services.web.env]` i odczytuj tę zmienną na serwerze. Migracje umieszcza się w `predeploy`.
- **Strona statyczna** (adapter-static) nie potrzebuje serwera: wdróż ją jako [usługę statyczną](../figala-toml.md).

## Zmienne środowiskowe

- Ustawiaj je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu. Więcej: [Zmienne i sekrety](../variables.md).
- Nowa zmienna jest sekretem (zamaskowanym, nigdy więcej niepokazywanym), chyba że jej nazwa ma publiczny prefiks.
- Zmienne `PUBLIC_` są przekazywane również do builda, więc zmiana którejś z nich wymaga ponownego builda (wynik o tym informuje).

## Ile to trwa

Szablon wdrożony z folderu zaczął działać w niecałe 5 minut przy zimnym buildzie (287 sekund, 2026-11-19); późniejsze buildy korzystają z pamięci podręcznej.

## Gdy coś się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: adapterem nadal jest `adapter-auto`, brakuje polecenia `start` lub ścieżka kontroli stanu nie istnieje.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
- Wartości, w których musi się zmieścić każda aplikacja (rozmiar żądania, pamięć builda, sandbox): [Limity](../limits.md).
