---
description: Distribuisci la tua prima app su Figala con il tuo agente o con un solo comando, prima ancora di avere un account, poi rivendicala.
nav: Distribuisci la tua prima app
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Distribuisci la tua prima app

<!-- box: fit -->

### A cosa serve Figala

App complete: servizi web, worker in background, cron job, Postgres con ripristino a un momento preciso, archiviazione file
ed e-mail dell'app in un solo progetto, a un prezzo mensile fisso, con i dati nell'UE (Norimberga). Il tuo agente può fare tutto questo.

### A cosa non serve

Lavoro su GPU ed esecuzione di modelli di AI, funzioni edge, caselle di posta e newsletter. Una richiesta può durare al massimo 125 secondi e
un caricamento può pesare al massimo 100 MB.

<!-- /box -->

Questa pagina ti porta alla tua prima app online. Ci sono due strade: la distribuisce il tuo agente, oppure esegui un solo comando. Entrambe
partono senza un account; alla fine ricevi un link che sposta il progetto nel tuo account.

## 1. Collega il tuo agente

Il server MCP locale fa parte del comando `figala`, quindi installalo per primo (Node.js 22 o successivo):

```bash
npm i -g figala
```

Poi aggiungilo al tuo agente:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

Il server ospitato accede con OAuth nel browser. Non può vedere il tuo computer, quindi distribuisce repository e
template.

<!-- /tabs -->

Altri agenti e i plugin con le skill: [Collega il tuo agente](agents.md).

## 2. Chiedigli di distribuirla

Apri la cartella dell'app nel tuo agente e scrivi:

<!-- prompt -->

> Metti questa app su Figala.

<!-- /prompt -->

L'agente legge la cartella, scrive un `figala.toml` se l'app ne ha bisogno, e la distribuisce. Se all'app serve un database,
ne crea uno e passa all'app il suo indirizzo come variabile. La build parte subito, senza un account.

## 3. Rivendica il progetto

Alla fine l'agente ti dà un link di rivendicazione. Aprilo, accedi con GitHub, Google o e-mail, e il progetto è tuo.

1. **Apri il link.** Mostra cosa è stato distribuito: i servizi, il database, l'indirizzo.
2. **Accedi o registrati.** Il progetto passa alla tua organizzazione personale come progetto gratuito, su `<name>.figala.app`.
   Non serve una carta; il tuo dominio e un'app che non va mai in sospensione arrivano con Pro.
3. **Fatto.** Collega GitHub, e ogni push avvia un deployment.

Un'app distribuita prima dell'accesso ti aspetta per un'ora; un link di rivendicazione vale 15 minuti, e `figala claim` ne genera uno
nuovo. Maggiori dettagli: [Distribuisci prima di accedere](claim.md).

## 4. Lo stesso senza un agente

Dalla cartella dell'app, senza installare nulla:

```bash
npx figala deploy
```

La CLI impacchetta la cartella (senza `.git`, `node_modules`, `.env*` e ciò che esclude `.gitignore`), ne esegue la build, aspetta
che sia online e stampa l'indirizzo. Ogni comando ha un output `--json`; quando lo esegue un agente o in CI non fa mai
domande. Se serve l'accesso, esce con codice 3 e il link si trova nell'output.

## Limiti per il primo giorno

| Cosa | Limite | Cosa fare |
|---|---|---|
| Corpo della richiesta | 100 MB | Carica i file grandi direttamente nell'archiviazione file con un URL prefirmato. |
| Tempo di risposta | 125 s | La risposta deve iniziare entro questo tempo; il lavoro più lungo va in un job o in un worker. |
| Connessione persistente | 30 s | SSE e WebSocket inviano un heartbeat almeno con questa frequenza. |
| Cookie sotto `figala.app` | non isolati | Non impostare mai un cookie sul dominio padre; usa il tuo dominio per un'app sensibile. |
| Segreti | non nel file | Chiavi e password sono variabili (`figala env set`), mai in `figala.toml`. |

Tutti i limiti, con onestà: [Limiti](limits.md).

## Dove andare ora

<!-- next -->

- [Framework](frameworks/README.md): Next.js, Nuxt, React Router, Nitro e Astro, con la configurazione testata.
- [figala.toml](figala-toml.md): servizi, database e variabili in un solo file.
- [Domini personalizzati](domains.md): i record da impostare, per provider DNS, con il dominio radice (apex).

<!-- /next -->
