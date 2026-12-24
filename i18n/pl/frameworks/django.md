---
description: Wdróż aplikację Django z PostgreSQL na serwerach w UE: przetestowany figala.toml z gunicorn, WhiteNoise i migracjami, wygenerowany tajny klucz, CSRF za proxy, konto administratora, limity i co zrobić, gdy wdrożenie się nie powiedzie.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Wdrażanie Django na Figala

Figala uruchamia twoją aplikację Django z gunicorn na serwerach w UE, z zarządzaną bazą danych PostgreSQL, własnymi domenami i
e-mailem. Ten przewodnik sprawdzono z Django 6.1, gunicorn 27 i psycopg 3.3 na Pythonie 3.13 w dniu 2026-11-19.

Darmowy plan obejmuje jedną aplikację z własną bazą PostgreSQL, bez podawania karty; aplikacja usypia po 15 minutach bez żądań i budzi się przy
następnym. Pro kosztuje €12 miesięcznie za projekt, bez VAT: bez usypiania, własna domena, przywracanie do dowolnej sekundy z ostatnich 14 dni
([cennik](https://figala.dev/pricing.md)).

## Wdrożenie

- **Z twojego folderu:** `npx figala deploy`. CLI pakuje folder bez `.env*`, `.git` i zainstalowanych pakietów, buduje go i
  czeka, aż aplikacja zacznie działać na żywo. Bez konta i tak wdraża aplikację i wypisuje link do jej przejęcia.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z twoim agentem AI:** poproś go, aby umieścił aplikację online na Figala, i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy django --repo my-app`.

Figala buduje za pomocą Railpack: plik `requirements.txt`, plik `pyproject.toml` z `uv.lock`, `poetry.lock` lub `pdm.lock` albo
`Pipfile` sprawia, że aplikacja jest traktowana jako aplikacja Pythona. Wersja Pythona pochodzi z `.python-version` lub `runtime.txt`, w przeciwnym razie jest to 3.13.

## Konfiguracja

Ten `figala.toml` w katalogu głównym repozytorium to plik, którego używa szablon (jego `predeploy` dodatkowo dwa razy ponawia próbę, ponieważ baza danych
utworzona przed minutą może się jeszcze restartować):

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
build = "python manage.py collectstatic --noinput"
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "python manage.py migrate --noinput"
health = "/health/"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
DJANGO_SECRET_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

- `config.wsgi` to pakiet, który zawiera twój plik `wsgi.py`.
- `predeploy` uruchamia się raz na wdrożenie, z nowym obrazem, przed przełączeniem ruchu; jeśli migracja się nie powiedzie, stara wersja
  nadal obsługuje ruch.
- Wygenerowany tajny klucz powstaje przy pierwszym wdrożeniu i potem pozostaje taki sam.

Kontrola stanu (`health`) musi zwracać 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.
## Django na Figala

- **Ustawienia, które mają znaczenie** za proxy Figala:

  ```python
  import os

  SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "")
  DEBUG = os.environ.get("DJANGO_DEBUG") == "1"
  ALLOWED_HOSTS = ["*"]  # Figala routes only your project's addresses to the app; list your domains if you like
  PUBLIC_URL = os.environ.get("FIGALA_PUBLIC_URL", "")
  CSRF_TRUSTED_ORIGINS = [PUBLIC_URL] if PUBLIC_URL else []
  SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
  SESSION_COOKIE_SECURE = CSRF_COOKIE_SECURE = not DEBUG
  ```

  Jeśli używasz własnej domeny, dodaj ją do `CSRF_TRUSTED_ORIGINS`, w przeciwnym razie formularz logowania w panelu administracyjnym zwróci 403.
- **Baza danych:** `DATABASE_URL` to zwykły adres `postgresql://`; `dj-database-url` lub kilka linii z `urllib.parse` zamienia go
  na wpis w `DATABASES`.
- **Pliki statyczne:** WhiteNoise serwuje je z aplikacji (`whitenoise.middleware.WhiteNoiseMiddleware` zaraz po
  `SecurityMiddleware`); `collectstatic` uruchamia się podczas buildu.
- **Konto administratora:** `figala run -- python manage.py createsuperuser` uruchamia polecenie na twoim komputerze ze zmiennymi
  usługi i łączy się z bazą danych przez tunel.
- **Przesłane pliki multimedialne** nie pozostają na dysku aplikacji po wdrożeniu: użyj [magazynu plików](../storage.md) z
  `django-storages` albo woluminu.
- **Celery** (od planu Pro): druga usługa z `start = "celery -A config worker"` w tym samym `figala.toml`; brokerem jest
  kontener Valkey obok niej, jak w [przewodniku po Flask](flask.md#flask-on-figala).

## Zmienne środowiskowe

- Ustawiaj je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu. Więcej: [Zmienne i sekrety](../variables.md).
- Nowa zmienna jest sekretem (zamaskowanym i nigdy więcej niepokazywanym), chyba że jej nazwa ma publiczny prefiks.

## Ile to trwa

Szablon wdrożony z folderu zaczął działać na żywo w niecałe 5 minut przy zimnym buildzie (od 229 do 287 sekund, 2026-11-19); kolejne buildy korzystają z
pamięci podręcznej.

## Gdy coś się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: nazwa pakietu w `start` jest błędna, `collectstatic` kończy się błędem, ponieważ jakieś ustawienie wymaga zmiennej, której build
  nie ma (nadaj jej wartość domyślną), albo ścieżka kontroli stanu nie ma końcowego ukośnika i odpowiada przekierowaniem.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
- Wartości, w których musi się zmieścić każda aplikacja (rozmiar żądania, pamięć buildu, sandbox): [Limity](../limits.md).
