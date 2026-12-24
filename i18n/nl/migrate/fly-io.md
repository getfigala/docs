---
description: Verhuis een Fly.io-app naar Figala: fly.toml als figala.toml, secrets, Managed Postgres via fly mpg proxy, volumes, geplande jobs, het domein en wat er anders is.
nav: Vanaf Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Migreren vanaf Fly.io

Een Fly.io-app is meestal een Dockerfile en een `fly.toml`. Figala bouwt dezelfde Dockerfile; `fly.toml` wordt `figala.toml`, en de
database verhuist via de eigen proxy van Fly.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Fly.io staat, is op 24 december 2026 gelezen in de eigen documentatie van Fly.io ([bronnen](#sources)).

## 1. Zet fly.toml om in figala.toml

Als het bestand niet in de repository staat, schrijft `fly config save -a <app>` het weg.

| In `fly.toml` | In `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; een bestand met de naam `Dockerfile` in de root wordt ook zonder deze sleutel gevonden |
| `[http_service] internal_port` | `port`, of laat het weg en luister op `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | elk een eigen service: het webproces met `primary = true`, de andere met `type = "worker"` (vanaf het Pro-abonnement) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, geplande Machines | een service met `type = "cron"`, `schedule` (UTC) en `command` |
| Managed Postgres | `[databases.db]` met `engine = "postgres"` |
| `<app>.internal` | de naam van de service als hostnaam, binnen het project |
| `primary_region`, `fly scale count` in meer regio's | niet beschikbaar: één regio, `replicas` voor meer instanties |

Een volledig voorbeeld:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Daarna `npx figala deploy`.

## 2. Verhuis de variabelen

Fly toont de naam van een secret, nooit de waarde. Je draaiende app heeft ze in zijn omgeving:

```bash
fly ssh console -a <app> -C printenv > .env
```

Bewaar alleen je eigen variabelen in het bestand: verwijder `FLY_*`, `PATH`, `HOME` en dergelijke, en `DATABASE_URL`, die op Figala uit de eigen
database van het project komt. Daarna:

```bash
figala env push .env
```

Elke waarde wordt opgeslagen als secret; met een agent is het `set_env`. Code die `FLY_REGION`, `FLY_APP_NAME` of `PRIMARY_REGION` leest, heeft een eigen waarde van jou nodig, of de regel kan weg. Verwijder het bestand `.env` als je klaar bent.

## 3. Kopieer de Postgres-database

Managed Postgres van Fly is niet bereikbaar vanaf het internet, dus kopieer de database vanaf je eigen computer. In de ene terminal:

```bash
fly mpg proxy <cluster id>
```

Deze luistert op `localhost:16380`. In een andere, met de gebruiker, het wachtwoord en de databasenaam van het cluster:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` voert de `psql` van je computer via een tunnel uit op de Figala-database; er hoeft niets te worden opengezet naar het
internet.

Voor het oudere, onbeheerde Fly Postgres is het `fly proxy 5432 -a <database app>`.

Vergelijk daarna het aantal rijen van je belangrijkste tabellen: `figala db query "select count(*) from users"`.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app in alleen-lezen- of onderhoudsmodus
voor de definitieve kopie, of kopieer één keer om te testen en nog een keer vlak voor de overstap, naar een nieuwe database. Als de oude database extensies gebruikt
(`pgvector`, `postgis`), zet die dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

## 4. Controleer, en zet dan het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer verhuist ([een live domein verhuizen](../domains.md#moving-a-live-domain-without-downtime)). Verwijder bij je DNS-provider de `A`- en `AAAA`-records van Fly voor de naam, en stel de `CNAME` in die Figala toont. Zie voor het rootdomein
[het apex-domein](../domains.md#the-apex-domain-examplecom).

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **Eén regio.** Als je app dicht bij gebruikers op meerdere continenten draait, is dat de kracht van Fly, en Figala vervangt die niet. Figala
  draait in Neurenberg, Duitsland, achter de edge van Cloudflare.
- **Een vaste prijs in plaats van verbruik.** Pro kost €12 per maand exclusief btw per project, met de database erbij inbegrepen.
  [Figala vs Fly.io](https://figala.dev/compare/fly) rekent drie workloads regel voor regel door, ook waar Fly.io goedkoper is.
- **Geen virtuele machine:** apps draaien als containers onder gVisor. Er is geen `ssh` naar de app; [eenmalige jobs](../cli.md#figala-job) voeren een commando uit
  met de image en de variabelen van de live versie.
- **Alleen HTTP, WebSocket en SSE** komen binnen vanaf het internet: een service met kaal TCP of UDP kan niet verhuizen.
- **De database** heeft op Pro herstel naar een tijdstip: elke seconde van de laatste 14 dagen.

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verhuis deze app van Fly.io naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/fly-io.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Referentie van fly.toml](https://docs.fly.io/reference/configuration)
- [Secrets](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: aanmaken en verbinden](https://docs.fly.io/postgres/create-and-connect)
- [Taken plannen](https://docs.fly.io/blueprints/task-scheduling)
- [Eigen domeinen](https://docs.fly.io/networking/custom-domain)
