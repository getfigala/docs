---
description: "Variabili d'ambiente su Figala: segreti per impostazione predefinita, prefissi pubblici, valori in fase di build, ambiti, riferimenti a database e altri servizi, segreti generati e le variabili automatiche."
nav: Variabili e segreti
updated: 2026-11-20
source: variables.md
source_hash: aaa2802f7b5c4ef7
translation: machine
---
# Variabili e segreti

La configurazione che non è codice va nelle variabili: chiavi, password, indirizzi, feature flag. Una nuova variabile è un
**segreto**, a meno che il suo nome non abbia un prefisso pubblico: il valore di un segreto è cifrato, mascherato nel log di build e non viene
mai restituito dall'API, dalla CLI o da uno strumento MCP.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Con MCP: `set_env` e `get_env`. Una modifica ha effetto al deployment successivo; `figala redeploy` distribuisce di nuovo la versione
online senza una build.

## Prefissi pubblici e fase di build

I nomi che iniziano con `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` o `GATSBY_`
non sono segreti e vengono passati anche alla build, perché il framework li inserisce nel codice che riceve il browser.
Per modificarne uno serve una nuova build (`figala deploy`, oppure un push). Qualsiasi altra variabile può essere resa disponibile alla build con
`--build`.

## Ambiti

Una variabile appartiene a un servizio (impostazione predefinita), a un ambiente, a un progetto o all'organizzazione (`--scope`). Prevale l'ambito
più ristretto: il valore di un servizio sovrascrive quello dell'ambiente, che a sua volta sovrascrive quello del progetto.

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

Un riferimento sconosciuto fa fallire il deployment con `deploy.variables_unresolved`; la versione precedente resta in esecuzione.

## In figala.toml

I valori non segreti e i riferimenti possono stare nel file; i segreti mai.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` crea un segreto casuale (64 caratteri esadecimali) al primo deployment e lo conserva in seguito: i
template lo usano per le chiavi di sessione e di cifratura.

## Variabili automatiche

Ogni servizio riceve queste variabili; i nomi sono riservati, così come ogni nome che inizia con `FIGALA_`.

| Variabile | Valore |
|---|---|
| `PORT` | la porta su cui l'app deve restare in ascolto, su `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production`, oppure il nome dell'anteprima (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | l'id del deployment in esecuzione |
| `FIGALA_PUBLIC_URL` | l'indirizzo pubblico del servizio, se ne ha uno |

## Sviluppo locale

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` non scrive i segreti su disco e raggiunge il database tramite un tunnel locale.
