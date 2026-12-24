---
description: Sposta un'app Fly.io su Figala: fly.toml come figala.toml, i segreti, Managed Postgres tramite fly mpg proxy, i volumi, i job pianificati, il dominio e che cosa cambia.
nav: Da Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Migrare da Fly.io

Un'app Fly.io è di solito composta da un Dockerfile e da un `fly.toml`. Figala esegue la build dello stesso Dockerfile; `fly.toml` diventa `figala.toml` e il
database si sposta tramite il proxy di Fly.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che
dice su Fly.io è stato letto nella documentazione di Fly.io il 24 dicembre 2026 ([fonti](#sources)).

## 1. Trasformare fly.toml in figala.toml

Se il file non è nel repository, `fly config save -a <app>` lo scrive.

| In `fly.toml` | In `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; un file chiamato `Dockerfile` nella radice viene trovato anche senza |
| `[http_service] internal_port` | `port`, oppure omettilo e mettiti in ascolto su `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | un servizio ciascuno: il processo web con `primary = true`, gli altri con `type = "worker"` (dal piano Pro in su) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, Machines pianificate | un servizio con `type = "cron"`, `schedule` (UTC) e `command` |
| Managed Postgres | `[databases.db]` con `engine = "postgres"` |
| `<app>.internal` | il nome del servizio come nome host, all'interno del progetto |
| `primary_region`, `fly scale count` in più regioni | non disponibile: una sola regione, `replicas` per più istanze |

Un esempio completo:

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

Poi `npx figala deploy`.

## 2. Spostare le variabili

Fly mostra il nome di un segreto, mai il suo valore. La tua app in esecuzione li ha nel proprio ambiente:

```bash
fly ssh console -a <app> -C printenv > .env
```

Tieni nel file solo le tue variabili: elimina `FLY_*`, `PATH`, `HOME` e simili, e anche `DATABASE_URL`, che su Figala proviene dal database
del progetto stesso. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente si usa `set_env`. Il codice che legge `FLY_REGION`, `FLY_APP_NAME` o `PRIMARY_REGION` ha bisogno di un valore definito da te, oppure la riga può essere tolta. Elimina il file `.env` quando hai finito.

## 3. Copiare il database Postgres

Managed Postgres di Fly non è raggiungibile da internet, quindi copialo dal tuo computer. In un terminale:

```bash
fly mpg proxy <cluster id>
```

Il proxy è in ascolto su `localhost:16380`. In un altro terminale, con l'utente, la password e il nome del database del cluster:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` esegue lo `psql` del tuo computer sul database Figala attraverso un tunnel; non occorre esporre nulla a
internet.

Per il vecchio Fly Postgres non gestito il comando è `fly proxy 5432 -a <database app>`.

Al termine confronta il numero di righe delle tabelle più importanti: `figala db query "select count(*) from users"`.

La copia è uno snapshot: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in modalità di sola lettura o di manutenzione
per la copia finale, oppure copia una volta per provare e di nuovo subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

## 4. Verificare, poi spostare il dominio

L'app è inizialmente in esecuzione su `<project>.figala.app`. Quando lì funziona tutto:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico si sposti ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS rimuovi i record `A` e `AAAA` di Fly per quel nome e imposta il `CNAME` mostrato da Figala. Per il dominio radice consulta
[il dominio radice (apex)](../domains.md#the-apex-domain-examplecom).

Tieni la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Che cosa cambia

- **Una sola regione.** Se la tua app viene eseguita vicino agli utenti in più continenti, questo è il punto di forza di Fly e Figala non lo sostituisce. Figala
  è in esecuzione a Norimberga, in Germania, dietro l'edge di Cloudflare.
- **Un prezzo fisso invece del consumo.** Pro costa 12 € al mese, IVA esclusa, per progetto, con il database incluso.
  [Figala e Fly.io a confronto](https://figala.dev/compare/fly) calcola tre carichi di lavoro riga per riga, anche dove Fly.io costa meno.
- **Nessuna macchina virtuale:** le app vengono eseguite come container sotto gVisor. Non c'è `ssh` nell'app; i [job una tantum](../cli.md#figala-job) eseguono un comando
  con l'immagine e le variabili della versione online.
- **Solo HTTP, WebSocket e SSE** entrano da internet: un servizio TCP o UDP puro non può essere spostato.
- **Il database** ha il ripristino a un momento preciso su Pro: qualsiasi secondo degli ultimi 14 giorni.

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Fly.io a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/fly-io.md. Scrivi
> figala.toml, esegui il deploy e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Riferimento di fly.toml](https://docs.fly.io/reference/configuration)
- [Segreti](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: creazione e connessione](https://docs.fly.io/postgres/create-and-connect)
- [Pianificazione delle attività](https://docs.fly.io/blueprints/task-scheduling)
- [Domini personalizzati](https://docs.fly.io/networking/custom-domain)
