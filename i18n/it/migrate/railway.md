---
description: Sposta un progetto Railway su Figala: railway.json o railway.toml come figala.toml, variabili, Postgres di Railway con controllo del numero di righe, volumi, cron, il dominio e che cosa cambia.
nav: Da Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Migrare da Railway

Un progetto Railway passa a Figala servizio per servizio: lo stesso comando di avvio, lo stesso strumento di build (entrambi usano Railpack), un database
Postgres e le sue variabili.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che
dice su Railway è stato letto nella documentazione di Railway il 24 dicembre 2026 ([fonti](#sources)).

## 1. Scrivi figala.toml

Railway legge `railway.json` e `railway.toml` fino al 1 gennaio 2027; dopo quella data conta solo il più recente `.railway/railway.ts`. Se devi
comunque riscrivere il file, ecco che cosa diventa ogni chiave su Figala:

| Su Railway | In `figala.toml` |
|---|---|
| un servizio del progetto | `[services.<name>]`; quello pubblico riceve `primary = true` |
| `build.buildCommand` | `build`, solo se quello rilevato non è corretto |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | un servizio con `type = "cron"`, `schedule` (UTC) e `command` |
| `deploy.numReplicas` | `replicas` |
| un volume | `volume = { path = "/data", size = "1gb" }` |
| il servizio Postgres | `[databases.db]` con `engine = "postgres"` |
| il servizio Redis | `engine = "valkey"` se è l'unico database, oppure un container Valkey accanto a Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: la stessa sintassi, con il nome che hai dato al database |
| rete privata (`<service>.railway.internal`) | `<service>` come nome host, all'interno del progetto |

Un esempio completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Poi `npx figala deploy`. Come su Railway, l'app è in ascolto su `PORT`. Un worker richiede il piano Pro; il piano gratuito esegue un servizio
web e un cron job.

## 2. Sposta le variabili

```bash
railway variable list --kv -s <service> > .env
```

Rimuovi dal file `DATABASE_URL` e gli altri indirizzi dei servizi propri di Railway: su Figala provengono dalle risorse
del progetto stesso. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente si usa `set_env`. Il codice che legge `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` o `RAILWAY_GIT_COMMIT_SHA` ha bisogno di un valore impostato da te. Elimina il file `.env` quando hai finito.

## 3. Copia il database Postgres

I database di Railway sono privati per impostazione predefinita. Per la copia, aggiungi **Public Access** nelle Settings del servizio Postgres, sotto Networking;
l'indirizzo si trova poi nella variabile `DATABASE_PUBLIC_URL`. Railway addebita il traffico in uscita dal database. Disattiva di nuovo l'accesso dopo il
passaggio.

Figala copia il database per te e confronta il numero di righe di ogni tabella su entrambi i lati. Nel pannello è la pagina
**Migration**; con l'API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` è quello del report di compatibilità ([come avviarne uno](../migrate.md#the-compatibility-report)). La stringa di connessione viene
salvata cifrata ed eliminata al termine della copia.

A mano:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` esegue lo `psql` del tuo computer sul database di Figala attraverso un tunnel; non occorre aprire nulla verso
internet.

La copia è un'istantanea: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in modalità di sola lettura o di manutenzione
per la copia finale, oppure copia una volta per provare e di nuovo subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

## 4. Controlla, poi sposta il dominio

L'app funziona prima su `<project>.figala.app`. Quando lì tutto funziona:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico si sposti ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS sostituisci il `CNAME` verso Railway con quello mostrato da Figala, ed elimina il record `TXT` di verifica di Railway
dopo il passaggio.

Conserva la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Che cosa cambia

- **Un prezzo fisso invece del consumo.** Railway addebita memoria, processore, volume e traffico in base all'uso. Su Figala, Pro costa €12 al mese
  IVA esclusa per progetto, database incluso, e il prezzo non cresce: al limite l'app rallenta o si riavvia, e ricevi un avviso all'80%.
  [Figala e Railway a confronto](https://figala.dev/compare/railway) calcola tre carichi di lavoro voce per voce, anche dove Railway costa meno.
- **La memoria ha un tetto.** Railway lascia crescere un servizio con il carico. Su Figala i servizi di un progetto condividono la memoria del piano: 1 GB con Pro,
  4 GB con Business. Per un'app con picchi brevi e alti può essere più conveniente la fatturazione a consumo.
- **Una sola regione**, Norimberga in Germania.
- **L'e-mail** fa parte della piattaforma: [e-mail dell'app](../email.md) tramite SMTP.
- **Agenti:** Figala ha un [server MCP ospitato](../mcp.md) e una CLI con output JSON; un agente può distribuire prima che qualcuno abbia effettuato l'accesso, e tu
  [rivendichi l'app](../claim.md) con un link.

## Due mesi di credito

Con la tua ultima fattura di Railway ricevi due mesi di canone Figala come credito, una volta per organizzazione: [come
inviarla](../migrate.md#migration-credit).

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Railway a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/railway.md. Scrivi
> figala.toml, distribuisci e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Infrastructure as Code, con la fine di railway.json e railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Riferimento di Config as Code](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL su Railway](https://docs.railway.com/databases/postgresql)
- [Controlli di salute e la variabile PORT](https://docs.railway.com/deployments/healthchecks)
- [Lavorare con i domini](https://docs.railway.com/networking/domains/working-with-domains)
- [Riferimento delle variabili](https://docs.railway.com/variables/reference)
