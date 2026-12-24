---
description: Eine Flask-App mit PostgreSQL auf Servern in der EU bereitstellen: die getestete figala.toml mit gunicorn, ein Migrationsbefehl vor jedem Release, Proxy-Header, Limits und was zu tun ist, wenn es fehlschlägt.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Flask auf Figala bereitstellen

Figala führt Ihre Flask-App mit gunicorn auf Servern in der EU aus, mit einer verwalteten PostgreSQL-Datenbank, eigenen Domains und
E-Mail. Diese Anleitung wurde am 2026-12-24 mit Flask 3.1, gunicorn 27 und psycopg 3.3 auf Python 3.13 geprüft.

Im kostenlosen Tarif läuft eine App mit eigener PostgreSQL-Datenbank ohne Karte; die App geht nach 15 Minuten ohne Anfragen in den Ruhezustand und wacht bei
der nächsten Anfrage auf. Pro kostet 12 € pro Monat und Projekt ohne MwSt.: kein Ruhezustand, eine eigene Domain, Wiederherstellung auf jede beliebige Sekunde der letzten 14 Tage
([Preise](https://figala.dev/pricing.md)).

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy`. Die CLI packt den Ordner ohne `.env*`, `.git` und installierte Pakete, baut ihn und
  wartet, bis die App live ist. Ohne Konto stellt sie die App trotzdem bereit und gibt einen Link aus, über den Sie die App übernehmen können.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy flask --repo my-app`.

Figala baut mit Railpack: Eine `requirements.txt`, eine `pyproject.toml` mit `uv.lock`, `poetry.lock` oder `pdm.lock` oder ein
`Pipfile` macht das Projekt zu einer Python-App. Die Python-Version kommt aus `.python-version` oder `runtime.txt`, andernfalls ist es 3.13.

## Konfiguration

Diese `figala.toml` im Stammverzeichnis des Repositorys ist die, die wir ausgeführt haben:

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

- `app:app` ist die Datei und die Variable Ihrer App; mit einer Factory ist es `"app:create_app()"`.
- gunicorn muss in Ihrer `requirements.txt` stehen: `flask run` ist der Entwicklungsserver.
- `predeploy` läuft einmal pro Deployment mit dem neuen Image, bevor der Traffic umgeschaltet wird; schlägt der Befehl fehl, bedient die alte Version weiterhin
  die Anfragen. Hier ist es ein Befehl der App selbst (`@app.cli.command("migrate")`); mit Flask-Migrate ist es `flask db upgrade`.

Der Health-Check (`health`) muss mit 2xx antworten, wenn die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.
## Flask auf Figala

- **Die Datenbank** wird mit dem ersten Deployment erstellt, und `DATABASE_URL` ist eine normale `postgresql://`-Adresse, die psycopg 3
  unverändert annimmt. Mit SQLAlchemy und psycopg 3 ersetzen Sie `postgresql://` durch `postgresql+psycopg://`.
- **HTTPS hinter dem Proxy:** Figala terminiert HTTPS an der Edge und leitet das ursprüngliche Schema weiter. Für `url_for(..., _external=True)`
  und sichere Weiterleitungen umhüllen Sie die App einmal:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **Der Sitzungsschlüssel:** `SECRET_KEY = { generate = "secret" }` unter `[services.web.env]` erzeugt beim ersten Deployment einen Schlüssel und
  behält ihn danach bei.
- **Arbeitsspeicher:** Jeder gunicorn-Worker ist ein eigener Prozess. Bei einer kleinen App passen zwei Worker in die 512 MB des kostenlosen Tarifs; fügen Sie Threads
  hinzu (`--threads 4`), bevor Sie weitere Worker hinzufügen.
- **Hintergrundarbeit** (ab dem Tarif Pro): ein zweiter Service mit eigenem `start`, zum Beispiel `celery -A app worker`, in derselben
  `figala.toml`. Der Broker ist ein Valkey-Container daneben, erreichbar unter `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **Hochgeladene Dateien** bleiben nach einem Deployment nicht auf der Festplatte der App erhalten: Verwenden Sie [Dateispeicher](../storage.md) oder ein Volume.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen in der Form `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts. Mehr dazu: [Variablen und Secrets](../variables.md).
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), es sei denn, ihr Name hat ein öffentliches Präfix.

## Wie lange es dauert

Unsere Test-App brauchte am 2026-12-24 von `figala deploy` bis zu einer live erreichbaren Adresse 2 Minuten 27 Sekunden, in einem Projekt, das zuvor schon eine Python-App
gebaut hatte. Der allererste Build eines Projekts dauert 4 bis 6 Minuten, weil er das Build-Image herunterlädt und entpackt.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: gunicorn fehlt in der `requirements.txt`, die App lauscht auf `127.0.0.1` statt auf `0.0.0.0`, oder der Modulname
  in `start` ist falsch.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
- Die Zahlen, an die sich jede App halten muss (Anfragegröße, Build-Arbeitsspeicher, die Sandbox): [Limits](../limits.md).
