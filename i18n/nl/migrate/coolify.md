---
description: Verhuis apps van een zelfgehoste Coolify-server naar Figala: resources als services, Docker Compose, omgevingsvariabelen, de Postgres-database, geplande taken, het domein, en wanneer je beter bij Coolify blijft.
nav: Vanaf Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Migreren vanaf Coolify

Coolify draait je apps op een server die je zelf onderhoudt. Als je naar Figala verhuist, zijn de server, de updates, de back-ups en de monitoring
niet langer jouw taak. Aan de apps zelf verandert weinig: Figala bouwt dezelfde Dockerfile, hetzelfde Compose-bestand en dezelfde Railpack-projecten.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Coolify staat, is op 24 december 2026 gelezen in de eigen documentatie van Coolify ([bronnen](#sources)).

## 1. Schrijf figala.toml

| Op Coolify | Op Figala |
|---|---|
| een applicatie uit Git, gebouwd met Nixpacks of Railpack | een service; Railpack detecteert die, meestal zonder configuratie |
| een applicatie met een Dockerfile | dezelfde `Dockerfile` |
| een Docker Compose-resource | `figala init --from docker-compose.yml` schrijft de `figala.toml` ([Docker Compose](../docker-compose.md)) |
| een kant-en-klare image | `type = "image"` met een exacte tag |
| Ports Exposes | `port`, of luister op `PORT` |
| Pre-deployment command | `predeploy`: dit draait in de nieuwe image vóór de omschakeling; Coolify draait het in de oude container |
| Post-deployment command | een [eenmalige job](../cli.md#figala-job) |
| Scheduled Tasks | een service met `type = "cron"`, `schedule` en `command`; het schema van Figala is in UTC, dat van Coolify volgt de tijdzone van de server |
| Persistent storage | `volume = { path = "/data", size = "1gb" }`, of [bestandsopslag](../storage.md) |
| een Postgres-resource | `[databases.db]` met `engine = "postgres"` |
| een one-click service (n8n, Umami, …) | een van de [templates](https://figala.dev/templates), of de image ervan |

Een volledig voorbeeld:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Daarna `npx figala deploy`. Eén Figala-project is één app met zijn services en één database; maak een project voor elke app op de server.

## 2. Verhuis de variabelen

Schakel op de pagina **Environment Variables** van de resource over naar de Developer view: die toont alle waarden in `.env`-formaat. Kopieer ze naar een
`.env`-bestand. Een vergrendelde waarde kun je niet teruglezen: haal die op waar hij vandaan kwam, of maak een nieuwe. Verwijder het adres van de database, want dat
komt op Figala van de eigen database van het project. Daarna:

```bash
figala env push .env
```

Elke waarde wordt als secret opgeslagen; met een agent is het `set_env`. Code die `COOLIFY_URL`, `COOLIFY_FQDN` of een `SERVICE_FQDN_…`-variabele leest, heeft een eigen waarde van jou nodig. Verwijder het `.env`-bestand als je klaar bent.

## 3. Kopieer de Postgres-database

Je hebt de server, dus er hoeft niets te worden opengezet. Via SSH, met de naam van de container van de database:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` draait de `psql` van je eigen computer op de Figala-database via een tunnel; er hoeft niets te worden opengezet naar het
internet.

Vergelijk daarna het aantal rijen van je belangrijkste tabellen: `figala db query "select count(*) from users"`. Een back-upbestand
dat Coolify heeft gemaakt, heeft het custom-formaat van `pg_dump`; `pg_restore --no-owner --no-acl -f dump.sql <file>` zet het om in SQL.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app voor de definitieve kopie in alleen-lezen- of onderhoudsmodus,
of kopieer één keer om te testen en vlak voor de omschakeling nog een keer, naar een nieuwe database. Als de oude database extensies gebruikt
(`pgvector`, `postgis`), zet die dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

## 4. Controleer en schakel daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer verhuist ([een live domein verhuizen](../domains.md#moving-a-live-domain-without-downtime)). Verwijder bij je DNS-provider het `A`-record dat naar je server wijst, en stel de `CNAME` in die Figala toont. Zie voor het hoofddomein
[het apex-domein](../domains.md#the-apex-domain-examplecom).

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wanneer je beter bij Coolify blijft

- **Veel kleine apps op één server:** de server kost hetzelfde, hoeveel apps er ook op draaien. Voor een bureau met tien kleine sites is Coolify
  goedkoper; [Figala vs Coolify](https://figala.dev/compare/coolify) toont de cijfers.
- **Je hebt root nodig**, onbewerkte TCP- of UDP-poorten, een GPU, of software die een hele machine wil.
- **Je beheert graag servers**, en iemand neemt het over als je op vakantie bent.

Wat Figala in jouw plaats doet: systeem- en database-updates, back-ups met een hersteltest, certificaten, monitoring, isolatie
tussen apps met gVisor, en e-mailbezorging. Pro kost €12 per maand exclusief btw per project.

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verhuis deze app van Coolify naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/coolify.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Omgevingsvariabelen](https://coolify.io/docs/applications/configuration/environment-variables)
- [Algemene configuratie: build packs, pre- en post-deployment](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Back-ups](https://coolify.io/docs/databases/backups)
- [Geplande taken](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domeinen](https://coolify.io/docs/core/networking/domains)
