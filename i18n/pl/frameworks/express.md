---
description: Wdróż aplikację Express z PostgreSQL na serwerach w UE: przetestowany figala.toml, migracje przed każdym wydaniem, ustawienie proxy, limity i co zrobić, gdy wdrożenie się nie powiedzie.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Wdrażanie Express (Node.js) na Figala

Figala uruchamia Twoją aplikację Express jako stale działający serwer Node w UE, z zarządzaną bazą danych PostgreSQL, własnymi domenami
i pocztą e-mail. Ten przewodnik sprawdzono z Express 5.3 i pg 8.23 na Node 24 w dniu 2026-12-24. Te same kroki działają dla Fastify,
Hono lub zwykłego serwera `node:http`.

W planie darmowym działa jedna aplikacja z własną bazą PostgreSQL, bez podawania karty; aplikacja zasypia po 15 minutach bez żądań i budzi się przy
następnym. Pro kosztuje €12 miesięcznie za projekt bez VAT: bez usypiania, z własną domeną i przywracaniem do dowolnej sekundy z ostatnich 14 dni
([cennik](https://figala.dev/pricing.md)).

## Wdrożenie

- **Z Twojego folderu:** `npx figala deploy`. CLI pakuje folder bez `.env*`, `.git` i zainstalowanych pakietów, buduje go i
  czeka, aż aplikacja zacznie działać na żywo. Bez konta też ją wdraża i wyświetla link do przejęcia aplikacji.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z Twoim agentem AI:** poproś go o umieszczenie aplikacji online na Figala i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy express --repo my-app`.

Figala buduje aplikację za pomocą Railpack: wykrywa npm, pnpm, yarn lub bun na podstawie pliku lockfile, wersję Node na podstawie `engines.node`
i uruchamia `install`, `build` (jeśli istnieje) oraz `start` z `package.json`.

## Konfiguracja

Ten plik `figala.toml` w katalogu głównym repozytorium to dokładnie ten, który uruchomiliśmy:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` uruchamia się raz na wdrożenie, z nowym obrazem, przed przełączeniem ruchu; jeśli się nie powiedzie, ruch nadal
  obsługuje stara wersja. Umieść tu swoje narzędzie do migracji: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

Kontrola stanu (`health`) musi zwracać odpowiedź 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.
## Express na Figala

- **Nasłuchuj na porcie, który przydziela Figala**, na każdym interfejsie:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Bez funkcji, bez zimnego startu w Pro:** proces działa cały czas, więc WebSocket, server-sent events, timery i pamięć podręczna w RAM
  działają tak jak na Twoim komputerze. W planie darmowym aplikacja zasypia po 15 minutach bez żądań.
- **TypeScript:** dodaj skrypt `build` (`tsc`) i uruchamiaj plik wynikowy (`node dist/server.js`).
- **Praca w tle:** druga usługa z własnym `start` (na przykład `node worker.js`) w tym samym `figala.toml` (od planu
  Pro) lub usługa `cron`.
- **Adres odwiedzającego** znajduje się w nagłówku `cf-connecting-ip`; pierwszy wpis w `x-forwarded-for` można sfałszować.
- **Przesłane pliki** nie pozostają na dysku aplikacji po wdrożeniu: użyj [magazynu plików](../storage.md) lub woluminu.

## Zmienne środowiskowe

- Ustawiaj je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu. Więcej: [Zmienne i sekrety](../variables.md).
- Nowa zmienna jest sekretem (zamaskowanym, nigdy więcej niewyświetlanym), chyba że jej nazwa ma publiczny prefiks.

## Ile to trwa

Nasza aplikacja testowa przeszła od `figala deploy` do działającego adresu w 4 minuty 26 sekund w dniu 2026-12-24; był to pierwszy build Node w tym projekcie.
Późniejsze buildy ponownie wykorzystują zainstalowane pakiety.

## Gdy wdrożenie się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na `localhost` lub na stałym porcie zamiast na `PORT`, brakuje skryptu `start` albo pakiet, którego
  potrzebuje serwer, znajduje się tylko w `devDependencies`.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
- Wartości, w których musi zmieścić się każda aplikacja (rozmiar żądania, pamięć podczas buildu, sandbox): [Limity](../limits.md).
