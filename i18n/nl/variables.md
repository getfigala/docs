---
description: Omgevingsvariabelen op Figala: standaard secret, publieke prefixen, waarden tijdens de build, scopes, verwijzingen naar databases en andere services, gegenereerde secrets en de automatische variabelen.
nav: Variabelen en secrets
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Variabelen en secrets

Configuratie die geen code is, zet je in variabelen: sleutels, wachtwoorden, adressen, featureflags. Een nieuwe variabele is een
**secret**, tenzij de naam een publieke prefix heeft: de waarde van een secret is versleuteld, wordt gemaskeerd in de buildlog en komt niet
terug als je de variabelen opvraagt. In [Hoe er met secrets wordt omgegaan](secrets.md) staat wie een secret nog kan lezen en wat je moet doen als er een
uitlekt.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Met MCP: `set_env` en `get_env`. Een wijziging gaat in bij de volgende deployment; `figala redeploy` deployt de live
versie opnieuw zonder build.

## Publieke prefixen en de build

Namen die beginnen met `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` of `GATSBY_`
zijn niet secret en worden ook aan de build doorgegeven, omdat het framework ze in de code zet die de browser krijgt.
Als je er een wijzigt, is een nieuwe build nodig (`figala deploy` of een push). Elke andere variabele kun je beschikbaar maken voor de build met
`--build`.

## Scopes

Een variabele hoort bij een service (de standaard), een omgeving, een project of de organisatie (`--scope`). De specifiekere
scope wint: de waarde van een service overschrijft die van de omgeving, die weer die van het project overschrijft.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Verwijzingen

Een waarde kan met `${{name.KEY}}` verwijzen naar een andere resource in dezelfde omgeving. De verwijzing wordt bij elke deployment opgelost,
zodat ze altijd de actuele waarde heeft; een verwijzing naar een secret is zelf ook een secret.

| Verwijzing | Waarde |
|---|---|
| `${{db.DATABASE_URL}}` | de database `db` ([Databases](databases.md#the-variables-the-app-gets) bevat alle sleutels) |
| `${{api.PRIVATE_URL}}` | `http://api`: de service `api` binnen het netwerk van het project |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: het publieke adres van `web` |
| `${{files.S3_BUCKET}}` | de bucket `files` en de bijbehorende `S3_*`-sleutels ([Bestandsopslag](storage.md)) |
| `${{mail.SMTP_URL}}` | app-e-mail met de eigen SMTP-inloggegevens van de service ([App-e-mail](email.md)) |

Een onbekende verwijzing stopt de deployment voordat de build begint (`build.variables_unresolved`, met de naam van de
verwijzing); de vorige versie blijft draaien.

## In figala.toml

Waarden die niet secret zijn en verwijzingen kunnen in het bestand staan; secrets nooit.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` maakt bij de eerste deploy een willekeurig secret aan (64 hexadecimale tekens) en behoudt het daarna: de
templates gebruiken dit voor sessie- en encryptiesleutels.

## Automatische variabelen

Elke service krijgt deze variabelen; de namen zijn gereserveerd, net als elke naam die begint met `FIGALA_`.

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

`figala run` schrijft geen secrets naar de schijf en bereikt de database via een lokale tunnel.
