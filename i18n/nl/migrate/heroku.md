---
description: Verhuis een Heroku-app stap voor stap naar Figala: de Procfile als figala.toml, config vars, Heroku Postgres met een controle van het aantal rijen, Scheduler-jobs, het domein en wat er anders is.
nav: Vanaf Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Migreren vanaf Heroku

Een Heroku-app verhuist ongewijzigd naar Figala: dezelfde code, gestart met dezelfde commando's. De `Procfile` wordt `figala.toml`, de
config vars verhuizen met twee commando's en Figala kopieert de Postgres-database.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Heroku staat, is op 24 december 2026 gelezen in de documentatie van Heroku zelf ([bronnen](#sources)).

## 1. Zet de Procfile om naar figala.toml

| Op Heroku | Op Figala |
|---|---|
| `web:` in de `Procfile` | een service met `primary = true` en `start` |
| `worker:` en andere procestypen | een service met `type = "worker"` (abonnement Pro en hoger) |
| `release:` | `predeploy` op de webservice: het draait één keer vóór de omschakeling, en als het mislukt, blijft de oude versie staan |
| Heroku Scheduler | een service met `type = "cron"`, `schedule` (UTC) en `command` |
| Heroku Postgres | `[databases.db]` met `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"` als het de enige database is, of een Valkey-container naast Postgres |
| Buildpacks | gedetecteerd door [Railpack](https://railpack.com) op basis van de lockfile, of je `Dockerfile` |
| `heroku-postbuild` in `package.json` | verplaats het commando naar het script `build` |
| Dyno-grootte | `size` van de service; het geheugen van het abonnement wordt gedeeld door de services van het project |

Deze `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

wordt deze `figala.toml` in de root van de repository:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Daarna `npx figala deploy`. Net als op Heroku luistert de app op `PORT`; bind deze aan `0.0.0.0`.

## 2. Verhuis de variabelen

```bash
heroku config -a <app> -s > .env
```

Verwijder `DATABASE_URL`, `REDIS_URL` en de adressen van de andere add-ons uit het bestand: op Figala komen ze uit de eigen
resources van het project. Daarna:

```bash
figala env push .env
```

Elke waarde wordt opgeslagen als secret; met een agent is het `set_env`. Code die `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` of `DYNO` leest, heeft een eigen waarde van jou nodig. Verwijder het bestand `.env` als je klaar bent.

## 3. Kopieer de Postgres-database

Heroku Postgres accepteert verbindingen van buitenaf met SSL, behalve in Private Spaces en bij Shield-abonnementen. Vraag het adres op:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala kopieert de database voor je en vergelijkt aan beide kanten het aantal rijen in elke tabel. In het paneel is dit de pagina
**Migration**; met de API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` is het id van het compatibiliteitsrapport ([hoe je er een start](../migrate.md#the-compatibility-report)). De connection string wordt
versleuteld opgeslagen en verwijderd wanneer het kopiëren is afgelopen.

Handmatig, of vanuit een Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` voert de `psql` van je eigen computer via een tunnel uit op de Figala-database; er hoeft niets te worden opengezet naar het
internet.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app in alleen-lezen- of onderhoudsmodus
voor de definitieve kopie, of kopieer één keer om te testen en nog een keer vlak voor de omschakeling, naar een nieuwe database. Als de oude database extensies
gebruikt (`pgvector`, `postgis`), vermeld ze dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

## 4. Controleer en schakel daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer verhuist ([een live domein verhuizen](../domains.md#moving-a-live-domain-without-downtime)). Vervang bij je DNS-provider de `CNAME` naar `….herokudns.com` door de waarde die Figala toont. Heroku heeft een `ALIAS` of `ANAME` nodig voor een
rootdomein; wat Figala nodig heeft, staat onder [het apex-domein](../domains.md#the-apex-domain-examplecom).

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **De prijs ligt vast per project.** Pro kost €12 per maand exclusief btw voor maximaal 3 services in 1 GB geheugen, met de database
  daarbij inbegrepen. [Figala vs Heroku](https://figala.dev/compare/heroku) rekent drie workloads regel voor regel door, ook waar Heroku goedkoper is.
- **Het gratis abonnement** draait één webservice, één cronjob en een Postgres-database zonder creditcard; de app gaat in slaapstand na 15 minuten
  zonder requests.
- **De schijf:** het bestandssysteem van een dyno wordt bij elke herstart weggegooid. Op Figala kan een service een persistent `volume` hebben, en er
  is [bestandsopslag](../storage.md) voor uploads.
- **E-mail** is onderdeel van het platform: [app-e-mail](../email.md) vervangt een e-mail-add-on voor transactionele mail.
- **Eén regio**, Neurenberg in Duitsland. Op Heroku kies je tussen de Verenigde Staten en Europa.
- **Er is geen marktplaats voor add-ons.** Een service die je via een add-on gebruikt, blijft werken met een eigen adres en sleutel.
- Heroku heeft in 2026 aangekondigd dat nieuwe Enterprise Account-contracten alleen in beperkte gevallen beschikbaar zijn; voor klanten die met
  een kaart betalen, heeft het geen prijswijziging aangekondigd.

## Twee maanden tegoed

Met je laatste Heroku-factuur krijg je twee maanden Figala-kosten als tegoed, één keer per organisatie: [hoe je de factuur
opstuurt](../migrate.md#migration-credit).

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verhuis deze app van Heroku naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/heroku.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Heroku CLI-commando's](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Verbinding maken met Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Heroku Postgres-databases importeren en exporteren](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [De Procfile](https://devcenter.heroku.com/articles/procfile)
- [Releasefase](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dyno's: tijdelijk bestandssysteem](https://devcenter.heroku.com/articles/dynos)
- [Eigen domeinnamen](https://devcenter.heroku.com/articles/custom-domains)
- [Een update over Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
