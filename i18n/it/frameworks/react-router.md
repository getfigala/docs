---
description: Distribuisci un'app React Router (modalità framework) su Figala: il figala.toml testato, un database, le variabili, i limiti e cosa fare quando fallisce.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# Distribuire React Router (modalità framework) su Figala

Figala esegue la tua app React Router come server nell'UE, con un database PostgreSQL opzionale, domini
personalizzati ed e-mail. Questa guida è stata verificata con React Router 8.5 il 2026-11-19.

## Distribuire

- **Dalla tua cartella:** `npx figala deploy` (la CLI impacchetta la cartella senza `.env*`, `.git` e `node_modules`, esegue la build
  e attende che l'app sia online). Senza un account la distribuisce comunque e stampa un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment, e con il piano Pro ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere online l'app su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy react-router --repo my-app`.

Figala esegue la build con Railpack: rileva npm, pnpm, yarn o bun dal lockfile, la versione di Node da `engines.node`,
ed esegue `install`, `build` e `start` da `package.json`. L'app deve essere in ascolto sulla porta indicata dalla variabile `PORT`.

## Configurazione

Un `figala.toml` opzionale nella radice del repository descrive i servizi, il database e le variabili. Quella
qui sotto è la configurazione testata del template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (lo script `start` predefinito) serve le route renderizzate lato server e gli asset client; legge `PORT` e `HOST`.

Il controllo di salute (`health`) deve rispondere con un codice 2xx quando l'app è pronta; fino ad allora nessun traffico viene spostato sulla nuova versione.

## React Router su Figala

- **Rendering lato server:** mantieni `ssr: true` in `react-router.config.ts`; loader e action vengono eseguiti su Figala.
- **Una route di salute:** una resource route senza UI (`app/routes/health.ts` che esporta un `loader` che restituisce JSON) è un
  buon controllo di salute; aggiungila ad `app/routes.ts`.
- **Un database:** aggiungi `[databases.db]` e leggi `process.env.DATABASE_URL` in loader e action (moduli solo lato server).

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti come `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto.
- Una nuova variabile è un segreto (mascherato, mai più mostrato) a meno che il suo nome non abbia un prefisso pubblico (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); le variabili con prefisso pubblico sono disponibili anche in fase di build, quindi modificarne una
  richiede una nuova build (il risultato lo indica).

## Limiti

- **Richieste:** il corpo di una richiesta è al massimo di 100 MB, e la risposta deve iniziare entro 125 secondi (l'edge davanti a
  Figala). Invia in streaming le operazioni lunghe, oppure eseguile come job (`figala job run`).
- **Build:** ogni build dispone di 2 vCPU e 2 GiB di memoria. Una build molto grande (un grosso bundle di amministrazione, un monorepo) può esaurirla;
  l'errore riporta `build.oom`. Alleggerisci la build o dividila.
- **Sandbox:** le app vengono eseguite sotto gVisor. ICMP raw (ping) e Docker all'interno dell'app non sono disponibili.
- **Memoria:** la memoria del piano è condivisa tra i servizi di un progetto (piano gratuito: 512 MB per un'app). Imposta la dimensione di un servizio in
  `figala.toml` (`size = "1gb"`).

## Quanto tempo richiede

Il template è andato online da una cartella in circa 4 minuti con una build a freddo (11-19).

## Quando fallisce

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su `localhost` invece che su `0.0.0.0`, manca lo script `start`, il
  percorso del controllo di salute non esiste, oppure manca una variabile necessaria in fase di build.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
