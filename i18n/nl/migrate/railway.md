---
description: Verhuis een Railway-project naar Figala: railway.json of railway.toml als figala.toml, variabelen, Railway Postgres met een controle van het aantal rijen, volumes, cron, het domein, en wat er anders is.
nav: Vanaf Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Migreren vanaf Railway

Een Railway-project verhuist service voor service naar Figala: hetzelfde startcommando, dezelfde buildtool (beide gebruiken Railpack), één Postgres-database
en de bijbehorende variabelen.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Railway staat, is op 24 december 2026 gelezen in de eigen documentatie van Railway ([bronnen](#sources)).

## 1. Schrijf figala.toml

Railway leest `railway.json` en `railway.toml` tot 1 januari 2027; daarna telt alleen het nieuwere `.railway/railway.ts`. Als je
het bestand toch moet herschrijven, is dit wat elke sleutel op Figala wordt:

| Op Railway | In `figala.toml` |
|---|---|
| een service van het project | `[services.<name>]`; de openbare krijgt `primary = true` |
| `build.buildCommand` | `build`, alleen als het gedetecteerde commando niet klopt |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | een service met `type = "cron"`, `schedule` (UTC) en `command` |
| `deploy.numReplicas` | `replicas` |
| een volume | `volume = { path = "/data", size = "1gb" }` |
| de Postgres-service | `[databases.db]` met `engine = "postgres"` |
| de Redis-service | `engine = "valkey"` als het de enige database is, of een Valkey-container naast Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: dezelfde syntaxis, met de naam die je de database hebt gegeven |
| privénetwerk (`<service>.railway.internal`) | `<service>` als hostnaam, binnen het project |

Een volledig voorbeeld:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Daarna `npx figala deploy`. Net als op Railway luistert de app op `PORT`. Een worker heeft het Pro-abonnement nodig; het gratis abonnement draait één webservice
en één cronjob.

## 2. Verhuis de variabelen

```bash
railway variable list --kv -s <service> > .env
```

Verwijder `DATABASE_URL` en de andere adressen van Railways eigen services uit het bestand: op Figala komen die uit de eigen
resources van het project. Daarna:

```bash
figala env push .env
```

Elke waarde wordt opgeslagen als secret; met een agent is het `set_env`. Code die `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` of `RAILWAY_GIT_COMMIT_SHA` leest, heeft een eigen waarde van jou nodig. Verwijder het bestand `.env` als je klaar bent.

## 3. Kopieer de Postgres-database

De databases van Railway zijn standaard privé. Voeg voor het kopiëren **Public Access** toe in de Settings van de Postgres-service, onder Networking; het
adres staat daarna in de variabele `DATABASE_PUBLIC_URL`. Railway brengt het uitgaande verkeer in rekening. Zet de toegang na de overstap weer
uit.

Figala kopieert de database voor je en vergelijkt aan beide kanten het aantal rijen in elke tabel. In het paneel is dat de pagina
**Migration**; met de API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` is die van het compatibiliteitsrapport ([hoe je er een start](../migrate.md#the-compatibility-report)). De connection string wordt
versleuteld opgeslagen en verwijderd wanneer het kopiëren eindigt.

Handmatig:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` voert de `psql` van je eigen computer via een tunnel uit op de Figala-database; er hoeft niets te worden opengezet naar
het internet.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app voor de definitieve kopie in alleen-lezen- of onderhoudsmodus,
of kopieer één keer om te testen en nog een keer vlak voor de overstap, naar een nieuwe database. Als de oude database extensies gebruikt
(`pgvector`, `postgis`), vermeld die dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

## 4. Controleer en zet daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer verhuist ([een live domein verhuizen](../domains.md#moving-a-live-domain-without-downtime)). Vervang bij je DNS-provider de `CNAME` naar Railway door die welke Figala toont, en verwijder na de overstap Railways eigen `TXT`-record
voor verificatie.

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **Een vaste prijs in plaats van verbruik.** Railway rekent geheugen, processor, volume en verkeer af op verbruik. Op Figala kost Pro €12 per maand
  exclusief btw per project, met de database, en dat bedrag groeit niet: bij de limiet wordt de app trager of start hij opnieuw, en je krijgt een melding bij 80%.
  [Figala vs Railway](https://figala.dev/compare/railway) rekent drie workloads regel voor regel door, ook waar Railway goedkoper is.
- **Geheugen heeft een plafond.** Railway laat een service meegroeien met de belasting. Op Figala delen de services van een project het geheugen van het abonnement: 1 GB op Pro,
  4 GB op Business. Een app met korte, hoge pieken is mogelijk beter af met afrekening op verbruik.
- **Eén regio**, Neurenberg in Duitsland.
- **E-mail** is onderdeel van het platform: [app-e-mail](../email.md) via SMTP.
- **Agents:** Figala heeft een [gehoste MCP-server](../mcp.md) en een CLI met JSON-uitvoer; een agent kan deployen voordat er iemand is ingelogd, en jij
  [claimt de app](../claim.md) met een link.

## Twee maanden tegoed

Met je laatste Railway-factuur krijg je twee maanden Figala-kosten als tegoed, één keer per organisatie: [hoe je die
opstuurt](../migrate.md#migration-credit).

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verhuis deze app van Railway naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/railway.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Infrastructure as Code, met het einde van railway.json en railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Referentie voor Config as Code](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL op Railway](https://docs.railway.com/databases/postgresql)
- [Health checks en de variabele PORT](https://docs.railway.com/deployments/healthchecks)
- [Werken met domeinen](https://docs.railway.com/networking/domains/working-with-domains)
- [Referentie voor variabelen](https://docs.railway.com/variables/reference)
