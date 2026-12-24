---
description: Sposta un'app su Figala da Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable o Bolt: una guida per ogni piattaforma, il report di compatibilità, le variabili, il database Postgres con un controllo del numero di righe e il passaggio del dominio.
nav: Migrare da un'altra piattaforma
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Migrare da un'altra piattaforma

Una migrazione ha sei passaggi. La vecchia piattaforma continua a servire i tuoi utenti fino all'ultimo:

1. Scegli la piattaforma di origine e il repository.
2. Leggi il **report di compatibilità**: che cosa nel codice è legato alla vecchia piattaforma, con il sostituto su Figala.
3. Incolla le variabili.
4. Copia il database Postgres. Figala confronta il numero di righe di ogni tabella.
5. Controlla l'app al suo indirizzo Figala.
6. Sposta il dominio, solo dopo la tua approvazione.

Nella dashboard questa è la pagina **Migrazione** della tua organizzazione (Inizia → Con una migrazione). Tutto
ciò che segue funziona anche con l'[API](/docs/api), quindi un agente può fare lo stesso.

## Una guida per ogni piattaforma

Ogni guida fa corrispondere riga per riga la configurazione della vecchia piattaforma a `figala.toml`, spiega come esportare le variabili e il database
ed elenca che cosa è diverso o manca su Figala:

