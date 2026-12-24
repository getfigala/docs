---
description: Distribuire un'app SvelteKit con rendering lato server su server nell'UE: adapter-node, il figala.toml testato, le form action dietro il proxy, un database PostgreSQL, i limiti e cosa fare quando qualcosa non funziona.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# Distribuire SvelteKit su Figala

Figala esegue la tua app SvelteKit come server Node nell'UE, con un database PostgreSQL opzionale, domini personalizzati ed e-mail.
Questa guida è stata verificata con SvelteKit 3.3 e adapter-node 6 su Node 24 il 2026-11-19.

Il piano gratuito esegue un'app con il proprio PostgreSQL senza carta; l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla successiva. Pro costa 12 € al mese per progetto, IVA esclusa: nessuna sospensione, un dominio personalizzato, ripristino a qualsiasi secondo degli ultimi 14 giorni
([prezzi](https://figala.dev/pricing.md)).

## Deploy

- **Dalla tua cartella:** `npx figala deploy`. La CLI crea un pacchetto della cartella senza `.env*`, `.git` e i pacchetti installati, ne esegue la build e
  attende che l'app sia online. Senza un account la distribuisce comunque e mostra un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere online l'app su Figala e forniscigli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy sveltekit --repo my-app`.

Figala esegue la build con Railpack: rileva npm, pnpm, yarn o bun dal lockfile, la versione di Node da `engines.node`
ed esegue `install` e `build` da `package.json`.

## Configurazione

Questo `figala.toml` nella radice del repository è quello usato dal template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora il traffico non viene spostato sulla nuova versione.
## SvelteKit su Figala

- **L'adapter:** `npm i -D @sveltejs/adapter-node`, poi passalo al plugin in `vite.config.ts` (SvelteKit 3; in
  SvelteKit 2 va in `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  `adapter-auto` non produce un server per Figala, quindi la build termina senza nulla da avviare.
- **Porta e indirizzo:** il server generato dalla build legge `PORT` e ascolta su `0.0.0.0` per impostazione predefinita; non c'è nulla da impostare.
- **Form action:** adapter-node ricava l'indirizzo dall'header `host` e presuppone `https`, il che è corretto dietro il proxy
  di Figala. Se vedi "Cross-site POST form submissions are forbidden", imposta `ORIGIN` sull'indirizzo completo dell'app.
- **Il percorso di salute:** una route che risponde 200, ad esempio `src/routes/health/+server.ts` con
  `export const GET = () => new Response("ok");`.
- **Un database:** aggiungi `[databases.db]` con `engine = "postgres"`, imposta `DATABASE_URL = "${{db.DATABASE_URL}}"` sotto
  `[services.web.env]` e leggilo sul server. Le migrazioni vanno in `predeploy`.
- **Un sito statico** (adapter-static) non ha bisogno di un server: distribuiscilo come [servizio statico](../figala-toml.md).

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nella forma `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto. Per saperne di più: [Variabili e segreti](../variables.md).
- Una nuova variabile è un segreto (mascherata, mai più mostrata), a meno che il suo nome non abbia un prefisso pubblico.
- Le variabili `PUBLIC_` vengono fornite anche alla build, quindi modificarne una richiede una nuova build (il risultato lo indica).

## Quanto tempo richiede

Il template è andato online da una cartella in meno di 5 minuti con una build a freddo (287 secondi, 2026-11-19); le build successive riutilizzano la cache.

## Quando qualcosa non funziona

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'adapter è ancora `adapter-auto`, manca il comando `start` oppure il percorso di salute non esiste.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
- I valori che ogni app deve rispettare (dimensione delle richieste, memoria di build, la sandbox): [Limiti](../limits.md).
