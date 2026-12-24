---
description: Eine FastAPI-App mit PostgreSQL auf Servern in der EU bereitstellen: die getestete figala.toml mit uvicorn, Migrationen vor jedem Release, asynchrone Verbindungen, Limits und was bei Fehlern zu tun ist.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# FastAPI auf Figala bereitstellen

Figala betreibt Ihre FastAPI-App als Server in der EU, mit einer verwalteten PostgreSQL-Datenbank, eigenen Domains und E-Mail. Diese
Anleitung wurde am 2026-12-24 mit FastAPI 0.168, uvicorn 0.58 und asyncpg 0.32 unter Python 3.13 geprüft.

Im kostenlosen Tarif läuft eine App mit eigenem PostgreSQL ohne Karte; die App geht nach 15 Minuten ohne Anfragen in den Ruhezustand und wacht bei
der nächsten Anfrage auf. Pro kostet 12 € im Monat pro Projekt ohne MwSt.: kein Ruhezustand, eine eigene Domain, Wiederherstellung auf jede beliebige Sekunde der letzten 14 Tage
([Preise](https://figala.dev/pricing.md)).

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy`. Die CLI packt den Ordner ohne `.env*`, `.git` und installierte Pakete, baut ihn und
  wartet, bis die App live ist. Ohne Konto stellt sie die App trotzdem bereit und gibt einen Link aus, über den Sie die App übernehmen können.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy fastapi --repo my-app`.

Figala baut mit Railpack: Eine `requirements.txt`, eine `pyproject.toml` mit `uv.lock`, `poetry.lock` oder `pdm.lock` oder ein
`Pipfile` macht das Projekt zu einer Python-App. Die Python-Version stammt aus `.python-version` oder `runtime.txt`, andernfalls ist es 3.13.

## Konfiguration

Diese `figala.toml` im Stammverzeichnis des Repositorys ist die, die wir ausgeführt haben:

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

- `main:app` ist die Datei und die Variable Ihrer App; bei einem Paket ist es zum Beispiel `app.main:app`.
- `--forwarded-allow-ips '*'` sorgt dafür, dass uvicorn das ursprüngliche Schema liest, sodass Weiterleitungen und `request.url` `https` enthalten. Nur
  der Proxy von Figala und die eigenen Services des Projekts können die App erreichen, daher ist es hier sicher, ihnen zu vertrauen.
- `predeploy` läuft einmal pro Deployment mit dem neuen Image, bevor der Traffic umgeschaltet wird; schlägt es fehl, bedient die alte Version
  weiterhin die Anfragen. Mit Alembic ist es `alembic upgrade head`.

Der Health-Check (`health`) muss mit 2xx antworten, wenn die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.
## FastAPI auf Figala

- **Die Datenbank** wird mit dem ersten Deployment erstellt, und `DATABASE_URL` ist eine normale `postgresql://`-Adresse. asyncpg übernimmt
  sie unverändert:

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

- **SQLAlchemy** benötigt den Treiber in der Adresse: Ersetzen Sie in Ihren Einstellungen `postgresql://` durch `postgresql+asyncpg://` (asynchron) oder
  `postgresql+psycopg://`.
- **Mehr Worker:** `--workers 2` startet zwei Prozesse; jeder hat seinen eigenen Verbindungspool und seinen eigenen Arbeitsspeicher. Im kostenlosen Tarif
  (512 MB) ist ein Worker der richtige Ausgangspunkt.
- **Hintergrundarbeit:** ein zweiter Service mit eigenem `start` in derselben `figala.toml` oder ein `cron`-Service. Der kostenlose Tarif bietet Platz
  für einen Web-Service und einen Cronjob; ein dauerhaft laufender Worker erfordert Pro.
- **Vektorsuche:** `extensions = ["pgvector"]` unter `[databases.db]`.
- **WebSockets und Server-Sent Events** funktionieren; senden Sie mindestens alle 30 Sekunden einen Heartbeat.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen in der Form `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts. Mehr dazu: [Variablen und Secrets](../variables.md).
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), es sei denn, ihr Name hat ein öffentliches Präfix.

## Wie lange es dauert

Unsere Test-App brauchte am 2026-12-24 von `figala deploy` bis zu einer live erreichbaren Adresse 5 Minuten 47 Sekunden, mit leerem Build-Speicher: Der erste
Build lädt das Build-Image und Python herunter und entpackt sie. Das zweite Deployment derselben App, bei dem die installierten Pakete wiederverwendet wurden, dauerte 2 Minuten 3 Sekunden.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf `127.0.0.1` statt auf `0.0.0.0`, der Modulname in `start` ist falsch, oder ein Paket benötigt eine
  Systembibliothek, die nicht im Image enthalten ist (verwenden Sie dann ein `Dockerfile`).
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
- Die Werte, die jede App einhalten muss (Anfragegröße, Build-Arbeitsspeicher, die Sandbox): [Limits](../limits.md).
