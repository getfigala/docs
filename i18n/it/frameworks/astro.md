---
description: Distribuisci un sito Astro con rendering lato server su Figala: l'adapter Node, HOST, il figala.toml testato, i limiti e cosa fare quando qualcosa non funziona.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Distribuire Astro (rendering lato server) su Figala

Figala esegue la tua app Astro come server nell'UE, con un database PostgreSQL opzionale, domini
personalizzati ed e-mail. Questa guida è stata verificata con Astro 7.4 il 2026-11-19.

## Distribuire

- **Dalla tua cartella:** `npx figala deploy` (la CLI impacchetta la cartella senza `.env*`, `.git` e `node_modules`, esegue la build
  e attende che l'app sia online). Senza un account distribuisce comunque e stampa un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  viene distribuito, e con il piano Pro ogni pull request ottiene un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere online l'app su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy astro --repo my-app`.

Figala esegue la build con Railpack: rileva npm, pnpm, yarn o bun dal lockfile, la versione di Node da `engines.node`,
ed esegue `install`, `build` e `start` da `package.json`. L'app deve restare in ascolto sulla porta indicata dalla variabile `PORT`.

## Configurazione

Un `figala.toml` opzionale nella radice del repository descrive i servizi, il database e le variabili. Quella
qui sotto è la configurazione testata del template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Con `output: 'server'` e `@astrojs/node` in modalità `standalone` il server è `dist/server/entry.mjs`; legge `PORT` e `HOST`. Imposta `HOST = "0.0.0.0"` (altrimenti il server standalone resta in ascolto sull'host indicato in `astro.config.mjs`, che per impostazione predefinita non è raggiungibile dall'esterno del container).

Il controllo di salute (`health`) deve rispondere con 2xx quando l'app è pronta; fino ad allora nessun traffico viene spostato sulla nuova versione.

## Astro su Figala

- **L'adapter:** `@astrojs/node` con `mode: 'standalone'` (vedi `astro.config.mjs`); questa guida tratta il rendering
  lato server.
- **Variabili:** le variabili `PUBLIC_` vengono passate alla build; le altre vengono lette a runtime sul server
  (`import.meta.env` / `process.env` nel codice lato server).
- **Un database:** aggiungi `[databases.db]` e leggi `process.env.DATABASE_URL` negli endpoint lato server e nelle server island.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto.
- Una nuova variabile è un segreto (mascherato, mai più mostrato) a meno che il suo nome non abbia un prefisso pubblico (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); le variabili con prefisso pubblico sono disponibili anche in fase di build, quindi modificarne una
  richiede una nuova build (il risultato lo indica).

## Limiti

- **Richieste:** il corpo di una richiesta può essere al massimo di 100 MB, e la risposta deve iniziare entro 125 secondi (l'edge davanti a
  Figala). Per le operazioni lunghe usa lo streaming, oppure eseguile come job (`figala job run`).
- **Build:** ogni build riceve 2 vCPU e 2 GiB di memoria. Una build molto grande (un bundle di amministrazione voluminoso, un monorepo) può esaurirla;
  l'errore riporta `build.oom`. Alleggerisci la build o suddividila.
- **Sandbox:** le app girano sotto gVisor. ICMP raw (ping) e Docker all'interno dell'app non sono disponibili.
- **Memoria:** la memoria del piano è condivisa tra i servizi di un progetto (piano gratuito: 512 MB per un'app). Imposta la dimensione di un servizio in
  `figala.toml` (`size = "1gb"`).

## Quanto tempo richiede

Il template è andato online da una cartella in circa 4.5 minuti con una build a freddo (11-19).

## Quando qualcosa non funziona

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su `localhost` invece che su `0.0.0.0`, manca lo script `start`, il
  percorso del controllo di salute non esiste, oppure manca una variabile necessaria in fase di build.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
