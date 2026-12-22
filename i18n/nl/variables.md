---
description: "Omgevingsvariabelen op Figala: standaard secrets, publieke prefixes, waarden tijdens de build, scopes, verwijzingen naar databases en andere services, gegenereerde secrets en de automatische variabelen."
nav: Variabelen en secrets
updated: 2026-11-20
source: variables.md
source_hash: aaa2802f7b5c4ef7
translation: machine
---
# Variabelen en secrets

Configuratie die geen code is, hoort in variabelen: sleutels, wachtwoorden, adressen, feature flags. Een nieuwe variabele is een
**secret**, tenzij de naam een publieke prefix heeft: de waarde van een secret wordt versleuteld, gemaskeerd in de buildlog en komt nooit
terug uit de API, de CLI of een MCP-tool.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Met MCP: `set_env` en `get_env`. Een wijziging wordt van kracht bij de volgende deployment; `figala redeploy` deployt de live
versie opnieuw zonder build.

## Publieke prefixes en buildtijd

Namen die beginnen met `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` of `GATSBY_`
zijn niet geheim en worden ook aan de build meegegeven, omdat het framework ze in de code zet die de browser krijgt.
Als je er een wijzigt, is een nieuwe build nodig (`figala deploy`, of een push). Elke andere variabele kun je met
`--build` beschikbaar maken voor de build.

## Scopes

Een variabele hoort bij een service (de standaard), een omgeving, een project of de organisatie (`--scope`). De nauwste
scope wint: de waarde van een service overschrijft die van de omgeving, die weer die van het project overschrijft.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Verwijzingen

Een waarde kan met `${{name.KEY}}` verwijzen naar een andere resource in dezelfde omgeving. De verwijzing wordt bij elke deployment opgelost,
dus heeft altijd de actuele waarde; een verwijzing naar een secret is zelf ook een secret.

| Verwijzing | Waarde |
|---|---|
| `${{db.DATABASE_URL}}` | de database `db` ([Databases](databases.md#the-variables-the-app-gets) noemt elke sleutel) |
| `${{api.PRIVATE_URL}}` | `http://api`: de service `api` binnen het netwerk van het project |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: het publieke adres van `web` |
| `${{files.S3_BUCKET}}` | de bucket `files` en de bijbehorende `S3_*`-sleutels ([Bestandsopslag](storage.md)) |
| `${{mail.SMTP_URL}}` | app-e-mail met de eigen SMTP-inloggegevens van de service ([App-e-mail](email.md)) |

Een onbekende verwijzing laat de deployment mislukken met `deploy.variables_unresolved`; de vorige versie blijft draaien.

## In figala.toml

Niet-geheime waarden en verwijzingen kunnen in het bestand staan; secrets nooit.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` maakt bij de eerste deploy een willekeurig secret aan (64 hexadecimale tekens) en behoudt het daarna: de
templates gebruiken het voor sessie- en encryptiesleutels.

## Automatische variabelen

Elke service krijgt deze; de namen zijn gereserveerd, net als elke naam die met `FIGALA_` begint.

| Variabele | Waarde |
|---|---|
| `PORT` | de poort waarop de app moet luisteren, op `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production`, of de naam van de preview (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | de id van de draaiende deployment |
| `FIGALA_PUBLIC_URL` | het publieke adres van de service, als die er een heeft |

## Lokale ontwikkeling

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` schrijft geen secrets naar schijf en bereikt de database via een lokale tunnel.
