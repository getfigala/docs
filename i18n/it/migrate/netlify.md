---
description: Sposta un sito o un'app da Netlify a Figala: netlify.toml, Netlify Functions e Forms, variabili d'ambiente, funzioni pianificate, il database, il dominio e che cosa cambia.
nav: Da Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Migrare da Netlify

Un sito statico passa a Figala con due righe di configurazione. Un'app con una parte server viene eseguita come un unico server sempre in esecuzione invece che come
funzioni. Le funzioni, i moduli e le funzioni pianificate richiedono una piccola modifica nel codice.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che
dice su Netlify è stato letto nella documentazione di Netlify il 24 dicembre 2026 ([fonti](#sources)).

## 1. Controlla il codice

Avvia un [report di compatibilità](../migrate.md#the-compatibility-report): legge il repository ed elenca ciascuno di questi elementi con i relativi file.

| Su Netlify | Su Figala |
|---|---|
| `[build] command` | `build`, solo se quello rilevato non è corretto |
| `[build] publish` di un sito statico | un servizio con `type = "static"`; la cartella di output della build viene riconosciuta |
| `[build] base` | `root` |
| `netlify/functions/` | route dell'app (route handler di Next.js, Express, Hono) oppure un servizio separato |
| `schedule` di una funzione | un servizio con `type = "cron"`, `schedule` (UTC su entrambi) e un `command`; il limite di 30 secondi non c'è più |
| `netlify/edge-functions/` | middleware o route su Node |
| `[[redirects]]`, `[[headers]]` | quelli del framework |
| Netlify Forms (`data-netlify="true"`) | una route che riceve il modulo e lo invia con l'[e-mail dell'app](../email.md) |
| Netlify Blobs | [archiviazione file](../storage.md) con qualsiasi client S3 |
| `URL`, `DEPLOY_PRIME_URL` | una variabile definita da te |

`figala.toml` per un sito statico:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Per un'app con un server e un job pianificato:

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

Poi esegui `npx figala deploy`. Rimuovi l'adapter Netlify del framework (`@netlify/plugin-nextjs`, `@astrojs/netlify` e simili) e usa il suo adapter
Node; le [guide ai framework](../frameworks/README.md) mostrano come fare.

## 2. Sposta le variabili

```bash
netlify env:list --plain --context production > .env
```

Netlify non restituisce il valore di una variabile contrassegnata come segreta: recupera quei valori da dove provengono oppure creane di nuovi. Poi:

```bash
figala env push .env
```

Ogni valore viene memorizzato come segreto; con un agente si usa `set_env`. Senza `--context production` Netlify scrive i valori dello sviluppo locale. Elimina il file `.env` quando hai finito.

## 3. Copia il database Postgres

Se i tuoi dati sono presso un altro provider (Neon, Supabase), puoi lasciarli lì e spostare solo la variabile. Per un Netlify Database, questo comando mostra la
stringa di connessione con la password:

```bash
netlify database status --branch production --show-credentials
```

La documentazione di Netlify non dice se quell'indirizzo risponde dall'esterno di Netlify. Provalo prima con `psql`. Se risponde:

Figala copia il database per te e confronta il numero di righe di ogni tabella su entrambi i lati. Nel pannello è la
pagina **Migration**; con l'API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` è quello del report di compatibilità ([come avviarne uno](../migrate.md#the-compatibility-report)). La stringa di connessione viene
memorizzata cifrata ed eliminata al termine della copia.

La copia è uno snapshot: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in modalità di sola lettura o di manutenzione
per la copia finale, oppure copia una volta per provare e di nuovo subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

## 4. Verifica, poi sposta il dominio

L'app è disponibile prima su `<project>.figala.app`. Quando lì funziona tutto:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico si sposti ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS sostituisci il `CNAME` verso `….netlify.app` con quello mostrato da Figala; per un dominio radice rimuovi il record `A` `75.2.60.5`
e segui [il dominio radice (apex)](../domains.md#the-apex-domain-examplecom). Se i name server sono quelli di Netlify, sposta prima la zona presso un provider DNS: Figala
non gestisce zone DNS.

Conserva la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Che cosa cambia

- **Un server, non funzioni:** i WebSocket funzionano, la memoria si conserva tra una richiesta e l'altra e una richiesta non viene interrotta al limite di tempo di una funzione; il
  primo byte deve arrivare entro 125 secondi.
- **Un prezzo fisso, senza crediti.** Netlify conteggia in crediti la banda, il calcolo e le richieste. Su Figala, Pro costa 12 € al mese IVA esclusa per progetto, con
  il database, 2.500 e-mail e 500 GB di traffico inclusi, e senza costi per il superamento dei limiti ([prezzi](https://figala.dev/pricing.md)).
- **Se hai solo un sito statico**, il piano gratuito di Netlify potrebbe essere tutto ciò che ti serve: si ferma a 300 crediti al mese e serve i contenuti da una rete globale.
  Figala serve i file statici da Norimberga attraverso l'edge di Cloudflare.
- **Nessuno split testing, nessun editor visuale, nessun servizio di gestione delle identità.**

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Netlify a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/netlify.md. Scrivi
> figala.toml, esegui il deploy e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Configurazione basata su file](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Variabili d'ambiente](https://docs.netlify.com/build/environment-variables/get-started)
- [Valori segreti](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Funzioni pianificate](https://docs.netlify.com/build/functions/scheduled-functions)
- [CLI di Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [DNS esterno](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Aggiornamenti dei prezzi, aprile 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
