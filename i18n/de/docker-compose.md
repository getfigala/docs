---
description: Aus einer docker-compose.yml eine figala.toml machen und bereitstellen: Container als Services, Postgres, MariaDB oder Redis als verwaltete Datenbank, Passwörter als Referenzen und eine Liste dessen, wofür es keine Entsprechung gibt.
nav: Aus Docker Compose bereitstellen
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Aus einer Docker-Compose-Datei bereitstellen

Figala liest Ihre `docker-compose.yml` und schreibt die passende [`figala.toml`](/docs/figala-toml). Sie prüfen die Datei
und stellen sie dann bereit. Die Umwandlung legt nichts an und erfordert kein Konto.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

Die Antwort enthält die Datei in `data.toml`, Hinweise dazu in `data.notes` und die Variablen, die Sie selbst setzen
müssen, in `data.set_after`. So schreiben Sie die Datei in einem Schritt:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

Mit der CLI (0.3.0 oder neuer) erreichen Sie dasselbe mit `figala init` im Ordner der Compose-Datei oder mit
`figala init --from docker-compose.prod.yml` für eine andere Datei. Ein Agent, der mit dem MCP-Server verbunden ist, ruft
`validate_config` mit dem Text der Datei in `compose` auf.

## Was wozu wird

| In Compose | Auf Figala |
|---|---|
| ein Service mit `ports` | ein öffentlicher Service mit eigener HTTPS-Adresse |
| ein Service ohne `ports` | ein Worker, nur innerhalb des Projekts unter seinem eigenen Namen erreichbar |
| `build` | dasselbe Dockerfile, auf Figala gebaut |
| `image` | dasselbe Image; der Hinweis warnt, wenn das Tag fehlt oder `latest` ist |
| der Container `postgres`, `mariadb` oder `mysql` | die verwaltete [Datenbank](/docs/databases) des Projekts, mit Backups |
| `redis` oder `valkey` daneben | ein Container innerhalb des Projekts; die verwaltete Datenbank, wenn es keine andere gibt |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` und Ähnliches | Referenzen auf die verwaltete Datenbank: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` und ähnliche zufällige Zeichenfolgen | ein generiertes Secret, gemeinsam genutzt von den Services, die es bisher gemeinsam genutzt haben |
| andere Passwörter und API-Schlüssel | weggelassen und aufgelistet: Sie setzen sie mit `figala env set` |
| `http://localhost:8000` für einen veröffentlichten Port | die öffentliche Adresse dieses Service: `${{web.PUBLIC_URL}}` |
| ein benanntes Volume oder ein vom Host eingebundener Ordner | ein Volume; der Inhalt wird nicht kopiert |
| ein einmalig laufender Migrations-Service mit demselben Image | `predeploy`: läuft einmal vor jeder neuen Version |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | weggelassen: Die Plattform übernimmt diese Aufgaben |

Kein Passwort aus der Compose-Datei gelangt in die `figala.toml` oder in die Antwort.

## Ein Beispiel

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

wird zu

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

`STRIPE_API_KEY` steht in `set_after`, und der Proxy ist in den Hinweisen als weggelassen aufgeführt.

## Bereitstellen

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` wendet die `figala.toml` an: Der Befehl legt die Services und die Datenbank an, startet die Services, die
aus einem Image laufen, und baut dann den Haupt-Service. Jeder andere Service, der aus dem Ordner gebaut wird, wird mit
`--service` bereitgestellt. Eine Variable wird mit dem nächsten Deployment wirksam.

Dieses Projekt benötigt den Tarif Pro: Der kostenlose Tarif umfasst einen Web-Service und einen Cron-Service pro Projekt,
und Pro bietet Platz für drei Services neben der Datenbank.

## Was nicht übernommen wird

- **Die Daten.** Laden Sie die alte Postgres-Datenbank wie in [Von einer anderen Plattform migrieren](/docs/migrate)
  beschrieben oder mit `pg_restore` über `figala db connect`. Der Inhalt von Volumes wird nicht kopiert.
- **Einzelne vom Host eingebundene Dateien** (`./nginx.conf:/etc/nginx/nginx.conf`): Nehmen Sie sie mit `COPY` in das Image auf.
- **Der Docker-Socket, Host-Netzwerk, privilegierte Container, UDP-Ports.** Apps laufen voneinander isoliert in gVisor;
  ein Container, der andere Container verwaltet, funktioniert nicht.
- **`profiles`, `include` und `extends`**: Services hinter einem Profil werden weggelassen, eingebundene Dateien werden
  nicht gelesen. Führen Sie sie zuerst mit `docker compose config` zusammen.
- **Mehr als ein Volume pro Service**: Das erste wird beibehalten, der Hinweis nennt die anderen.

Die Compose-Datei darf höchstens 64 KiB groß sein und höchstens 30 Services enthalten.