| Da | Che cosa si sposta |
|---|---|
| [Heroku](migrate/heroku.md) | il `Procfile`, le config vars, Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, variabili d'ambiente, Render Postgres, cron job, dischi |
| [Railway](migrate/railway.md) | `railway.json` o `railway.toml`, variabili, Postgres, volumi, pianificazioni cron |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, segreti, Managed Postgres, volumi, job pianificati |
| [Vercel](migrate/vercel.md) | funzioni, `vercel.json`, cron, variabili d'ambiente, un database del Marketplace |
| [Netlify](migrate/netlify.md) | `netlify.toml`, funzioni, moduli, funzioni pianificate, variabili d'ambiente |
| [Coolify](migrate/coolify.md) | applicazioni, risorse Docker Compose, database, attività pianificate |
| [Koyeb](migrate/koyeb.md) | servizi, variabili d'ambiente, un Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | app `Deno.serve`, Deno KV, `Deno.cron`, un database Prisma Postgres |
| [Val Town](migrate/val-town.md) | val HTTP e cron, `std/sqlite`, `std/blob` |
| Lovable o Bolt | [Ospitare un'app Lovable](choose/lovable-app-hosting.md) |
| un file Docker Compose su qualsiasi server | [Distribuire da un file Docker Compose](/docs/docker-compose) |

Da una piattaforma che non è nell'elenco funzionano gli stessi tre comandi: `npx figala deploy` nella cartella, `figala env push .env` per le
variabili e `figala db shell -- -f dump.sql` per un dump Postgres.

## Il report di compatibilità

Figala legge il repository ed elenca che cosa non funzionerà allo stesso modo fuori dalla vecchia piattaforma. Ogni segnalazione contiene il
pattern, i file e il sostituto:

| Segnalazione | Sostituto su Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Il pacchetto `pg` con `DATABASE_URL`, un database Valkey con `REDIS_URL`, l'archiviazione file con qualsiasi client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Misurano solo su Vercel: rimuovili, oppure distribuisci il template Umami |
| `export const runtime = 'edge'` | Elimina la riga: Figala esegue Node, la route funziona allo stesso modo |
| redirect, rewrite e header di `vercel.json` | Quelli del framework (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| cron di `vercel.json` | Un servizio cron in `figala.toml` |
| funzioni `api/` (Vercel, senza Next.js), `netlify/functions/` | Route dell'app, oppure un servizio separato |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; il modulo gestito dall'app, il messaggio inviato con l'[e-mail dell'app](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Servizi e database in [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Convertito in `figala.toml` per te: [Distribuire da un file Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` e altre variabili della piattaforma | Una tua variabile, oppure l'indirizzo del servizio |

Avvia un report da un repository nell'installazione GitHub della tua organizzazione (Figala lo legge soltanto):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Oppure invia direttamente i file (`files`: percorso → contenuto, al massimo 300 file e 2 MB), per esempio da una cartella locale
che non è su GitHub. Puoi rileggere il report in qualsiasi momento con `GET /v1/imports/{id}/report`; le segnalazioni sono in
`findings`, ognuna con `id`, `rule`, `severity` (`warning` o `info`), `pattern`, `files` e `replacement` (in inglese;
la dashboard lo mostra nella tua lingua).

## Variabili

Incolla il `.env` della vecchia piattaforma in un servizio con `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Ogni valore viene salvato come segreto. Le variabili proprie della vecchia piattaforma
vengono saltate: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` e
`FIGALA_*`. La risposta elenca le chiavi, mai i valori. Il deployment successivo parte con queste variabili.

## Database

Figala copia un database Postgres in un database Postgres del progetto con `pg_dump` e `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Il database di destinazione deve essere pronto. Le sue tabelle con gli stessi nomi vengono sostituite, quindi copia in un database nuovo.
- Vengono trasferiti lo schema, i dati, le sequenze, gli indici, le viste e i vincoli. I proprietari e i permessi (grant) no:
  tutto appartiene all'utente proprio del database.
- Se l'origine usa estensioni, attivale prima nella destinazione ([Database](/docs/databases)).
- Il vecchio database deve accettare connessioni da internet con una password (la maggior parte dei provider ha una stringa di
  connessione per questo).
- L'importazione viene eseguita in background. `GET /v1/imports/{id}` mostra `database.status`: `queued`, `running`, poi `done`
  con il numero di tabelle e di righe su entrambi i lati, oppure `failed` con l'errore. Una tabella con un numero di righe diverso viene
  elencata, e l'importazione è considerata non riuscita.
- La stringa di connessione viene salvata cifrata ed eliminata al termine dell'importazione.

Se il vecchio database non è raggiungibile da internet, crea un dump da un punto in cui è raggiungibile
(`pg_dump --no-owner --no-acl -f dump.sql …`) e caricalo attraverso un tunnel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey e altri database non vengono copiati in questo modo: esporta dal vecchio provider e importa con gli
strumenti propri del database.

## Prima l'indirizzo figala.app, poi il dominio

L'app è in esecuzione al suo indirizzo Figala (`<service>--<project>.figala.app`) mentre la vecchia piattaforma continua a servire il dominio.
Quando lì tutto funziona, aggiungi il dominio al servizio e modifica i record come descritto in
[Domini personalizzati](/docs/domains). Finché non lo fai, non si sposta nulla.

## Piattaforme in chiusura

- **Val Town** smette di eseguire i val il 10 gennaio 2027. Un val si sposta su Figala come piccola app Deno o Node, e il suo handler resta com'è:
  [Migrare da Val Town](migrate/val-town.md).
- **Deno Deploy** chiude ad aprile 2027. L'app mantiene `Deno.serve`; Deno KV passa a Postgres con uno script:
  [Migrare da Deno Deploy](migrate/deno-deploy.md).

## Credito di migrazione

Carica l'ultima fattura del vecchio provider (PDF, al massimo 5 MB) con `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, ruolo proprietario o fatturazione). Dopo l'approvazione di un amministratore Figala, ricevi due mesi di canone come
credito: con un piano mensile il 100% di sconto per due mesi, con un piano annuale il canone di due mesi sul saldo. Vale una sola volta per
organizzazione.

## Con un agente

Dai al tuo agente il report e questa pagina, per esempio: "Leggi figala.dev/docs/migrate e applica le modifiche del report di
compatibilità Figala in questo repository; il report è `GET /v1/imports/<id>/report`." Nella dashboard trovi questa frase
pronta da copiare. Il passaggio del dominio resta a te.
