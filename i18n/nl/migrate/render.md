---
description: Een Render-app naar Figala verhuizen: render.yaml als figala.toml, omgevingsvariabelen, Render Postgres met een controle van het aantal rijen, cronjobs, schijven, het domein en wat er anders is.
nav: Vanaf Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Migreren vanaf Render

Render en Figala beschrijven een app op dezelfde manier: webservices, workers, cronjobs en een Postgres-database, met een buildcommando, een
startcommando en een pre-deploycommando. Het grootste deel van `render.yaml` neem je regel voor regel over.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Render staat, is op 24 december 2026 gelezen in de eigen documentatie van Render ([bronnen](#sources)).

## 1. Zet render.yaml om naar figala.toml

| In `render.yaml` | In `figala.toml` |
|---|---|
| `type: web` | een service met `primary = true` |
| `type: worker` | `type = "worker"` (abonnement Pro en hoger) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) en `command` |
| `type: pserv` (privéservice) | `type = "worker"` met een `port`: andere services kunnen hem bereiken, het internet niet |
| statische site | `type = "static"` |
| `buildCommand` | `build`, alleen als het gedetecteerde commando niet klopt |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` met `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` met `engine = "postgres"` |
| `fromDatabase` | de verwijzing `${{db.DATABASE_URL}}` |
| `envVars` met `sync: false` | `figala env set KEY=value` |
| `autoscaling` | niet beschikbaar: `replicas` is een vast aantal, 0 tot 10 |

Een volledig voorbeeld:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Voer daarna `npx figala deploy` uit. Render verwacht poort 10000, tenzij je iets anders opgeeft; Figala stelt `PORT` in, dus lees die variabele uit in plaats van een vast
nummer te gebruiken, en bind aan `0.0.0.0`.

## 2. Verhuis de variabelen

De documentatie van Render beschrijft het importeren van een `.env`-bestand, maar geen export: kopieer de waarden van de pagina **Environment** van de service naar een
`.env`-bestand. Laat het adres van de database weg: op Figala komt dat van de eigen database van het project. Daarna:

```bash
figala env push .env
```

Elke waarde wordt als secret opgeslagen; met een agent is het `set_env`. Code die `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` of `RENDER_GIT_COMMIT` leest, heeft een eigen waarde van jou nodig. Verwijder het `.env`-bestand als je klaar bent.

## 3. Kopieer de Postgres-database

De **externe URL** staat op de Info-pagina van de database. Render accepteert standaard verbindingen van buitenaf en weigert ze zonder SSL, dus laat
`sslmode=require` aan het einde staan; als je de adressen hebt beperkt, sta de kopie dan toe zolang die duurt.

Figala kopieert de database voor je en vergelijkt het aantal rijen in elke tabel aan beide kanten. In het paneel is dat de pagina
**Migration**; met de API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` is die van het compatibiliteitsrapport ([hoe je er een start](../migrate.md#the-compatibility-report)). De connection string wordt
versleuteld opgeslagen en verwijderd wanneer de kopie klaar is.

Handmatig:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` voert de `psql` van je eigen computer uit op de Figala-database, via een tunnel; er hoeft niets te worden opengezet naar het
internet.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app in alleen-lezen- of onderhoudsmodus
voor de definitieve kopie, of kopieer één keer om te testen en nog een keer vlak voor de overstap, naar een nieuwe database. Als de oude database extensies gebruikt
(`pgvector`, `postgis`), zet die dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

Een gratis Render Postgres-database verloopt 30 dagen nadat die is aangemaakt: kopieer hem vóór die tijd. De gratis database van Figala heeft zo'n
datum niet.

## 4. Controleer en zet daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer overgaat ([een live domein verhuizen](../domains.md#moving-a-live-domain-without-downtime)). Vervang bij je DNS-provider de `CNAME` naar `….onrender.com` door de waarde die Figala toont. Verwijder voor een hoofddomein het `A`-record
`216.24.57.1` en volg [het apex-domein](../domains.md#the-apex-domain-examplecom).

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **De prijs geldt per project, niet per service.** Pro kost €12 per maand zonder btw voor maximaal 3 services in 1 GB geheugen, met
  de database daarbij inbegrepen. Bij Render zijn de instances, de database en het verkeer boven de hoeveelheid van het abonnement aparte posten.
  [Figala vs Render](https://figala.dev/compare/render) rekent drie workloads regel voor regel door, ook waar Render goedkoper is.
- **Verkeer wordt niet in rekening gebracht.** De Hobby-workspace van Render bevat 5 GB, en meer kost $0.15 per GB.
- **Het gratis abonnement** draait één webservice, één cronjob en een Postgres-database zonder creditcard; de app gaat in slaapstand na 15 minuten
  zonder verzoeken, net als een gratis webservice van Render.
- **Geen autoscaling**, en **één regio**: Neurenberg in Duitsland. Render heeft ook regio's in de VS en in Azië.
- **E-mail** is onderdeel van het platform: [app-e-mail](../email.md) via SMTP, op poorten die open zijn.

## Twee maanden tegoed

Met je laatste factuur van Render krijg je twee maanden Figala-kosten als tegoed, één keer per organisatie: [hoe je de factuur
opstuurt](../migrate.md#migration-credit).

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verhuis deze app van Render naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/render.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Blueprint-specificatie](https://render.com/docs/blueprint-spec)
- [Omgevingsvariabelen](https://render.com/docs/configure-environment-variables)
- [Verbinding maken met Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Back-ups van Render Postgres](https://render.com/docs/postgresql-backups)
- [Webservices: de poort](https://render.com/docs/web-services)
- [Gratis instances](https://render.com/docs/free)
- [Eigen domeinen](https://render.com/docs/custom-domains)
- [Nieuwe workspace-abonnementen](https://render.com/blog/better-pricing-for-fast-growing-teams)
