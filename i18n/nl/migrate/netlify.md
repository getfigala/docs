---
description: Verplaats een site of app van Netlify naar Figala: netlify.toml, Netlify Functions en Forms, omgevingsvariabelen, geplande functies, de database, het domein en wat er anders is.
nav: Vanaf Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Migreren vanaf Netlify

Een statische site verhuist naar Figala met twee regels configuratie. Een app met een servergedeelte draait als één langlopende server in plaats van als
functies. Voor functies, formulieren en geplande functies is een kleine wijziging in de code nodig.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Netlify staat, is op 24 december 2026 gelezen in de eigen documentatie van Netlify ([bronnen](#sources)).

## 1. Controleer de code

Start een [compatibiliteitsrapport](../migrate.md#the-compatibility-report): het leest de repository en vermeldt elk van deze punten met de bestanden.

| Op Netlify | Op Figala |
|---|---|
| `[build] command` | `build`, alleen als het gedetecteerde commando niet klopt |
| `[build] publish` van een statische site | een service met `type = "static"`; de uitvoermap van de build wordt herkend |
| `[build] base` | `root` |
| `netlify/functions/` | routes van de app (route handlers van Next.js, Express, Hono) of een aparte service |
| `schedule` van een functie | een service met `type = "cron"`, `schedule` (UTC op beide) en een `command`; de limiet van 30 seconden vervalt |
| `netlify/edge-functions/` | middleware of routes op Node |
| `[[redirects]]`, `[[headers]]` | die van het framework zelf |
| Netlify Forms (`data-netlify="true"`) | een route die het formulier ontvangt en verstuurt met [app-e-mail](../email.md) |
| Netlify Blobs | [bestandsopslag](../storage.md) met elke S3-client |
| `URL`, `DEPLOY_PRIME_URL` | een eigen variabele |

`figala.toml` voor een statische site:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Voor een app met een server en een geplande job:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Voer daarna `npx figala deploy` uit. Verwijder de Netlify-adapter van het framework (`@netlify/plugin-nextjs`, `@astrojs/netlify` en dergelijke) en gebruik de Node-adapter
ervan; de [frameworkgidsen](../frameworks/README.md) laten zien hoe.

## 2. Verplaats de variabelen

```bash
netlify env:list --plain --context production > .env
```

Netlify geeft de waarde van een variabele die als secret is gemarkeerd niet terug: haal die waarden op waar ze vandaan kwamen, of maak nieuwe aan. Daarna:

```bash
figala env push .env
```

Elke waarde wordt als secret opgeslagen; met een agent is het `set_env`. Zonder `--context production` schrijft Netlify de waarden van de lokale ontwikkelomgeving weg. Verwijder het bestand `.env` als je klaar bent.

## 3. Kopieer de Postgres-database

Als je gegevens bij een andere provider staan (Neon, Supabase), kun je ze daar laten en alleen de variabele verplaatsen. Voor een Netlify Database toont dit de
connection string met het wachtwoord:

```bash
netlify database status --branch production --show-credentials
```

De documentatie van Netlify vermeldt niet of dat adres van buiten Netlify bereikbaar is. Probeer het eerst met `psql`. Als het bereikbaar is:

Figala kopieert de database voor je en vergelijkt aan beide kanten het aantal rijen in elke tabel. In het paneel is dat de
pagina **Migration**; met de API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` is die van het compatibiliteitsrapport ([hoe je er een start](../migrate.md#the-compatibility-report)). De connection string wordt
versleuteld opgeslagen en verwijderd zodra het kopiëren is afgelopen.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app in alleen-lezen- of onderhoudsmodus
voor de definitieve kopie, of kopieer één keer om te testen en nog een keer vlak voor de overstap, naar een nieuwe database. Als de oude database extensies gebruikt
(`pgvector`, `postgis`), zet ze dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

## 4. Controleer en zet daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer overgaat ([een live domein verplaatsen](../domains.md#moving-a-live-domain-without-downtime)). Vervang bij je DNS-provider de `CNAME` naar `….netlify.app` door degene die Figala toont; verwijder voor een hoofddomein het `A`-record `75.2.60.5`
en volg [het apex-domein](../domains.md#the-apex-domain-examplecom). Als de nameservers van Netlify zijn, verplaats de zone dan eerst naar een DNS-provider: Figala
beheert geen DNS-zones.

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **Een server, geen functies:** WebSockets werken, het geheugen blijft behouden tussen requests en een request wordt niet afgebroken bij de tijdslimiet van een functie; de
  eerste byte moet binnen 125 seconden aankomen.
- **Een vaste prijs, geen credits.** Netlify rekent bandbreedte, rekenkracht en requests af in credits. Op Figala kost Pro €12 per maand zonder btw per project, met
  de database, 2.500 e-mails en 500 GB verkeer inbegrepen, en zonder kosten voor overschrijding ([prijzen](https://figala.dev/pricing.md)).
- **Als je alleen een statische site hebt**, is het gratis abonnement van Netlify misschien alles wat je nodig hebt: het stopt bij 300 credits per maand en levert vanaf een wereldwijd netwerk.
  Figala levert statische bestanden vanuit Neurenberg via de edge van Cloudflare.
- **Geen split testing, geen visuele editor, geen identiteitsservice.**

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verplaats deze app van Netlify naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/netlify.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Configuratie via bestanden](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Omgevingsvariabelen](https://docs.netlify.com/build/environment-variables/get-started)
- [Geheime waarden](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Geplande functies](https://docs.netlify.com/build/functions/scheduled-functions)
- [Netlify Database CLI](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [Externe DNS](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Prijswijzigingen, april 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
