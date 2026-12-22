---
description: Sposta un'app su Figala da Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt o Val Town: il report di compatibilità con la sostituzione per ogni segnalazione, le variabili, il database Postgres con un controllo del numero di righe, l'indirizzo figala.app e il passaggio del dominio.
nav: Migrare da un'altra piattaforma
updated: 2026-12-21
source: migrate.md
source_hash: f3bd7ea6c06df176
translation: machine
---
# Migrare da un'altra piattaforma

Una migrazione ha sei passaggi. La vecchia piattaforma continua a servire i tuoi utenti fino all'ultimo:

1. Scegli la piattaforma di origine e il repository.
2. Leggi il **report di compatibilità**: cosa nel codice è legato alla vecchia piattaforma, con la sostituzione su Figala.
3. Incolla le variabili.
4. Copia il database Postgres. Figala confronta il numero di righe di ogni tabella.
5. Controlla l'app sul suo indirizzo Figala.
6. Passa il dominio, solo dopo averlo approvato.

Nella dashboard è la pagina **Migrazione** della tua organizzazione (Inizia → Con una migrazione). Tutto quello
che segue funziona anche con l'[API](/docs/api), quindi un agente può fare lo stesso.

## Il report di compatibilità

Figala legge il repository ed elenca cosa non funzionerà allo stesso modo fuori dalla vecchia piattaforma. Ogni segnalazione indica
il pattern, i file e la sostituzione:

