---
description: Verplaats een app van Koyeb naar Figala: services en poorten als figala.toml, omgevingsvariabelen, de Postgres-database, het domein en wat er in 2026 bij Koyeb is veranderd.
nav: Vanaf Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Migreren vanaf Koyeb

Koyeb is in februari 2026 onderdeel geworden van Mistral AI en heeft aangekondigd dat het Starter-abonnement verdwijnt voor nieuwe gebruikers, terwijl bestaande organisaties houden
wat ze hebben. Als je een webapp en de bijbehorende Postgres-database wilt verplaatsen, is dit de weg naar Figala.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Koyeb staat, is op 24 december 2026 gelezen in de eigen documentatie van Koyeb ([bronnen](#sources)).

## 1. Schrijf figala.toml

Koyeb bewaart de instellingen van een service in het dashboard, niet in een bestand, dus schrijf ze één keer op:

| Op Koyeb | In `figala.toml` |
|---|---|
| een Web Service | een service met `primary = true` |
| een Worker | `type = "worker"` (Pro-abonnement en hoger) |
| Build command, Run command | `build`, `start`; laat ze weg waar het gedetecteerde commando klopt |
| `web:` in een `Procfile` | `start` |
| de opengestelde poort | `port`, of luister op `PORT` |
| HTTP-health check | `health` |
| een Volume | `volume = { path = "/data", size = "1gb" }` |
| een Database Service | `[databases.db]` met `engine = "postgres"` |
| een Secret | `figala env set KEY=value` |
| Autoscaling, meer regio's | niet beschikbaar: `replicas` is een vast aantal, in één regio |
| GPU-instances | niet beschikbaar |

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

[databases.db]
engine = "postgres"
```

Daarna `npx figala deploy`. De documentatie van Koyeb beschrijft geen pre-deploy-commando en geen cron; op Figala zijn dat `predeploy` en een service met
`type = "cron"`.

## 2. Verplaats de variabelen

Open in de Settings van de service, onder **Environment variables and files**, de optie **Bulk Edit**: die toont de variabelen als regels in de vorm `NAME=VALUE`. Kopieer
ze naar een `.env`-bestand. Een waarde die uit een Koyeb-secret komt, zie je met `koyeb secrets reveal <name>`. Laat het adres van de
database weg; dat komt op Figala van de eigen database van het project. Daarna:

```bash
figala env push .env
```

Elke waarde wordt als secret opgeslagen; met een agent is het `set_env`. Code die `KOYEB_PUBLIC_DOMAIN` of `KOYEB_APP_NAME` leest, heeft een eigen waarde van jou nodig. Verwijder het `.env`-bestand als je klaar bent.

## 3. Kopieer de Postgres-database

De connection string staat op het tabblad **Connection Details** van de Database Service; het oogpictogram toont het wachtwoord. Laat `sslmode=require` aan het einde staan.

Figala kopieert de database voor je en vergelijkt het aantal rijen in elke tabel aan beide kanten. In het paneel is dat de
pagina **Migration**; met de API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` is die van het compatibiliteitsrapport ([hoe je er een start](../migrate.md#the-compatibility-report)). De connection string wordt
versleuteld opgeslagen en verwijderd wanneer de kopie klaar is.

Handmatig:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` voert de `psql` van je eigen computer uit op de Figala-database, via een tunnel; er hoeft niets te worden opengesteld naar het
internet.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app in alleen-lezen- of onderhoudsmodus
voor de definitieve kopie, of kopieer één keer om te testen en nog een keer vlak voor de overstap, naar een nieuwe database. Als de oude database extensies gebruikt
(`pgvector`, `postgis`), zet die dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

## 4. Controleer en zet daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer overgaat ([een live domein verplaatsen](../domains.md#moving-a-live-domain-without-downtime)). Vervang bij je DNS-provider de `CNAME` naar `….cname.koyeb.app` door die welke Figala toont.

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **Een vaste prijs per project.** Pro kost €12 per maand exclusief btw voor maximaal 3 services in 1 GB geheugen, inclusief de database
  ([prijzen](https://figala.dev/pricing.md)).
- **Het gratis abonnement** draait één webservice, één cronjob en een Postgres-database zonder betaalkaart, ook voor commercieel gebruik; de app gaat in slaapstand na 15
  minuten zonder requests.
- **Eén regio**, Neurenberg in Duitsland, en geen GPU's. Voor het serveren van AI-modellen blijft Koyeb de betere keuze.
- **E-mail** is onderdeel van het platform: [app-e-mail](../email.md) via SMTP.

## Twee maanden tegoed

Met je laatste factuur van Koyeb krijg je twee maanden Figala-kosten als tegoed, één keer per organisatie: [hoe je de factuur
opstuurt](../migrate.md#migration-credit).

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verplaats deze app van Koyeb naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/koyeb.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Koyeb sluit zich aan bij Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Omgevingsvariabelen](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Builden vanuit Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Databases](https://www.koyeb.com/docs/databases)
- [Referentie van de Koyeb CLI](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domeinen](https://www.koyeb.com/docs/run-and-scale/domains)
