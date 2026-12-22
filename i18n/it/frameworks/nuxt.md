---
description: Distribuisci un'app Nuxt su Figala: il figala.toml testato, la configurazione di runtime, un database, le variabili, i limiti e cosa fare quando qualcosa non va.
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Distribuire Nuxt su Figala

Figala esegue la tua app Nuxt come server nell'UE, con un database PostgreSQL facoltativo, domini
personalizzati ed e-mail. Questa guida è stata verificata con Nuxt 4.6 il 2026-11-19.

## Distribuire

- **Dalla tua cartella:** `npx figala deploy` (la CLI impacchetta la cartella senza `.env*`, `.git` e `node_modules`, esegue la build
  e attende che l'app sia online). Senza un account distribuisce comunque l'app e mostra un link per rivendicarla.
- **Da GitHub:** collega il repository (`figala git connect owner/name` oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere online l'app su Figala e passagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy nuxt --repo my-app`.

Figala esegue la build con Railpack: rileva npm, pnpm, yarn o bun dal lockfile, la versione di Node da `engines.node`,
ed esegue `install`, `build` e `start` da `package.json`. L'app deve restare in ascolto sulla porta indicata dalla variabile `PORT`.

## Configurazione

Un file `figala.toml` facoltativo nella root del repository descrive i servizi, il database e le variabili. Quella
qui sotto è la configurazione testata del template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

Nuxt esegue la build con il preset predefinito di Nitro, `node-server`; il server è `.output/server/index.mjs`. Legge `PORT` e resta in ascolto su tutte le interfacce; `HOST` è facoltativa (un'app Nuxt senza di essa è andata online il 2026-11-19, il template la imposta comunque).

Il controllo di salute (`health`) deve rispondere con 2xx quando l'app è pronta; fino ad allora nessun traffico viene spostato sulla nuova versione.

## Nuxt su Figala

- **Configurazione di runtime:** i valori di `runtimeConfig` possono essere sovrascritti a runtime con le variabili `NUXT_*`
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`); una variabile `NUXT_PUBLIC_` viene passata anche alla build.
- **Un database:** aggiungi `[databases.db]` (`engine = "postgres"`) e leggi `process.env.DATABASE_URL` nelle route del server
  (`server/api/*`), ad esempio con Drizzle; le migrazioni vanno in `predeploy`.
- **Lo script `postinstall`** (`nuxt prepare`) viene eseguito durante la build come di consueto.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` oppure `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto.
- Una nuova variabile è un segreto (mascherato, mai più mostrato) a meno che il suo nome abbia un prefisso pubblico (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); le variabili con prefisso pubblico sono disponibili anche durante la build, quindi modificarne una
  richiede una nuova build (il risultato lo indica).

## Limiti

- **Richieste:** il corpo di una richiesta può essere al massimo di 100 MB e la risposta deve iniziare entro 125 secondi (l'edge davanti a
  Figala). Per le operazioni lunghe usa lo streaming oppure eseguile come job (`figala job run`).
- **Build:** ogni build dispone di 2 vCPU e 2 GiB di memoria. Una build molto grande (un grosso bundle di amministrazione, un monorepo) può esaurirla;
  l'errore riporta `build.oom`. Alleggerisci la build o suddividila.
- **Sandbox:** le app vengono eseguite in gVisor. ICMP raw (ping) e Docker all'interno dell'app non sono disponibili.
- **Memoria:** la memoria del piano è condivisa tra i servizi di un progetto (piano gratuito: 512 MB per un'app). Imposta la dimensione di un servizio in
  `figala.toml` (`size = "1gb"`).

## Quanto tempo richiede

Il template è andato online da una cartella in circa 5.5 minuti con una build a freddo (11-19).

## Quando fallisce

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su `localhost` invece che su `0.0.0.0`, manca lo script `start`, il
  percorso del controllo di salute non esiste oppure manca una variabile necessaria alla build.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
