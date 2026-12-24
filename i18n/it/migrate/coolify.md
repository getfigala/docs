---
description: Sposta le app da un server Coolify self-hosted a Figala: risorse come servizi, Docker Compose, variabili d'ambiente, il database Postgres, attività pianificate, il dominio e quando restare su Coolify.
nav: Da Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Migrare da Coolify

Coolify esegue le tue app su un server di cui ti occupi tu. Passando a Figala, il server, i suoi aggiornamenti, i suoi backup e il suo monitoraggio non sono più
compito tuo. Le app in sé cambiano poco: Figala esegue la build dello stesso Dockerfile, dello stesso file Compose e degli stessi progetti Railpack.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che
dice di Coolify è stato letto nella documentazione di Coolify il 24 dicembre 2026 ([fonti](#sources)).

## 1. Scrivi figala.toml

| Su Coolify | Su Figala |
|---|---|
| un'applicazione da Git, con build tramite Nixpacks o Railpack | un servizio; Railpack la rileva, quasi sempre senza configurazione |
| un'applicazione con un Dockerfile | lo stesso `Dockerfile` |
| una risorsa Docker Compose | `figala init --from docker-compose.yml` scrive il `figala.toml` ([Docker Compose](../docker-compose.md)) |
| un'immagine pronta | `type = "image"` con un tag esatto |
| Ports Exposes | `port`, oppure ascolta su `PORT` |
| Pre-deployment command | `predeploy`: viene eseguito nella nuova immagine prima del passaggio; Coolify lo esegue nel vecchio container |
| Post-deployment command | un [job una tantum](../cli.md#figala-job) |
| Scheduled Tasks | un servizio con `type = "cron"`, `schedule` e `command`; la pianificazione di Figala è in UTC, quella di Coolify segue il fuso orario del server |
| Persistent storage | `volume = { path = "/data", size = "1gb" }`, oppure l'[archiviazione file](../storage.md) |
| una risorsa Postgres | `[databases.db]` con `engine = "postgres"` |
| un servizio one-click (n8n, Umami, …) | uno dei [template](https://figala.dev/templates), oppure la sua immagine |

Un esempio completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Poi `npx figala deploy`. Un progetto Figala è una sola app con i suoi servizi e un database; crea un progetto per ogni app presente sul server.

## 2. Sposta le variabili

Nella pagina **Environment Variables** della risorsa passa alla vista Developer: mostra tutti i valori in formato `.env`. Copiali in un
file `.env`. Un valore bloccato non può essere riletto: recuperalo da dove proviene, oppure creane uno nuovo. Rimuovi l'indirizzo del database, che
su Figala proviene dal database del progetto stesso. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente si usa `set_env`. Il codice che legge `COOLIFY_URL`, `COOLIFY_FQDN` o una variabile `SERVICE_FQDN_…` ha bisogno di un valore definito da te. Elimina il file `.env` quando hai finito.

## 3. Copia il database Postgres

Il server è tuo, quindi non occorre aprire nulla. Tramite SSH, con il nome del container del database:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` esegue lo `psql` del tuo computer sul database Figala attraverso un tunnel; non occorre aprire nulla verso
internet.

Dopo la copia confronta il numero di righe delle tue tabelle più importanti: `figala db query "select count(*) from users"`. Un file di backup
creato da Coolify è nel formato custom di `pg_dump`; `pg_restore --no-owner --no-acl -f dump.sql <file>` lo converte in SQL.

La copia è uno snapshot: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in modalità di sola lettura o di manutenzione
per la copia finale, oppure copia una volta per provare e di nuovo subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

## 4. Verifica, poi sposta il dominio

All'inizio l'app è in esecuzione su `<project>.figala.app`. Quando lì funziona tutto:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico venga spostato ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS rimuovi il record `A` che punta al tuo server e imposta il `CNAME` indicato da Figala. Per il dominio radice vedi
[il dominio radice (apex)](../domains.md#the-apex-domain-examplecom).

Mantieni la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Quando restare su Coolify

- **Molte piccole app su un solo server:** il server costa lo stesso, indipendentemente da quante app esegue. Per un'agenzia con dieci piccoli siti, Coolify è
  più economico; [Figala e Coolify a confronto](https://figala.dev/compare/coolify) mostra i numeri.
- **Ti serve l'accesso root**, porte TCP o UDP raw, una GPU o software che richiede un'intera macchina.
- **Ti piace gestire server**, e qualcuno ti sostituisce quando sei in vacanza.

Che cosa fa Figala al posto tuo: aggiornamenti del sistema e del database, backup con un test di ripristino, certificati, monitoraggio, isolamento
tra le app con gVisor e recapito delle e-mail. Pro costa €12 al mese, IVA esclusa, per progetto.

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Coolify a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/coolify.md. Scrivi
> figala.toml, distribuisci l'app e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Variabili d'ambiente](https://coolify.io/docs/applications/configuration/environment-variables)
- [Configurazione generale: build pack, pre-deployment e post-deployment](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Backup](https://coolify.io/docs/databases/backups)
- [Attività pianificate](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domini](https://coolify.io/docs/core/networking/domains)
