---
description: Spostare un'app da Koyeb a Figala: servizi e porte in figala.toml, variabili d'ambiente, il database Postgres, il dominio e che cosa è cambiato in Koyeb nel 2026.
nav: Da Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Migrare da Koyeb

Koyeb è entrata a far parte di Mistral AI nel febbraio 2026 e ha annunciato che il suo piano Starter non sarà più disponibile per i nuovi utenti, mentre le organizzazioni esistenti mantengono
quello che hanno. Se vuoi spostare un'app web e il suo database Postgres, questo è il percorso verso Figala.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; quello che
dice su Koyeb è stato letto nella documentazione di Koyeb il 24 dicembre 2026 ([fonti](#sources)).

## 1. Scrivi figala.toml

Koyeb conserva le impostazioni di un servizio nella sua dashboard, non in un file, quindi annotale una volta:

| Su Koyeb | In `figala.toml` |
|---|---|
| un Web Service | un servizio con `primary = true` |
| un Worker | `type = "worker"` (dal piano Pro in su) |
| Build command, Run command | `build`, `start`; omettili dove il comando rilevato è corretto |
| `web:` in un `Procfile` | `start` |
| la porta esposta | `port`, oppure ascolta su `PORT` |
| controllo di salute HTTP | `health` |
| un Volume | `volume = { path = "/data", size = "1gb" }` |
| un Database Service | `[databases.db]` con `engine = "postgres"` |
| un Secret | `figala env set KEY=value` |
| Autoscaling, più regioni | non disponibile: `replicas` è un numero fisso, in una sola regione |
| istanze GPU | non disponibile |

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

[databases.db]
engine = "postgres"
```

Poi `npx figala deploy`. La documentazione di Koyeb non descrive né un comando da eseguire prima del deploy né un cron; su Figala sono `predeploy` e un servizio con
`type = "cron"`.

## 2. Sposta le variabili

Nelle impostazioni (Settings) del servizio, sotto **Environment variables and files**, apri **Bulk Edit**: mostra le variabili come righe `NAME=VALUE`. Copiale
in un file `.env`. Se un valore proviene da un segreto di Koyeb, `koyeb secrets reveal <name>` lo mostra. Tralascia l'indirizzo
del database, che su Figala proviene dal database del progetto stesso. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente si usa `set_env`. Il codice che legge `KOYEB_PUBLIC_DOMAIN` o `KOYEB_APP_NAME` ha bisogno di un valore definito da te. Elimina il file `.env` quando hai finito.

## 3. Copia il database Postgres

La stringa di connessione si trova nella scheda **Connection Details** del Database Service; l'icona a forma di occhio mostra la password. Mantieni `sslmode=require` alla fine.

Figala copia il database per te e confronta il numero di righe di ogni tabella su entrambi i lati. Nel pannello è la
pagina **Migration**; con l'API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` è quello del report di compatibilità ([come avviarne uno](../migrate.md#the-compatibility-report)). La stringa di connessione viene
salvata cifrata ed eliminata al termine della copia.

A mano:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` esegue lo `psql` del tuo computer sul database di Figala attraverso un tunnel; non è necessario esporre nulla su
internet.

La copia è un'istantanea: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in modalità di sola lettura o di manutenzione
per la copia finale, oppure esegui una copia per provare e un'altra subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

## 4. Verifica, poi sposta il dominio

All'inizio l'app è raggiungibile su `<project>.figala.app`. Quando lì funziona tutto:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico si sposti ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS sostituisci il `CNAME` verso `….cname.koyeb.app` con quello mostrato da Figala.

Conserva la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Che cosa cambia

- **Un prezzo fisso per progetto.** Pro costa 12 € al mese IVA esclusa per un massimo di 3 servizi in 1 GB di memoria, database compreso
  ([prezzi](https://figala.dev/pricing.md)).
- **Il piano gratuito** esegue un servizio web, un cron job e un database Postgres senza carta, anche per uso commerciale; l'app va in sospensione dopo 15
  minuti senza richieste.
- **Una sola regione**, Norimberga in Germania, e nessuna GPU. Per servire modelli di IA, Koyeb resta la soluzione più adatta.
- **L'e-mail** fa parte della piattaforma: [e-mail dell'app](../email.md) tramite SMTP.

## Due mesi di credito

Con la tua ultima fattura di Koyeb ricevi come credito due mesi di canone Figala, una volta per organizzazione: [come
inviarla](../migrate.md#migration-credit).

## Con un agente IA

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Koyeb a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/koyeb.md. Scrivi
> figala.toml, esegui il deploy e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Koyeb entra a far parte di Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Variabili d'ambiente](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build da Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Database](https://www.koyeb.com/docs/databases)
- [Riferimento della CLI di Koyeb](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domini](https://www.koyeb.com/docs/run-and-scale/domains)
