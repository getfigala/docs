---
description: Variabili d'ambiente su Figala: segreti per impostazione predefinita, prefissi pubblici, valori in fase di build, ambiti, riferimenti a database e altri servizi, segreti generati e variabili automatiche.
nav: Variabili e segreti
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Variabili e segreti

La configurazione che non è codice va nelle variabili: chiavi, password, indirizzi, feature flag. Una nuova variabile è un
**segreto**, a meno che il suo nome non abbia un prefisso pubblico: il valore di un segreto è cifrato, mascherato nel log di build e non viene
restituito quando elenchi le variabili. [Come vengono gestiti i segreti](secrets.md) spiega chi può comunque leggerne uno e che cosa fare quando uno
viene divulgato.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Con MCP: `set_env` e `get_env`. Una modifica ha effetto dal deployment successivo; `figala redeploy` distribuisce di nuovo la versione
online senza una build.

## Prefissi pubblici e fase di build

Le variabili il cui nome inizia con `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` o `GATSBY_`
non sono segrete e vengono passate anche alla build, perché il framework le inserisce nel codice che riceve il browser.
Per modificarne una serve una nuova build (`figala deploy` o un push). Qualsiasi altra variabile può essere resa disponibile alla build con
`--build`.

## Ambiti

Una variabile appartiene a un servizio (l'impostazione predefinita), a un ambiente, a un progetto o all'organizzazione (`--scope`). Prevale l'ambito
più ristretto: il valore di un servizio sostituisce quello dell'ambiente, che sostituisce quello del progetto.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Riferimenti

Un valore può puntare a un'altra risorsa dello stesso ambiente con `${{name.KEY}}`. Viene risolto a ogni deployment,
quindi ha sempre il valore attuale; un riferimento a un segreto è a sua volta un segreto.

| Riferimento | Valore |
|---|---|
| `${{db.DATABASE_URL}}` | il database `db` ([Database](databases.md#the-variables-the-app-gets) elenca tutte le chiavi) |
| `${{api.PRIVATE_URL}}` | `http://api`: il servizio `api` all'interno della rete del progetto |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: l'indirizzo pubblico di `web` |
| `${{files.S3_BUCKET}}` | il bucket `files` e le sue chiavi `S3_*` ([Archiviazione file](storage.md)) |
| `${{mail.SMTP_URL}}` | l'e-mail dell'app con la credenziale SMTP propria del servizio ([E-mail dell'app](email.md)) |

Un riferimento sconosciuto interrompe il deployment prima dell'inizio della build (`build.variables_unresolved`, con il nome del
riferimento); la versione precedente resta in esecuzione.

## In figala.toml

I valori non segreti e i riferimenti possono stare nel file; i segreti mai.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` crea un segreto casuale (64 caratteri esadecimali) al primo deployment e in seguito lo mantiene: i
template lo usano per le chiavi di sessione e di cifratura.

## Variabili automatiche

Ogni servizio riceve queste variabili; i nomi sono riservati, così come ogni nome che inizia con `FIGALA_`.

| Variabile | Valore |
|---|---|
| `PORT` | la porta su cui l'app deve essere in ascolto, su `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production`, oppure il nome dell'anteprima (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | l'id del deployment in esecuzione |
| `FIGALA_PUBLIC_URL` | l'indirizzo pubblico del servizio, se ne ha uno |

## Sviluppo locale

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` non scrive i segreti su disco e raggiunge il database attraverso un tunnel locale.
