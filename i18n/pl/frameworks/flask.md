---
description: Wdróż aplikację Flask z PostgreSQL na serwerach w UE: sprawdzony figala.toml z gunicorn, polecenie migracji przed każdym wydaniem, nagłówki proxy, limity i co zrobić, gdy wdrożenie się nie powiedzie.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Wdrażanie Flask na Figala

Figala uruchamia Twoją aplikację Flask z gunicorn na serwerach w UE, z zarządzaną bazą danych PostgreSQL, własnymi domenami i
e-mailem. Ten przewodnik sprawdzono z Flask 3.1, gunicorn 27 i psycopg 3.3 na Python 3.13 w dniu 2026-12-24.

W bezpłatnym planie działa jedna aplikacja z własną bazą PostgreSQL, bez podawania karty; aplikacja zasypia po 15 minutach bez żądań i budzi się przy
następnym. Pro kosztuje €12 miesięcznie za projekt bez VAT: bez usypiania, z własną domeną i przywracaniem do dowolnej sekundy z ostatnich 14 dni
([cennik](https://figala.dev/pricing.md)).

## Wdrożenie

- **Z Twojego folderu:** `npx figala deploy`. CLI pakuje folder bez `.env*`, `.git` i zainstalowanych pakietów, buduje go i
  czeka, aż aplikacja będzie działać na żywo. Bez konta też ją wdraża i wyświetla link do przejęcia aplikacji.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z Twoim agentem AI:** poproś go o umieszczenie aplikacji online na Figala i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy flask --repo my-app`.

Figala buduje za pomocą Railpack: `requirements.txt`, `pyproject.toml` z `uv.lock`, `poetry.lock` lub `pdm.lock` albo
`Pipfile` oznacza, że to aplikacja Python. Wersja Python pochodzi z `.python-version` lub `runtime.txt`, w przeciwnym razie jest to 3.13.

## Konfiguracja

Ten `figala.toml` w katalogu głównym repozytorium to dokładnie ten, który uruchomiliśmy:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "flask --app app migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `app:app` to plik i zmienna Twojej aplikacji; przy użyciu fabryki jest to `"app:create_app()"`.
- gunicorn musi znajdować się w Twoim `requirements.txt`: `flask run` to serwer deweloperski.
- `predeploy` uruchamia się raz na wdrożenie, z nowym obrazem, przed przełączeniem ruchu; jeśli się nie powiedzie, ruch nadal obsługuje
  stara wersja. Tutaj jest to polecenie samej aplikacji (`@app.cli.command("migrate")`); z Flask-Migrate jest to `flask db upgrade`.

Kontrola stanu (`health`) musi zwracać odpowiedź 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.
## Flask na Figala

- **Baza danych** jest tworzona przy pierwszym wdrożeniu, a `DATABASE_URL` to zwykły adres `postgresql://`, który psycopg 3
  przyjmuje bez zmian. Przy SQLAlchemy i psycopg 3 zastąp `postgresql://` przez `postgresql+psycopg://`.
- **HTTPS za proxy:** Figala kończy HTTPS na edge i przekazuje pierwotny schemat. Aby działały `url_for(..., _external=True)`
  i bezpieczne przekierowania, opakuj aplikację jeden raz:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **Klucz sesji:** `SECRET_KEY = { generate = "secret" }` w sekcji `[services.web.env]` tworzy klucz przy pierwszym wdrożeniu i
  zachowuje go później.
- **Pamięć:** każdy worker gunicorn jest osobnym procesem. Dwa workery małej aplikacji mieszczą się w 512 MB bezpłatnego planu; dodaj wątki
  (`--threads 4`), zanim dodasz workery.
- **Praca w tle** (od planu Pro): druga usługa z własnym `start`, na przykład `celery -A app worker`, w tym samym
  `figala.toml`. Brokerem jest działający obok kontener Valkey, dostępny pod adresem `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **Przesłane pliki** nie pozostają na dysku aplikacji po wdrożeniu: użyj [magazynu plików](../storage.md) lub woluminu.

## Zmienne środowiskowe

- Ustawiasz je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu. Więcej: [Zmienne i sekrety](../variables.md).
- Nowa zmienna jest sekretem (zamaskowanym, nigdy więcej niewyświetlanym), chyba że jej nazwa ma publiczny prefiks.

## Ile to trwa

Nasza aplikacja testowa przeszła od `figala deploy` do działającego adresu w 2 minuty 27 sekund w dniu 2026-12-24, w projekcie, w którym wcześniej
zbudowano już aplikację Python. Pierwszy build projektu trwa od 4 do 6 minut, ponieważ pobiera i rozpakowuje obraz buildu.

## Gdy wdrożenie się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: w `requirements.txt` brakuje gunicorn, aplikacja nasłuchuje na `127.0.0.1` zamiast na `0.0.0.0` albo nazwa modułu
  w `start` jest błędna.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
- Wartości, w których musi się zmieścić każda aplikacja (rozmiar żądania, pamięć buildu, sandbox): [Limity](../limits.md).