| Segnalazione | Sostituzione su Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Il pacchetto `pg` con `DATABASE_URL`, un database Valkey con `REDIS_URL`, l'archiviazione file con qualsiasi client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Misurano solo su Vercel: rimuovili, oppure distribuisci il template Umami |
| `export const runtime = 'edge'` | Elimina la riga: Figala esegue Node, la route funziona allo stesso modo |
| Redirect, rewrite e header di `vercel.json` | Quelli del framework stesso (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| I cron di `vercel.json` | Un servizio cron in `figala.toml` |
| Funzioni `api/` (Vercel, senza Next.js), `netlify/functions/` | Route dell'app, oppure un servizio separato |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; il modulo gestito dall'app, la posta inviata con l'[e-mail dell'app](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Servizi e database in [`figala.toml`](/docs/figala-toml) |
| `process.env.VERCEL_URL` e altre variabili della piattaforma | Una tua variabile, oppure l'indirizzo del servizio |

Avvia un report da un repository dell'installazione GitHub della tua organizzazione (Figala si limita a leggerlo):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Oppure invia direttamente i file (`files`: percorso → contenuto, al massimo 300 file e 2 MB), per esempio da una cartella locale
che non è su GitHub. Rileggi il report in qualsiasi momento con `GET /v1/imports/{id}/report`; le segnalazioni sono in
`findings`, ciascuna con `id`, `rule`, `severity` (`warning` o `info`), `pattern`, `files` e `replacement` (in inglese;
la dashboard mostra la sostituzione nella tua lingua).

## Variabili

Incolla il `.env` della vecchia piattaforma su un servizio con `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Ogni valore viene salvato come segreto. Le variabili proprie della vecchia piattaforma
vengono saltate: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` e
`FIGALA_*`. La risposta elenca le chiavi, mai i valori. Il prossimo deployment parte con queste variabili.

## Database

Figala copia un database Postgres in un database Postgres del progetto con `pg_dump` e `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Il database di destinazione deve essere pronto. Le sue tabelle con gli stessi nomi vengono sostituite, quindi copia in un database nuovo.
- Vengono copiati lo schema, i dati, le sequenze, gli indici, le viste e i vincoli. I proprietari e i permessi no:
  tutto appartiene all'utente del database stesso.
- Se l'origine usa estensioni, attivale prima nella destinazione ([Database](/docs/databases)).
- Il vecchio database deve accettare connessioni da internet con una password (la maggior parte dei provider offre una stringa
  di connessione per questo).
- L'importazione viene eseguita in background. `GET /v1/imports/{id}` mostra `database.status`: `queued`, `running`, poi `done`
  con il numero di tabelle e di righe da entrambe le parti, oppure `failed` con l'errore. Una tabella il cui numero di righe è diverso viene
  elencata, e l'importazione conta come non riuscita.
- La stringa di connessione viene salvata cifrata ed eliminata al termine dell'importazione.

MariaDB, Valkey e gli altri database non vengono copiati in questo modo: esporta dal vecchio provider e importa con gli
strumenti del database stesso.

## Prima l'indirizzo figala.app, poi il dominio

L'app gira sul suo indirizzo Figala (`<service>--<project>.figala.app`) mentre la vecchia piattaforma continua a servire il dominio.
Quando lì funziona tutto, aggiungi il dominio al servizio e modifica i record come descritto in
[Domini personalizzati](/docs/domains). Finché non lo fai, non si sposta nulla.

## Da Val Town

Val Town smette di eseguire i val il 10 gennaio 2027; il codice è in sola lettura dal 10 dicembre 2026
([annuncio](https://blog.val.town/winding-down), 10 novembre 2026). Un val passa a Figala come piccola app Deno o Node.
L'handler resta com'è; solo la riga che lo serve è nuova.

**1. Recupera il codice.** Clona ogni val con la CLI `vt` di Val Town (`deno install -grAf jsr:@valtown/vt`, poi `vt clone <val>`),
oppure usa la sua sincronizzazione con GitHub. Gli import da `https://esm.town/v/…` vengono caricati da Val Town e smettono di funzionare insieme a Val Town: copia quei file
nel progetto.

**2. Servi l'handler HTTP.** Il file HTTP di un val esporta una funzione da `Request` a `Response` (un'app Hono esporta
`app.fetch`). Aggiungi `main.ts` accanto a esso, e un `deno.json` con un task di avvio:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Gli import `npm:` e `jsr:` funzionano come su Val Town. Distribuisci la cartella con `figala deploy` (o con il caricamento dalla dashboard); la
build riconosce il `deno.json`. Val Town stessa consiglia Node a lungo termine, perché anche l'hosting di Deno è in fase
di chiusura: lo stesso handler gira su Node con `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Cosa sostituisce la libreria standard di Val Town:**

| Su Val Town | Su Figala |
|---|---|
| `std/sqlite` (libSQL) | un [database Postgres](/docs/databases), con lo schema riscritto per Postgres (un dump SQLite non si carica in Postgres così com'è); oppure il pacchetto `@libsql/client` con un file SQLite su un [volume](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | l'[archiviazione file](/docs/storage) con qualsiasi client S3 |
| `std/email` (invio) | l'[e-mail dell'app](/docs/email) via SMTP; la ricezione di e-mail a un indirizzo (`@valtown.email`) non ha un equivalente su Figala |
| Val cron | un servizio `cron` in [`figala.toml`](/docs/figala-toml): la pianificazione è in UTC, come su Val Town; chiama l'handler dal comando e gestisci tu `lastRunAt` se il val lo usava |
| Variabili d'ambiente | [variabili](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` le legge |

**4. L'indirizzo.** Un indirizzo `*.val.run` non può più essere puntato altrove (i redirect di Val Town si potevano impostare fino al
10 dicembre 2026). I webhook e i link che lo usano devono passare al nuovo indirizzo; un dominio personalizzato si sposta come descritto in
[Domini personalizzati](/docs/domains). Sul piano gratuito l'app va in sospensione dopo 15 minuti senza richieste e si riattiva alla
richiesta successiva.

## Credito per la migrazione

Carica l'ultima fattura del vecchio provider (PDF, al massimo 5 MB) con `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, ruolo owner o billing). Dopo che un amministratore di Figala l'ha approvata, ricevi due mesi di canone come
credito: con un piano mensile il 100% di sconto per due mesi, con un piano annuale due mesi di canone sul saldo. Vale una volta per
organizzazione.

## Con un agente

Dai al tuo agente il report e questa pagina, per esempio: "Leggi figala.dev/docs/migrate e applica in questo repository le modifiche del
report di compatibilità di Figala; il report è `GET /v1/imports/<id>/report`." La dashboard ha questa frase pronta da copiare. Il passaggio
del dominio resta a te.
