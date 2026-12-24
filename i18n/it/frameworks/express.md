---
description: Distribuire un'app Express con PostgreSQL su server nell'UE: il figala.toml testato, le migrazioni prima di ogni release, l'impostazione del proxy, i limiti e cosa fare in caso di errore.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Distribuire Express (Node.js) su Figala

Figala esegue la tua app Express come server Node sempre attivo nell'UE, con un database PostgreSQL gestito, domini personalizzati
ed e-mail. Questa guida è stata verificata con Express 5.3 e pg 8.23 su Node 24 il 2026-12-24. Gli stessi passaggi valgono per Fastify,
Hono o un semplice server `node:http`.

Il piano gratuito esegue un'app con il proprio PostgreSQL senza carta; l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla successiva. Pro costa 12 € al mese per progetto, IVA esclusa: nessuna sospensione, un dominio personalizzato, ripristino a qualsiasi secondo degli ultimi 14 giorni
([prezzi](https://figala.dev/pricing.md)).

## Distribuire (deploy)

- **Dalla tua cartella:** `npx figala deploy`. La CLI crea un pacchetto della cartella senza `.env*`, `.git` e i pacchetti installati, ne esegue la build e
  attende che l'app sia online. Senza un account distribuisce comunque l'app e mostra un link per rivendicarla.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere l'app online su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy express --repo my-app`.

Figala esegue la build con Railpack: rileva npm, pnpm, yarn o bun dal lockfile, la versione di Node da `engines.node`,
ed esegue `install`, `build` (se presente) e `start` da `package.json`.

## Configurazione

Questo `figala.toml` nella radice del repository è quello che abbiamo eseguito:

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

- `predeploy` viene eseguito una volta per deployment con la nuova immagine, prima del passaggio del traffico; se fallisce, la vecchia versione continua
  a servire le richieste. Inserisci qui il tuo strumento di migrazione: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora il traffico non passa alla nuova versione.
## Express su Figala

- **Resta in ascolto sulla porta che Figala ti assegna**, su tutte le interfacce:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Nessuna funzione, nessun avvio a freddo con Pro:** il processo resta attivo, quindi WebSocket, server-sent events, timer e cache in memoria
  funzionano come sul tuo computer. Con il piano gratuito l'app va in sospensione dopo 15 minuti senza richieste.
- **TypeScript:** aggiungi uno script `build` (`tsc`) e avvia l'output (`node dist/server.js`).
- **Attività in background:** un secondo servizio con il proprio `start` (per esempio `node worker.js`) nello stesso `figala.toml` (a partire dal piano
  Pro), oppure un servizio `cron`.
- **L'indirizzo del visitatore** è nell'header `cf-connecting-ip`; la prima voce di `x-forwarded-for` può essere falsificata.
- **I file caricati** non restano sul disco dell'app dopo un deployment: usa l'[archiviazione file](../storage.md) o un volume.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto. Per saperne di più: [Variabili e segreti](../variables.md).
- Una nuova variabile è un segreto (mascherato, mai più mostrato), a meno che il suo nome non abbia un prefisso pubblico.

## Quanto tempo richiede

La nostra app di prova è passata da `figala deploy` a un indirizzo online in 4 minuti e 26 secondi il 2026-12-24, con la prima build Node del progetto.
Le build successive riutilizzano i pacchetti installati.

## In caso di errore

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su `localhost` o su una porta fissa invece che su `PORT`, manca lo script `start`, oppure un pacchetto
  necessario al server si trova solo in `devDependencies`.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
- I valori che ogni app deve rispettare (dimensione delle richieste, memoria di build, la sandbox): [Limiti](../limits.md).
