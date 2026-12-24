---
description: Wdróż aplikację FastAPI z PostgreSQL na serwerach w UE: przetestowany figala.toml z uvicorn, migracje przed każdym wydaniem, połączenia asynchroniczne, limity i co robić, gdy coś się nie powiedzie.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# Wdrażanie FastAPI na Figala

Figala uruchamia Twoją aplikację FastAPI jako serwer w UE, z zarządzaną bazą danych PostgreSQL, własnymi domenami i e-mailem. Ten
przewodnik sprawdzono z FastAPI 0.168, uvicorn 0.58 i asyncpg 0.32 na Pythonie 3.13 w dniu 2026-12-24.

Darmowy plan obejmuje jedną aplikację z własnym PostgreSQL, bez karty; aplikacja zasypia po 15 minutach bez żądań i budzi się przy
następnym. Pro kosztuje €12 miesięcznie za projekt bez VAT: bez usypiania, z własną domeną i przywracaniem do dowolnej sekundy z ostatnich 14 dni
([cennik](https://figala.dev/pricing.md)).

## Wdrożenie

- **Z Twojego folderu:** `npx figala deploy`. CLI pakuje folder bez `.env*`, `.git` i zainstalowanych pakietów, buduje go i
  czeka, aż aplikacja zacznie działać. Bez konta też ją wdraża i wyświetla link do przejęcia aplikacji.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z Twoim agentem AI:** poproś go o umieszczenie aplikacji online na Figala i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy fastapi --repo my-app`.

Figala buduje za pomocą Railpack: `requirements.txt`, `pyproject.toml` z `uv.lock`, `poetry.lock` lub `pdm.lock` albo
`Pipfile` sprawia, że aplikacja jest traktowana jako aplikacja w Pythonie. Wersja Pythona pochodzi z `.python-version` lub `runtime.txt`, w przeciwnym razie jest to 3.13.

## Konfiguracja

Ten `figala.toml` w katalogu głównym repozytorium to plik, który uruchomiliśmy:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "uvicorn main:app --host 0.0.0.0 --port $PORT --forwarded-allow-ips '*'"
predeploy = "python migrate.py"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `main:app` to plik i zmienna Twojej aplikacji; dla pakietu jest to na przykład `app.main:app`.
- `--forwarded-allow-ips '*'` sprawia, że uvicorn odczytuje pierwotny schemat, więc przekierowania i `request.url` zawierają `https`. Do aplikacji
  mogą dotrzeć tylko proxy Figala i własne usługi projektu, więc zaufanie im jest tu bezpieczne.
- `predeploy` uruchamia się raz na wdrożenie z nowym obrazem, przed przełączeniem ruchu; jeśli się nie powiedzie, stara wersja nadal
  obsługuje ruch. Z Alembic jest to `alembic upgrade head`.

Kontrola stanu (`health`) musi odpowiadać kodem 2xx, gdy aplikacja jest gotowa; do tego czasu żaden ruch nie jest przełączany na nową wersję.
## FastAPI na Figala

- **Baza danych** jest tworzona przy pierwszym wdrożeniu, a `DATABASE_URL` to zwykły adres `postgresql://`. asyncpg przyjmuje
  go bez zmian:

  ```python
  import os
  from contextlib import asynccontextmanager

  import asyncpg
  from fastapi import FastAPI


  @asynccontextmanager
  async def lifespan(app: FastAPI):
      app.state.pool = await asyncpg.create_pool(os.environ["DATABASE_URL"], min_size=1, max_size=5)
      yield
      await app.state.pool.close()


  app = FastAPI(lifespan=lifespan)


  @app.get("/health")
  async def health():
      await app.state.pool.fetchval("select 1")
      return {"ok": True}
  ```

- **SQLAlchemy** wymaga sterownika w adresie: zamień w ustawieniach `postgresql://` na `postgresql+asyncpg://` (async) lub
  `postgresql+psycopg://`.
- **Więcej workerów:** `--workers 2` uruchamia dwa procesy; każdy ma własną pulę połączeń i własną pamięć. W darmowym planie
  (512 MB) na początek właściwy jest jeden worker.
- **Praca w tle:** druga usługa z własnym `start` w tym samym `figala.toml` lub usługa `cron`. W darmowym planie jest miejsce
  na usługę webową i zadanie cron; stale działający worker wymaga planu Pro.
- **Wyszukiwanie wektorowe:** `extensions = ["pgvector"]` pod `[databases.db]`.
- **WebSocket i zdarzenia wysyłane przez serwer (server-sent events)** działają; wysyłaj heartbeat co najmniej co 30 sekund.

## Zmienne środowiskowe

- Ustawisz je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu. Więcej: [Zmienne i sekrety](../variables.md).
- Nowa zmienna jest sekretem (maskowanym, nigdy więcej niepokazywanym), chyba że jej nazwa ma publiczny prefiks.

## Ile to trwa

Nasza aplikacja testowa przeszła od `figala deploy` do działającego adresu w 5 minut 47 sekund w dniu 2026-12-24, z pustym magazynem buildów: pierwszy
build pobiera i rozpakowuje obraz builda oraz Pythona. Drugie wdrożenie tej samej aplikacji, z ponownym użyciem zainstalowanych pakietów, trwało 2 minuty 3 sekundy.

## Gdy coś się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na `127.0.0.1` zamiast na `0.0.0.0`, nazwa modułu w `start` jest błędna albo pakiet wymaga
  biblioteki systemowej, której nie ma w obrazie (wtedy użyj `Dockerfile`).
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
- Wartości, w których musi zmieścić się każda aplikacja (rozmiar żądania, pamięć builda, sandbox): [Limity](../limits.md).
