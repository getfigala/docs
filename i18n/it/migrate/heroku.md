---
description: Sposta un'app Heroku su Figala passo dopo passo: il Procfile come figala.toml, le variabili di configurazione, Heroku Postgres con verifica del numero di righe, i job di Scheduler, il dominio e che cosa cambia.
nav: Da Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Migrare da Heroku

Un'app Heroku passa a Figala così com'è: lo stesso codice, avviato con gli stessi comandi. Il `Procfile` diventa `figala.toml`, le
variabili di configurazione si spostano con due comandi e Figala copia il database Postgres.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che
dice su Heroku è stato letto nella documentazione di Heroku il 24 dicembre 2026 ([fonti](#sources)).

## 1. Trasforma il Procfile in figala.toml

| Su Heroku | Su Figala |
|---|---|
| `web:` nel `Procfile` | un servizio con `primary = true` e `start` |
| `worker:` e altri tipi di processo | un servizio con `type = "worker"` (dal piano Pro in su) |
| `release:` | `predeploy` sul servizio web: viene eseguito una volta prima del passaggio e, se fallisce, resta la vecchia versione |
| Heroku Scheduler | un servizio con `type = "cron"`, `schedule` (UTC) e `command` |
| Heroku Postgres | `[databases.db]` con `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"` se è l'unico database, oppure un container Valkey accanto a Postgres |
| Buildpack | rilevati da [Railpack](https://railpack.com) in base al lockfile, oppure il tuo `Dockerfile` |
| `heroku-postbuild` in `package.json` | sposta il comando nello script `build` |
| Dimensione del dyno | `size` del servizio; la memoria del piano è condivisa dai servizi del progetto |

Questo `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

diventa questo `figala.toml` nella radice del repository:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Poi `npx figala deploy`. Come su Heroku, l'app è in ascolto su `PORT`; associala a `0.0.0.0`.

## 2. Sposta le variabili

```bash
heroku config -a <app> -s > .env
```

Rimuovi dal file `DATABASE_URL`, `REDIS_URL` e gli indirizzi degli altri componenti aggiuntivi: su Figala provengono dalle risorse
del progetto stesso. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente si usa `set_env`. Il codice che legge `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` o `DYNO` ha bisogno di un valore definito da te. Quando hai finito, elimina il file `.env`.

## 3. Copia il database Postgres

Heroku Postgres accetta connessioni dall'esterno con SSL, tranne nei Private Spaces e nei piani Shield. Ottieni l'indirizzo:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala copia il database per te e confronta il numero di righe di ogni tabella su entrambi i lati. Nel pannello è la pagina
**Migration**; con l'API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` è quello del report di compatibilità ([come avviarne uno](../migrate.md#the-compatibility-report)). La stringa di connessione viene
salvata cifrata ed eliminata al termine della copia.

A mano, o da un Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` esegue lo `psql` del tuo computer sul database Figala attraverso un tunnel; non occorre aprire nulla verso
internet.

La copia è uno snapshot: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in sola lettura o in modalità di manutenzione
per la copia finale, oppure copia una volta per provare e di nuovo subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

## 4. Verifica, poi sposta il dominio

All'inizio l'app è in esecuzione su `<project>.figala.app`. Quando lì funziona tutto:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico venga spostato ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS sostituisci il `CNAME` verso `….herokudns.com` con quello mostrato da Figala. Heroku richiede un `ALIAS` o un `ANAME` per un dominio
radice; ciò che serve a Figala è descritto in [il dominio radice (apex)](../domains.md#the-apex-domain-examplecom).

Conserva la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Che cosa cambia

- **Il prezzo è fisso per progetto.** Pro costa 12 € al mese IVA esclusa per un massimo di 3 servizi in 1 GB di memoria, database
  compreso. [Figala e Heroku a confronto](https://figala.dev/compare/heroku) calcola tre carichi di lavoro voce per voce, anche dove Heroku costa meno.
- **Il piano gratuito** esegue un servizio web, un cron job e un database Postgres senza carta; l'app va in sospensione dopo 15 minuti
  senza richieste.
- **Il disco:** il filesystem di un dyno viene eliminato a ogni riavvio. Su Figala un servizio può avere un `volume` persistente, e per
  i file caricati c'è l'[archiviazione file](../storage.md).
- **L'e-mail** fa parte della piattaforma: l'[e-mail dell'app](../email.md) sostituisce un componente aggiuntivo per l'e-mail transazionale.
- **Una sola regione**, Norimberga in Germania. Su Heroku scegli tra Stati Uniti ed Europa.
- **Non esiste un marketplace di componenti aggiuntivi.** Un servizio che usi tramite un componente aggiuntivo continua a funzionare con il proprio indirizzo e la propria chiave.
- Heroku ha annunciato nel 2026 che i nuovi contratti Enterprise Account sono disponibili solo in casi limitati; per i clienti che pagano con
  carta non ha annunciato variazioni di prezzo.

## Due mesi di credito

Con la tua ultima fattura Heroku ricevi come credito due mesi di canoni Figala, una sola volta per organizzazione: [come
inviarla](../migrate.md#migration-credit).

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Heroku a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/heroku.md. Scrivi
> figala.toml, distribuisci l'app (deploy) e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Comandi della CLI di Heroku](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Connettersi a Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Importare ed esportare database Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [Il Procfile](https://devcenter.heroku.com/articles/procfile)
- [Fase di release](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dyno: filesystem effimero](https://devcenter.heroku.com/articles/dynos)
- [Nomi di dominio personalizzati](https://devcenter.heroku.com/articles/custom-domains)
- [Un aggiornamento su Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
