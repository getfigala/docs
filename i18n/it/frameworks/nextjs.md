---
description: Distribuisci (deploy) un'app Next.js su Figala con PostgreSQL e Drizzle: il figala.toml testato, le migrazioni, le variabili, i limiti e cosa fare in caso di errore.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Distribuire Next.js su Figala

Figala esegue la tua app Next.js come server nell'UE, con un database PostgreSQL opzionale, domini
personalizzati ed e-mail. Questa guida è stata verificata con Next.js 16.4 il 2026-11-19.

## Distribuire

- **Dalla tua cartella:** `npx figala deploy` (la CLI impacchetta la cartella senza `.env*`, `.git` e `node_modules`, esegue la build
  e attende che l'app sia online). Senza un account distribuisce comunque l'app e stampa un link per rivendicarla.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  distribuisce l'app, e con il piano Pro ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere online l'app su Figala e passagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy nextjs --repo my-app` crea il tuo repository dal template Next.js + Drizzle.

Figala esegue la build con Railpack: rileva npm, pnpm, yarn o bun dal lockfile, la versione di Node da `engines.node`,
ed esegue `install`, `build` e `start` da `package.json`. L'app deve essere in ascolto sulla variabile `PORT`.

## Configurazione

Un file `figala.toml` opzionale nella radice del repository descrive i servizi, il database e le variabili. Quello
qui sotto è la configurazione testata del template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`next start` (lo script `start` predefinito) è in ascolto su `PORT`; non serve `output: "standalone"`.

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora nessun traffico viene spostato sulla nuova versione.

## Next.js su Figala

- **Server Actions e deployment:** Figala imposta `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` una volta per servizio (la stessa in
  ogni build) e `NEXT_DEPLOYMENT_ID` per ogni build, così le Server Actions continuano a funzionare tra deployment e istanze.
- **Rendering dinamico:** Next.js 16 esegue il rendering statico per impostazione predefinita. Una pagina che legge il database al momento della richiesta deve
  dichiararlo esplicitamente, per esempio con `await connection()` da `next/server` prima della query; altrimenti la build legge il
  database una sola volta.
- **Immagini:** `next/image` ottimizza sul server (con sharp); le immagini ottimizzate vengono conteggiate nella memoria e nello
  spazio di archiviazione temporaneo dell'app.
- **ISR con più di un'istanza:** la cache predefinita è per istanza. Con `replicas > 1` (su Business il valore predefinito
  è 2) usa una cache condivisa (un servizio Valkey e un cache handler), oppure imposta `replicas = 1`.
- **Migrazioni:** mettile in `predeploy` (`npm run db:migrate` con Drizzle, `npx prisma migrate deploy` con Prisma):
  vengono eseguite una volta per deployment, con la nuova immagine, prima che il traffico venga spostato; se non riescono, la vecchia versione continua a
  servire il traffico.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto.
- Una nuova variabile è un segreto (mascherato, non più mostrato) a meno che il suo nome non abbia un prefisso pubblico (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); le variabili con prefisso pubblico sono disponibili anche in fase di build, quindi modificarne una
  richiede una nuova build (il risultato lo segnala).

## Limiti

- **Richieste:** al massimo 100 MB per corpo di richiesta, e la risposta deve iniziare entro 125 secondi (l'edge davanti a
  Figala). Per le operazioni lunghe usa lo streaming, oppure eseguile come job (`figala job run`).
- **Build:** ogni build dispone di 2 vCPU e 2 GiB di memoria. Una build molto grande (un grosso bundle di amministrazione, un monorepo) può esaurirla;
  l'errore riporta `build.oom`. Alleggerisci la build o suddividila.
- **Sandbox:** le app vengono eseguite in gVisor. ICMP raw (ping) e Docker all'interno dell'app non sono disponibili.
- **Memoria:** la memoria del piano è condivisa tra i servizi di un progetto (piano gratuito: 512 MB per un'app). Imposta la dimensione di un servizio in
  `figala.toml` (`size = "1gb"`).

## Quanto tempo richiede

Il template (Next.js 16 + Drizzle + PostgreSQL) è andato online da una cartella in 6 minuti con una build a freddo (11-19); le build successive riutilizzano la cache.

## In caso di errore

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su `localhost` invece che su `0.0.0.0`, manca lo script `start`, il
  percorso del controllo di salute non esiste, oppure manca una variabile necessaria in fase di build.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
