---
description: Eine Django-App mit PostgreSQL auf Servern in der EU bereitstellen: die getestete figala.toml mit gunicorn, WhiteNoise und Migrationen, ein generierter Secret Key, CSRF hinter dem Proxy, der Admin-Benutzer, Limits und was bei Fehlern zu tun ist.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Django auf Figala bereitstellen

Figala betreibt Ihre Django-App mit gunicorn auf Servern in der EU, mit einer verwalteten PostgreSQL-Datenbank, eigenen Domains und
E-Mail. Diese Anleitung wurde am 2026-11-19 mit Django 6.1, gunicorn 27 und psycopg 3.3 auf Python 3.13 geprüft.

Im kostenlosen Tarif läuft eine App mit eigenem PostgreSQL ohne Karte; die App geht nach 15 Minuten ohne Anfragen in den Ruhezustand und wacht bei
der nächsten Anfrage auf. Pro kostet 12 € pro Monat und Projekt ohne MwSt.: kein Ruhezustand, eine eigene Domain, Wiederherstellung auf jede Sekunde der letzten 14 Tage
([Preise](https://figala.dev/pricing.md)).

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy`. Die CLI packt den Ordner ohne `.env*`, `.git` und installierte Pakete, baut ihn und
  wartet, bis die App live ist. Ohne Konto stellt sie die App trotzdem bereit und gibt einen Link aus, mit dem Sie die App übernehmen können.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy django --repo my-app`.

Figala baut mit Railpack: Eine `requirements.txt`, eine `pyproject.toml` mit `uv.lock`, `poetry.lock` oder `pdm.lock` oder ein
`Pipfile` macht das Projekt zu einer Python-App. Die Python-Version stammt aus `.python-version` oder `runtime.txt`, andernfalls ist es 3.13.

## Konfiguration

Diese `figala.toml` im Stammverzeichnis des Repositorys ist die, die auch die Vorlage verwendet (deren `predeploy` versucht es zusätzlich zweimal erneut, weil eine Datenbank,
die vor einer Minute erstellt wurde, noch neu starten kann):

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

- `config.wsgi` ist das Paket, das Ihre `wsgi.py` enthält.
- `predeploy` läuft einmal pro Deployment mit dem neuen Image, bevor der Traffic umgeschaltet wird; wenn eine Migration fehlschlägt, bedient die alte Version
  weiterhin die Anfragen.
- Der generierte Secret Key wird beim ersten Deployment erstellt und bleibt danach gleich.

Der Health-Check (`health`) muss mit 2xx antworten, wenn die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.
## Django auf Figala

- **Die Einstellungen, auf die es ankommt,** hinter dem Proxy von Figala:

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

  Wenn Sie eine eigene Domain verwenden, fügen Sie sie zu `CSRF_TRUSTED_ORIGINS` hinzu, sonst antwortet das Anmeldeformular des Admin-Bereichs mit 403.
- **Die Datenbank:** `DATABASE_URL` ist eine normale `postgresql://`-Adresse; `dj-database-url` oder einige Zeilen mit `urllib.parse` machen daraus
  den Eintrag für `DATABASES`.
- **Statische Dateien:** WhiteNoise liefert sie aus der App aus (`whitenoise.middleware.WhiteNoiseMiddleware` direkt nach
  `SecurityMiddleware`); `collectstatic` läuft im Build.
- **Der Admin-Benutzer:** `figala run -- python manage.py createsuperuser` führt den Befehl auf Ihrem Rechner mit den Variablen des Service
  aus und erreicht die Datenbank über einen Tunnel.
- **Hochgeladene Medien** bleiben nach einem Deployment nicht auf der Festplatte der App erhalten: Verwenden Sie den [Dateispeicher](../storage.md) mit
  `django-storages` oder ein Volume.
- **Celery** (ab dem Tarif Pro): ein zweiter Service mit `start = "celery -A config worker"` in derselben `figala.toml`; der Broker ist ein
  Valkey-Container daneben, wie in der [Flask-Anleitung](flask.md#flask-on-figala).

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen der Form `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts. Mehr dazu: [Variablen und Secrets](../variables.md).
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), es sei denn, ihr Name hat ein öffentliches Präfix.

## Wie lange es dauert

Die Vorlage ging aus einem Ordner bei einem kalten Build in unter 5 Minuten live (229 bis 287 Sekunden, 2026-11-19); spätere Builds verwenden den
Cache wieder.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Der Paketname in `start` ist falsch, `collectstatic` schlägt fehl, weil eine Einstellung eine Variable benötigt, die der Build nicht
  hat (geben Sie ihr einen Standardwert), oder der Health-Pfad hat keinen abschließenden Schrägstrich und antwortet mit einer Weiterleitung.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
- Die Werte, die jede App einhalten muss (Anfragegröße, Build-Speicher, die Sandbox): [Limits](../limits.md).
