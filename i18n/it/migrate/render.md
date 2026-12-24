---
description: Spostare un'app da Render a Figala: render.yaml come figala.toml, variabili d'ambiente, Render Postgres con verifica del numero di righe, cron job, dischi, il dominio e che cosa cambia.
nav: Da Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Migrare da Render

Render e Figala descrivono un'app allo stesso modo: servizi web, worker, cron job e un database Postgres, con un comando di build, un
comando di avvio e un comando di pre-deploy. La maggior parte di `render.yaml` si trasferisce riga per riga.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che
dice su Render è stato letto nella documentazione di Render il 24 dicembre 2026 ([fonti](#sources)).

## 1. Trasformare render.yaml in figala.toml

| In `render.yaml` | In `figala.toml` |
|---|---|
| `type: web` | un servizio con `primary = true` |
| `type: worker` | `type = "worker"` (dal piano Pro in su) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) e `command` |
| `type: pserv` (servizio privato) | `type = "worker"` con un `port`: gli altri servizi lo raggiungono, internet no |
| sito statico | `type = "static"` |
| `buildCommand` | `build`, solo se quello rilevato non è corretto |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` con `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` con `engine = "postgres"` |
| `fromDatabase` | il riferimento `${{db.DATABASE_URL}}` |
| `envVars` con `sync: false` | `figala env set KEY=value` |
| `autoscaling` | non disponibile: `replicas` è un numero fisso, da 0 a 10 |

Un esempio completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Poi `npx figala deploy`. Render si aspetta la porta 10000, se non indichi altro; Figala imposta `PORT`, quindi leggi quella variabile invece di usare un numero
fisso, e mettiti in ascolto su `0.0.0.0`.

## 2. Trasferire le variabili

La documentazione di Render descrive l'importazione di un file `.env`, ma nessuna esportazione: copia i valori dalla pagina **Environment** del servizio in un
file `.env`. Tralascia l'indirizzo del database: su Figala proviene dal database del progetto stesso. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente si usa `set_env`. Il codice che legge `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` o `RENDER_GIT_COMMIT` ha bisogno di un valore definito da te. Quando hai finito, elimina il file `.env`.

## 3. Copiare il database Postgres

L'**URL esterno** si trova nella pagina Info del database. Render accetta le connessioni dall'esterno per impostazione predefinita e le rifiuta senza SSL, quindi mantieni
`sslmode=require` alla fine; se hai limitato gli indirizzi, consenti la copia per la sua durata.

Figala copia il database per te e confronta il numero di righe di ogni tabella su entrambi i lati. Nel pannello è la pagina
**Migration**; con l'API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` è quello del rapporto di compatibilità ([come avviarne uno](../migrate.md#the-compatibility-report)). La stringa di connessione viene
salvata in forma cifrata ed eliminata al termine della copia.

A mano:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` esegue lo `psql` del tuo computer sul database di Figala attraverso un tunnel; non occorre aprire nulla verso
internet.

La copia è uno snapshot: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in modalità di sola lettura o di manutenzione
per la copia finale, oppure copia una volta per fare le prove e di nuovo subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

Un database Render Postgres gratuito scade 30 giorni dopo la creazione: copialo prima di allora. Il database gratuito di Figala non ha una
scadenza di questo tipo.

## 4. Verificare, poi spostare il dominio

L'app funziona prima su `<project>.figala.app`. Quando lì tutto funziona:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico si sposti ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS sostituisci il `CNAME` verso `….onrender.com` con quello mostrato da Figala. Per un dominio radice rimuovi il record `A`
`216.24.57.1` e segui [il dominio radice (apex)](../domains.md#the-apex-domain-examplecom).

Conserva la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Che cosa cambia

- **Il prezzo è per progetto, non per servizio.** Pro costa €12 al mese IVA esclusa per un massimo di 3 servizi in 1 GB di memoria, con
  il database incluso in quella memoria. Su Render le istanze, il database e il traffico oltre la quota del piano sono voci separate.
  [Figala e Render a confronto](https://figala.dev/compare/render) calcola tre carichi di lavoro riga per riga, anche dove Render costa meno.
- **Il traffico non viene fatturato.** Il workspace Hobby di Render include 5 GB, e il traffico ulteriore costa $0.15 al GB.
- **Il piano gratuito** esegue un servizio web, un cron job e un database Postgres senza carta; l'app va in sospensione dopo 15 minuti
  senza richieste, come un servizio web gratuito di Render.
- **Nessun autoscaling** e **una sola regione**: Norimberga, in Germania. Render ha regioni anche negli Stati Uniti e in Asia.
- **L'e-mail** fa parte della piattaforma: [e-mail dell'app](../email.md) tramite SMTP, su porte aperte.

## Due mesi di credito

Con la tua ultima fattura di Render ricevi due mesi di canoni Figala come credito, una volta per organizzazione: [come
inviarla](../migrate.md#migration-credit).

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Render a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/render.md. Scrivi
> figala.toml, esegui il deploy e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Specifica dei Blueprint](https://render.com/docs/blueprint-spec)
- [Variabili d'ambiente](https://render.com/docs/configure-environment-variables)
- [Connettersi a Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Backup di Render Postgres](https://render.com/docs/postgresql-backups)
- [Servizi web: la porta](https://render.com/docs/web-services)
- [Istanze gratuite](https://render.com/docs/free)
- [Domini personalizzati](https://render.com/docs/custom-domains)
- [Nuovi piani per i workspace](https://render.com/blog/better-pricing-for-fast-growing-teams)
