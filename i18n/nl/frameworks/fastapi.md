---
description: Deploy een FastAPI-app met PostgreSQL op servers in de EU: de geteste figala.toml met uvicorn, migraties vóór elke release, asynchrone verbindingen, limieten en wat je doet als het mislukt.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# FastAPI deployen op Figala

Figala draait je FastAPI-app als server in de EU, met een beheerde PostgreSQL-database, eigen domeinen en e-mail. Deze
handleiding is op 2026-12-24 gecontroleerd met FastAPI 0.168, uvicorn 0.58 en asyncpg 0.32 op Python 3.13.

Het gratis abonnement draait één app met een eigen PostgreSQL zonder betaalkaart; de app gaat in slaapstand na 15 minuten zonder requests en wordt wakker bij
de volgende. Pro kost €12 per maand per project, exclusief btw: geen slaapstand, een eigen domein, herstel naar elke seconde van de afgelopen 14 dagen
([prijzen](https://figala.dev/pricing.md)).

## Deployen

- **Vanuit je map:** `npx figala deploy`. De CLI pakt de map in zonder `.env*`, `.git` en geïnstalleerde packages, bouwt die en
  wacht tot de app live is. Zonder account deployt de CLI toch en toont die een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag de agent om het project online te zetten op Figala en geef de URL `https://figala.dev/agents.md` mee.
- **Vanuit de template:** `figala templates deploy fastapi --repo my-app`.

Figala bouwt met Railpack: een `requirements.txt`, een `pyproject.toml` met `uv.lock`, `poetry.lock` of `pdm.lock`, of een
`Pipfile` maakt er een Python-app van. De Python-versie komt uit `.python-version` of `runtime.txt`, anders is het 3.13.

## Configuratie

Deze `figala.toml` in de root van de repository is degene die wij hebben gedraaid:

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

- `main:app` is het bestand en de variabele van je app; voor een package is het bijvoorbeeld `app.main:app`.
- `--forwarded-allow-ips '*'` zorgt dat uvicorn het oorspronkelijke schema leest, zodat redirects en `request.url` `https` aangeven. Alleen
  de proxy van Figala en de eigen services van het project kunnen de app bereiken, dus het is hier veilig om ze te vertrouwen.
- `predeploy` draait één keer per deployment met de nieuwe image, voordat het verkeer wordt omgezet; als dat mislukt, blijft de oude versie
  het verkeer afhandelen. Met Alembic is het `alembic upgrade head`.

De health check (`health`) moet met 2xx antwoorden wanneer de app klaar is; tot dat moment gaat er geen verkeer naar de nieuwe versie.
## FastAPI op Figala

- **De database** wordt bij de eerste deployment aangemaakt, en `DATABASE_URL` is een normaal `postgresql://`-adres. asyncpg accepteert
  het zoals het is:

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

- **SQLAlchemy** heeft de driver in het adres nodig: vervang `postgresql://` door `postgresql+asyncpg://` (asynchroon) of
  `postgresql+psycopg://` in je instellingen.
- **Meer workers:** `--workers 2` start twee processen; elk proces heeft een eigen connection pool en eigen geheugen. Op het gratis abonnement
  (512 MB) is één worker het juiste begin.
- **Achtergrondwerk:** een tweede service met een eigen `start` in dezelfde `figala.toml`, of een `cron`-service. Het gratis abonnement heeft ruimte
  voor een webservice en een cronjob; voor een permanente worker is Pro nodig.
- **Vectorzoekopdrachten:** `extensions = ["pgvector"]` onder `[databases.db]`.
- **WebSockets en server-sent events** werken; stuur minstens elke 30 seconden een heartbeat.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de vorm `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project. Meer: [Variabelen en secrets](../variables.md).
- Een nieuwe variabele is een secret (gemaskeerd, wordt nooit meer getoond), tenzij de naam een publiek prefix heeft.

## Hoelang het duurt

Onze testapp ging op 2026-12-24 in 5 minuten en 47 seconden van `figala deploy` naar een live adres, met een lege buildopslag: de eerste
build downloadt de build-image en Python en pakt ze uit. De tweede deployment van dezelfde app, met hergebruik van de geïnstalleerde packages, duurde 2 minuten en 3 seconden.

## Als het mislukt

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de app luistert op `127.0.0.1` in plaats van `0.0.0.0`, de modulenaam in `start` klopt niet, of een package heeft een
  systeembibliotheek nodig die niet in de image zit (gebruik dan een `Dockerfile`).
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
- De getallen waar elke app binnen moet passen (requestgrootte, buildgeheugen, de sandbox): [Limieten](../limits.md).
