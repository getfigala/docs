---
description: Che cosa inviano la CLI di Figala e i server MCP, e che cosa non inviano. Nessuna telemetria, nessun id di installazione, nessuna segnalazione di arresto anomalo; gli header esatti, che cosa lascia la tua cartella durante un deployment e per quanto tempo viene conservato.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Che cosa invia la CLI

La CLI di Figala non ha telemetria. Non invia eventi di utilizzo, id di installazione né segnalazioni di arresto anomalo, e non controlla se ci sono aggiornamenti. Non c'è
nulla da disattivare.

Si connette a `api.figala.dev` solo quando un comando ha bisogno della piattaforma: `figala help` e `figala --version` non aprono alcuna connessione
(misurato con la versione 0.3.0 il 2026-12-24). Si connette altrove in due casi: un deployment da una cartella carica il pacchetto
all'indirizzo fornito dall'API, mentre `figala db connect`, `figala db shell` e `figala run` aprono un tunnel verso il tuo database.

## Con ogni richiesta

- Un header `User-Agent`: la versione della CLI, il sistema operativo e la versione di Node.js, per esempio `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Il tuo token, se hai effettuato l'accesso, e l'organizzazione in cui lavori.

Il log delle connessioni (indirizzo IP, percorso, ora) viene conservato per 30 giorni, per la sicurezza e la risoluzione dei problemi.

## Con un deployment da una cartella

- I file della cartella, tranne quelli esclusi da `.gitignore` e `.figalaignore`. `.git`, `node_modules`, `.figala` e ogni file `.env*`
  restano sempre sul tuo computer.
- Senza un account ([deploy prima dell'accesso](claim.md)), anche la versione della CLI e il nome dell'agente che la esegue, se l'agente lo
  indica in una variabile d'ambiente (`claude-code`, `codex`, `cursor`), altrimenti `figala-cli`. Insieme al tuo indirizzo IP servono ad applicare il
  limite giornaliero e vengono eliminati dopo 30 giorni.

## I server MCP

- **Locale** (`figala mcp`): è la CLI, quindi vale tutto quanto scritto sopra. Non invia la tua conversazione né i tuoi prompt; una chiamata a uno strumento
  invia solo i propri parametri.
- **Ospitato** (`mcp.figala.dev`): riceve le chiamate agli strumenti effettuate dal tuo agente, con i relativi parametri, e il nome del client che
  hai autorizzato. Non può vedere il tuo computer né la conversazione.

Le modifiche apportate da una persona o da un agente restano per un anno nel log di audit della tua organizzazione: quale persona o token, che cosa, quando e da quale
indirizzo IP.

## Sul tuo computer

- `.figala/` nel progetto: a quale progetto appartiene la cartella. Prima dell'accesso, anche il token dell'app temporanea.
- Il token di accesso nel portachiavi del sistema; in assenza di un portachiavi, in un file che solo tu puoi leggere.

Il codice sorgente della CLI e del server MCP locale è pubblico: [github.com/getfigala/cli](https://github.com/getfigala/cli). L'elenco completo
dei dati che trattiamo è nell'[informativa sulla privacy](https://figala.dev/legal/privacy).
