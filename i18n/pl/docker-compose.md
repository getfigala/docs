---
description: Zamień docker-compose.yml na figala.toml i wdróż go: kontenery jako usługi, Postgres, MariaDB lub Redis jako zarządzana baza danych, hasła jako odwołania oraz lista tego, co nie ma odpowiednika.
nav: Wdrożenie z Docker Compose
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Wdrożenie z pliku Docker Compose

Figala odczytuje Twój plik `docker-compose.yml` i zapisuje odpowiadający mu [`figala.toml`](/docs/figala-toml). Sprawdzasz plik,
a potem go wdrażasz. Konwersja niczego nie tworzy i nie wymaga konta.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

Odpowiedź zawiera plik w `data.toml`, informacje o nim w `data.notes`, a zmienne, które musisz ustawić
samodzielnie, w `data.set_after`. Aby zapisać plik w jednym kroku:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

W CLI (0.3.0 lub nowszym) to samo robi `figala init` w folderze pliku Compose albo
`figala init --from docker-compose.prod.yml` dla innego pliku. Agent podłączony do serwera MCP wywołuje
`validate_config` z tekstem pliku w `compose`.

## Co czym się staje

| W Compose | Na Figala |
|---|---|
| usługa z `ports` | publiczna usługa z własnym adresem HTTPS |
| usługa bez `ports` | worker, osiągalny tylko wewnątrz projektu pod własną nazwą |
| `build` | ten sam Dockerfile, budowany na Figala |
| `image` | ten sam obraz; uwaga ostrzega, jeśli brakuje tagu lub jest nim `latest` |
| kontener `postgres`, `mariadb` lub `mysql` | zarządzana [baza danych](/docs/databases) projektu, z kopiami zapasowymi |
| `redis` lub `valkey` obok niej | kontener wewnątrz projektu; zarządzana baza danych, jeśli nie ma innej |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` i podobne | odwołania do zarządzanej bazy danych: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` i podobne losowe ciągi znaków | wygenerowany sekret, wspólny dla usług, które go współdzieliły |
| inne hasła i klucze API | pominięte i wypisane na liście: ustawiasz je poleceniem `figala env set` |
| `http://localhost:8000` dla opublikowanego portu | publiczny adres tej usługi: `${{web.PUBLIC_URL}}` |
| nazwany wolumin lub folder zamontowany z hosta | wolumin; zawartość nie jest kopiowana |
| jednorazowa usługa migracji z tym samym obrazem | `predeploy`: uruchamia się raz przed każdą nową wersją |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | pominięte: tę pracę wykonuje platforma |

Żadne hasło z pliku Compose nie trafia do `figala.toml` ani do odpowiedzi.

## Przykład

```yaml docker-compose.yml
services:
  web:
    build: .
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
      STRIPE_API_KEY: ${STRIPE_API_KEY}
      SITE_URL: http://localhost:8000
  worker:
    build: .
    command: celery -A app worker
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
  db:
    image: postgres:17
  cache:
    image: redis:8
  proxy:
    image: traefik:v3.6
```

staje się

```toml figala.toml
project = "my-app"

[services.web]
type = "web"
primary = true
dockerfile = "Dockerfile"
port = 8000

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = { generate = "secret" }
SITE_URL = "${{web.PUBLIC_URL}}"

[services.worker]
type = "worker"
dockerfile = "Dockerfile"
start = "celery -A app worker"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = "${{web.SECRET_KEY}}"

[services.cache]
type = "worker"
image = "docker.io/library/redis:8"
port = 6379
size = "256mb"

[databases.db]
engine = "postgres"
version = "17"
```

`STRIPE_API_KEY` znajduje się w `set_after`, a proxy jest w uwagach jako pominięte.

## Wdróż projekt

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` stosuje `figala.toml`: tworzy usługi i bazę danych, uruchamia usługi działające z gotowego
obrazu, a następnie buduje usługę główną. Każdą inną usługę budowaną z folderu wdraża się z opcją `--service`.
Zmienna zaczyna obowiązywać od następnego wdrożenia.

Ten projekt wymaga planu Pro: plan darmowy obejmuje jedną usługę web i jedną usługę cron na projekt, a Pro mieści
trzy usługi obok bazy danych.

## Co nie jest przenoszone

- **Dane.** Załaduj starą bazę danych Postgres tak, jak opisano w [Migracja z innej platformy](/docs/migrate), albo za pomocą `pg_restore`
  przez `figala db connect`. Zawartość woluminów nie jest kopiowana.
- **Pojedyncze pliki zamontowane z hosta** (`./nginx.conf:/etc/nginx/nginx.conf`): umieść je w obrazie za pomocą `COPY`.
- **Gniazdo Dockera, sieć hosta, kontenery uprzywilejowane, porty UDP.** Aplikacje działają odizolowane od siebie w gVisor;
  kontener, który zarządza innymi kontenerami, nie działa.
- **`profiles`, `include` i `extends`**: usługi przypisane do profilu są pomijane, dołączone pliki nie są odczytywane. Najpierw
  scal je za pomocą `docker compose config`.
- **Więcej niż jeden wolumin na usługę**: pierwszy zostaje zachowany, uwaga wymienia pozostałe.

Plik Compose może mieć najwyżej 64 KiB i zawierać najwyżej 30 usług.
