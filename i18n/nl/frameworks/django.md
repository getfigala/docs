---
description: Deploy een Django-app met PostgreSQL op servers in de EU: de geteste figala.toml met gunicorn, WhiteNoise en migraties, een gegenereerde secret key, CSRF achter de proxy, de admin-gebruiker, limieten en wat je doet als het misgaat.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Django deployen op Figala

Figala draait je Django-app met gunicorn op servers in de EU, met een beheerde PostgreSQL-database, eigen domeinen en
e-mail. Deze handleiding is op 2026-11-19 gecontroleerd met Django 6.1, gunicorn 27 en psycopg 3.3 op Python 3.13.

Het gratis abonnement draait één app met een eigen PostgreSQL zonder creditcard; de app gaat na 15 minuten zonder requests in slaap en wordt wakker bij
de volgende. Pro kost €12 per maand per project, exclusief btw: geen slaapstand, een eigen domein, herstel naar elke seconde van de laatste 14 dagen
([prijzen](https://figala.dev/pricing.md)).

## Deployen

- **Vanuit je map:** `npx figala deploy`. De CLI pakt de map in zonder `.env*`, `.git` en geïnstalleerde packages, bouwt die en
  wacht tot de app live is. Zonder account deployt de CLI de app toch en toont die een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag de agent om het project online te zetten op Figala en geef het adres `https://figala.dev/agents.md` mee.
- **Vanuit de template:** `figala templates deploy django --repo my-app`.

Figala bouwt met Railpack: een `requirements.txt`, een `pyproject.toml` met `uv.lock`, `poetry.lock` of `pdm.lock`, of een
`Pipfile` maakt er een Python-app van. De Python-versie komt uit `.python-version` of `runtime.txt`, anders is het 3.13.

## Configuratie

Deze `figala.toml` in de root van de repository is dezelfde die de template gebruikt (de `predeploy` daarvan probeert het ook twee keer opnieuw, omdat een database
die een minuut geleden is aangemaakt nog kan herstarten):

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

- `config.wsgi` is het package waarin je `wsgi.py` staat.
- `predeploy` draait één keer per deployment met de nieuwe image, voordat het verkeer overschakelt; als een migratie mislukt, blijft de oude versie
  verkeer afhandelen.
- De gegenereerde secret key wordt bij de eerste deployment aangemaakt en blijft daarna hetzelfde.

De health check (`health`) moet met 2xx antwoorden als de app klaar is; tot die tijd gaat er geen verkeer naar de nieuwe versie.
## Django op Figala

- **De instellingen die ertoe doen** achter de proxy van Figala:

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

  Gebruik je een eigen domein, voeg het dan toe aan `CSRF_TRUSTED_ORIGINS`, anders antwoordt het inlogformulier van de admin met 403.
- **De database:** `DATABASE_URL` is een normaal `postgresql://`-adres; met `dj-database-url` of een paar regels met `urllib.parse` maak je er
  de `DATABASES`-vermelding van.
- **Statische bestanden:** WhiteNoise serveert ze vanuit de app (`whitenoise.middleware.WhiteNoiseMiddleware` direct na
  `SecurityMiddleware`); `collectstatic` draait in de build.
- **De admin-gebruiker:** `figala run -- python manage.py createsuperuser` voert het commando uit op je eigen machine met de variabelen van de
  service, en bereikt de database via een tunnel.
- **Geüploade media** blijven na een deployment niet op de schijf van de app staan: gebruik [bestandsopslag](../storage.md) met
  `django-storages`, of een volume.
- **Celery** (vanaf het Pro-abonnement): een tweede service met `start = "celery -A config worker"` in dezelfde `figala.toml`; de broker is een
  Valkey-container ernaast, zoals in de [Flask-handleiding](flask.md#flask-on-figala).

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de stijl van `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project. Meer: [Variabelen en secrets](../variables.md).
- Een nieuwe variabele is een secret (gemaskeerd, wordt nooit meer getoond), tenzij de naam een publiek prefix heeft.

## Hoe lang het duurt

De template ging vanuit een map in minder dan 5 minuten live bij een koude build (229 tot 287 seconden, 2026-11-19); latere builds hergebruiken de
cache.

## Als het misgaat

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de packagenaam in `start` klopt niet, `collectstatic` mislukt omdat een instelling een variabele nodig heeft die de build niet
  heeft (geef die een standaardwaarde), of het health-pad heeft geen slash aan het eind en antwoordt met een redirect.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
- De getallen waar elke app binnen moet blijven (requestgrootte, buildgeheugen, de sandbox): [Limieten](../limits.md).
