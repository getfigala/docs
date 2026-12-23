---
description: Zet een docker-compose.yml om in een figala.toml en deploy die: containers als services, Postgres, MariaDB of Redis als de beheerde database, wachtwoorden als verwijzingen, en een lijst van wat geen equivalent heeft.
nav: Deployen vanuit Docker Compose
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Deployen vanuit een Docker Compose-bestand

Figala leest je `docker-compose.yml` en schrijft de bijbehorende [`figala.toml`](/docs/figala-toml). Je controleert het bestand
en deployt het daarna. De conversie maakt niets aan en vereist geen account.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

Het antwoord bevat het bestand in `data.toml`, wat je erover moet weten in `data.notes`, en de variabelen die je zelf moet
instellen in `data.set_after`. Om het bestand in één stap te schrijven:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

Met de CLI (0.3.0 of nieuwer) doe je hetzelfde met `figala init` in de map van het Compose-bestand, of met
`figala init --from docker-compose.prod.yml` voor een ander bestand. Een agent die aan de MCP-server is gekoppeld, roept
`validate_config` aan met de tekst van het bestand in `compose`.

## Wat wordt wat

| In Compose | Op Figala |
|---|---|
| een service met `ports` | een openbare service met een eigen HTTPS-adres |
| een service zonder `ports` | een worker, alleen binnen het project bereikbaar onder zijn eigen naam |
| `build` | hetzelfde Dockerfile, gebouwd op Figala |
| `image` | dezelfde image; de opmerking waarschuwt als de tag ontbreekt of `latest` is |
| de container `postgres`, `mariadb` of `mysql` | de beheerde [database](/docs/databases) van het project, met back-ups |
| `redis` of `valkey` ernaast | een container binnen het project; de beheerde database als er geen andere is |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` en dergelijke | verwijzingen naar de beheerde database: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` en vergelijkbare willekeurige strings | een gegenereerd secret, gedeeld door de services die het al deelden |
| andere wachtwoorden en API-sleutels | weggelaten en vermeld: je stelt ze in met `figala env set` |
| `http://localhost:8000` voor een gepubliceerde poort | het openbare adres van die service: `${{web.PUBLIC_URL}}` |
| een benoemd volume, of een map die vanaf de host is gemount | een volume; de inhoud wordt niet gekopieerd |
| een eenmalige migratieservice met dezelfde image | `predeploy`: wordt één keer uitgevoerd vóór elke nieuwe versie |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | weggelaten: het platform doet dat werk |

Geen enkel wachtwoord uit het Compose-bestand komt in `figala.toml` of in het antwoord terecht.

## Een voorbeeld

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

wordt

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

`STRIPE_API_KEY` staat in `set_after`, en de proxy staat in de opmerkingen als weggelaten.

## Deployen

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` past `figala.toml` toe: het maakt de services en de database aan, start de services die vanuit een
image draaien en bouwt daarna de hoofdservice. Elke andere service die vanuit de map wordt gebouwd, deploy je met `--service`. Een
variabele wordt van kracht bij de volgende deployment.

Dit project heeft het Pro-abonnement nodig: het gratis abonnement heeft één webservice en één cronservice per project, en Pro biedt ruimte
voor drie services naast de database.

## Wat niet wordt overgenomen

- **De data.** Laad de oude Postgres-database zoals in [Migreren vanaf een ander platform](/docs/migrate), of met `pg_restore`
  via `figala db connect`. De inhoud van volumes wordt niet gekopieerd.
- **Losse bestanden die vanaf de host zijn gemount** (`./nginx.conf:/etc/nginx/nginx.conf`): zet ze in de image met `COPY`.
- **De Docker-socket, hostnetwerken, geprivilegieerde containers, UDP-poorten.** Apps draaien van elkaar geïsoleerd in gVisor;
  een container die andere containers beheert, werkt niet.
- **`profiles`, `include` en `extends`**: services achter een profiel worden weggelaten, bestanden die via include zijn opgenomen, worden niet gelezen. Voeg
  ze eerst samen met `docker compose config`.
- **Meer dan één volume per service**: het eerste blijft behouden, de opmerking noemt de andere.

Het Compose-bestand mag maximaal 64 KiB groot zijn, met maximaal 30 services.
