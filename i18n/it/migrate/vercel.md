---
description: "Sposta un'app Next.js o di altro tipo da Vercel a Figala: cosa cambia nel codice, le variabili d'ambiente, il database Postgres, i cron, il dominio e cosa è diverso su un server sempre in esecuzione."
nav: Da Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Migrare da Vercel

Su Vercel le tue route vengono eseguite come funzioni; su Figala l'app è un unico server Node sempre in esecuzione. La maggior parte delle app Next.js si sposta senza modifiche al codice. Richiede
lavoro ciò che è stato costruito sui servizi propri di Vercel.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che
dice su Vercel è stato letto nella documentazione di Vercel il 24 dicembre 2026 ([fonti](#sources)).

## 1. Controlla il codice

Avvia un [report di compatibilità](../migrate.md#the-compatibility-report): legge il repository ed elenca ciascuno di questi elementi con i relativi file.

| Su Vercel | Su Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | il server del framework stesso; vedi le [guide ai framework](../frameworks/README.md) |
| `export const runtime = "edge"` | elimina la riga: la route viene eseguita su Node |
| funzioni in `api/` senza un framework | route di un piccolo server (Express, Hono) |
| `crons` in `vercel.json` | un servizio con `type = "cron"`, `schedule` (UTC su entrambi) e un `command`; Vercel chiama un percorso, Figala esegue un comando |
| `redirects`, `rewrites`, `headers` in `vercel.json` | quelli del framework (`next.config`) |
| `maxDuration` | non serve: il primo byte deve arrivare entro 125 secondi, un job può durare un'ora |
| `@vercel/postgres` | il pacchetto `pg` con `DATABASE_URL` |
| `@vercel/kv` | Valkey con `REDIS_URL` |
| `@vercel/blob` | [archiviazione file](../storage.md) con qualsiasi client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | rimuovili, oppure distribuisci il template Umami |
| `VERCEL_URL`, `VERCEL_ENV` | una variabile definita da te |
| deployment di anteprima | [anteprime](../previews.md) per ogni pull request, a partire dal piano Pro |

`figala.toml` per un'app Next.js con un job giornaliero:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Poi esegui `npx figala deploy`. La [guida a Next.js](../frameworks/nextjs.md) contiene i dettagli: immagini, cache, output standalone.

## 2. Sposta le variabili

```bash
vercel env pull .env --environment=production
```

Vercel non restituisce il valore di un **Secret**: al suo posto il file contiene un segnaposto. Recupera questi valori da dove provengono (Stripe, il tuo
provider e-mail) oppure creane di nuovi: è una buona occasione per ruotarli. Rimuovi anche `DATABASE_URL` o `POSTGRES_URL` se il database viene spostato. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente si usa `set_env`. I valori `NEXT_PUBLIC_*` vengono incorporati nel codice per il browser: richiedono una build, e `figala deploy` ne esegue una. Elimina il file `.env` quando hai finito.

## 3. Copia il database Postgres

Vercel non ha più un proprio Postgres da dicembre 2024: il tuo database si trova presso Neon, Supabase o un altro provider del Marketplace. Puoi lasciarlo
lì e spostare solo la variabile. Se lo vuoi accanto all'app, usa l'indirizzo **diretto** del provider, non quello con pooling:

Figala copia il database per te e confronta il numero di righe di ogni tabella su entrambi i lati. Nel pannello è la
pagina **Migration**; con l'API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` è quello del report di compatibilità ([come avviarne uno](../migrate.md#the-compatibility-report)). La stringa di connessione viene
salvata cifrata ed eliminata al termine della copia.

La copia è uno snapshot: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Metti la vecchia app in modalità di sola lettura o di manutenzione
per la copia finale, oppure esegui una prima copia di prova e un'altra subito prima del passaggio, in un database nuovo. Se il vecchio database usa estensioni
(`pgvector`, `postgis`), elencale prima in `figala.toml` ([Database](../databases.md#postgres-only)).

## 4. Verifica, poi sposta il dominio

L'app è prima disponibile su `<project>.figala.app`. Quando lì funziona tutto:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico venga spostato ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS sostituisci il `CNAME` di Vercel, o il suo record `A` per un dominio radice (apex), con ciò che Figala mostra. Se i name server del dominio sono
quelli di Vercel, sposta prima la zona presso un provider DNS: Figala non gestisce zone DNS.

Mantieni la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Cosa è diverso

- **Un server, non funzioni.** La memoria si conserva tra una richiesta e l'altra, i WebSocket funzionano e con un piano a pagamento non ci sono avvii a freddo. Anche un processo
  con una perdita di memoria si nota: quando raggiunge il limite, viene riavviato.
- **Nessuna rete edge per il tuo codice.** Le richieste arrivano attraverso l'edge di Cloudflare; il codice viene eseguito in un solo luogo, Norimberga, in Germania.
- **Un prezzo fisso per progetto, non per utente.** Pro costa €12 al mese IVA esclusa, database compreso.
  [Figala e Vercel a confronto](https://figala.dev/compare/vercel) calcola tre carichi di lavoro voce per voce, anche dove Vercel costa meno.
- **Il piano gratuito consente l'uso commerciale.** Il piano Hobby di Vercel è per uso personale e non commerciale.

## Due mesi di credito

Con la tua ultima fattura di Vercel ricevi come credito due mesi di canoni Figala, una sola volta per organizzazione: [come
inviarla](../migrate.md#migration-credit).

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Vercel a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/vercel.md. Scrivi
> figala.toml, distribuisci l'app (deploy) e avvisami prima di copiare il database o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Variabili d'ambiente sensibili](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres su Vercel](https://vercel.com/docs/postgres)
- [Cron job](https://vercel.com/docs/cron-jobs)
- [Durata delle funzioni](https://vercel.com/docs/functions/configuring-functions/duration)
- [Variabili d'ambiente di sistema](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Aggiungere un dominio](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Termini di servizio: il piano Hobby](https://vercel.com/legal/terms)
