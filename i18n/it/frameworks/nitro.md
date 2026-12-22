---
description: "Distribuire un server Nitro su Figala: il figala.toml testato, un database, le variabili, i limiti e cosa fare in caso di errore."
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Distribuire Nitro su Figala

Figala esegue la tua app Nitro come server nell'UE, con un database PostgreSQL opzionale, domini
personalizzati ed e-mail. Questa guida è stata verificata con Nitro 2.13 il 2026-11-19.

## Distribuire

- **Dalla tua cartella:** `npx figala deploy` (la CLI impacchetta la cartella senza `.env*`, `.git` e `node_modules`, esegue la build
  e attende che l'app sia online). Senza un account la distribuisce comunque e stampa un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment, e con il piano Pro ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere l'app online su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy nitro --repo my-app`.

Figala esegue la build con Railpack: rileva npm, pnpm, yarn o bun dal lockfile, la versione di Node da `engines.node`,
ed esegue `install`, `build` e `start` da `package.json`. L'app deve restare in ascolto sulla porta indicata dalla variabile `PORT`.

## Configurazione

Un `figala.toml` opzionale nella radice del repository descrive i servizi, il database e le variabili. Quella
qui sotto è la configurazione testata del template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Senza un preset, Nitro esegue la build per `node-server`; il server è `.output/server/index.mjs`. Legge `PORT` e resta in ascolto su tutte le interfacce; `HOST` è opzionale (misurato il 2026-11-19).

Il controllo di salute (`health`) deve rispondere con un 2xx quando l'app è pronta; fino ad allora nessun traffico viene spostato sulla nuova versione.

## Nitro su Figala

- **Non serve un preset Figala:** l'output predefinito `node-server` è ciò che Figala esegue.
- **Archiviazione:** `useStorage()` di Nitro con il driver di memoria predefinito vale per singola istanza e si perde al riavvio. Per i dati che
  devono durare, usa il database del progetto (`DATABASE_URL`), l'archiviazione file (`[buckets.<name>]` in `figala.toml`, le
  variabili `S3_*`) oppure un servizio Valkey.
- **Attività pianificate:** preferisci un servizio cron di Figala (`type = "cron"`, `schedule`, `command`) allo scheduler interno al processo di Nitro
  quando è in esecuzione più di un'istanza (su Business un servizio web ne esegue 2 per impostazione predefinita).

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto.
- Una nuova variabile è un segreto (mascherata, mai più mostrata) a meno che il suo nome non abbia un prefisso pubblico (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); le variabili con prefisso pubblico sono disponibili anche in fase di build, quindi modificarne una
  richiede una nuova build (il risultato lo indica).

## Limiti

- **Richieste:** il corpo di una singola richiesta può essere al massimo di 100 MB, e la risposta deve iniziare entro 125 secondi (l'edge davanti a
  Figala). Per le operazioni lunghe usa lo streaming, oppure eseguile come job (`figala job run`).
- **Build:** ogni build riceve 2 vCPU e 2 GiB di memoria. Una build molto grande (un grande bundle di amministrazione, un monorepo) può esaurire la memoria;
  l'errore riporta `build.oom`. Alleggerisci la build o suddividila.
- **Sandbox:** le app vengono eseguite sotto gVisor. ICMP raw (ping) e Docker all'interno dell'app non sono disponibili.
- **Memoria:** la memoria del piano è condivisa tra i servizi di un progetto (piano gratuito: 512 MB per un'app). Imposta la dimensione di un servizio in
  `figala.toml` (`size = "1gb"`).

## Quanto tempo ci vuole

Il template è andato online da una cartella in circa 4.5 minuti con una build a freddo (11-19).

## In caso di errore

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su `localhost` invece che su `0.0.0.0`, manca lo script `start`, il
  percorso del controllo di salute non esiste, oppure manca una variabile necessaria in fase di build.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
