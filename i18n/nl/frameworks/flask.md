---
description: Deploy een Flask-app met PostgreSQL op servers in de EU: de geteste figala.toml met gunicorn, een migratiecommando vóór elke release, proxyheaders, limieten en wat je doet als het misgaat.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Flask deployen op Figala

Figala draait je Flask-app met gunicorn op servers in de EU, met een beheerde PostgreSQL-database, eigen domeinen en
e-mail. Deze handleiding is op 2026-12-24 gecontroleerd met Flask 3.1, gunicorn 27 en psycopg 3.3 op Python 3.13.

Het gratis abonnement draait één app met een eigen PostgreSQL, zonder creditcard; de app gaat na 15 minuten zonder requests in slaapstand en wordt wakker bij
de volgende. Pro kost €12 per maand per project, exclusief btw: geen slaapstand, een eigen domein, herstel naar elke seconde van de laatste 14 dagen
([prijzen](https://figala.dev/pricing.md)).

## Deployen

- **Vanuit je map:** `npx figala deploy`. De CLI pakt de map in zonder `.env*`, `.git` en geïnstalleerde packages, buildt die en
  wacht tot de app live is. Zonder account wordt de app toch gedeployd en toont de CLI een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag de agent om de app online te zetten op Figala en geef `https://figala.dev/agents.md` mee.
- **Vanuit de template:** `figala templates deploy flask --repo my-app`.

Figala buildt met Railpack: een `requirements.txt`, een `pyproject.toml` met `uv.lock`, `poetry.lock` of `pdm.lock`, of een
`Pipfile` maakt er een Python-app van. De Python-versie komt uit `.python-version` of `runtime.txt`, anders is het 3.13.

## Configuratie

Deze `figala.toml` in de root van de repository is de versie die wij hebben gedraaid:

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

- `app:app` is het bestand en de variabele van je app; met een factory is het `"app:create_app()"`.
- gunicorn moet in je `requirements.txt` staan: `flask run` is de ontwikkelserver.
- `predeploy` draait één keer per deployment met de nieuwe image, voordat het verkeer wordt omgezet; als het mislukt, blijft de oude versie
  het verkeer afhandelen. Hier is het een commando van de app zelf (`@app.cli.command("migrate")`); met Flask-Migrate is het `flask db upgrade`.

De health check (`health`) moet met 2xx antwoorden zodra de app klaar is; tot die tijd wordt er geen verkeer naar de nieuwe versie omgezet.
## Flask op Figala

- **De database** wordt bij de eerste deployment aangemaakt, en `DATABASE_URL` is een gewoon `postgresql://`-adres, dat psycopg 3
  ongewijzigd accepteert. Vervang bij SQLAlchemy met psycopg 3 `postgresql://` door `postgresql+psycopg://`.
- **HTTPS achter de proxy:** Figala beëindigt HTTPS op de edge en geeft het oorspronkelijke schema door. Voor `url_for(..., _external=True)`
  en veilige redirects wrap je de app één keer:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **De sessiesleutel:** `SECRET_KEY = { generate = "secret" }` onder `[services.web.env]` maakt er een aan bij de eerste deployment en
  behoudt die daarna.
- **Geheugen:** elke gunicorn-worker is een eigen proces. Met twee workers past een kleine app in de 512 MB van het gratis abonnement; voeg threads
  (`--threads 4`) toe voordat je workers toevoegt.
- **Achtergrondwerk** (vanaf het Pro-abonnement): een tweede service met een eigen `start`, bijvoorbeeld `celery -A app worker`, in dezelfde
  `figala.toml`. De broker is een Valkey-container ernaast, bereikbaar op `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **Geüploade bestanden** blijven na een deployment niet op de schijf van de app staan: gebruik [bestandsopslag](../storage.md) of een volume.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de stijl van `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project. Meer: [Variabelen en secrets](../variables.md).
- Een nieuwe variabele is een secret (gemaskeerd, wordt nooit meer getoond), tenzij de naam een openbaar prefix heeft.

## Hoe lang het duurt

Onze testapp ging op 2026-12-24 in 2 minuten en 27 seconden van `figala deploy` naar een live adres, in een project dat al eerder een Python-app
had gebuild. De allereerste build van een project duurt 4 tot 6 minuten, omdat daarbij de build-image wordt gedownload en uitgepakt.

## Als het misgaat

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: gunicorn ontbreekt in `requirements.txt`, de app luistert op `127.0.0.1` in plaats van `0.0.0.0`, of de modulenaam
  in `start` is onjuist.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
- De getallen waar elke app binnen moet blijven (requestgrootte, buildgeheugen, de sandbox): [Limieten](../limits.md).
