---
description: Distribuisci un servizio web Go con PostgreSQL su server nell'UE: nessun Dockerfile necessario, il figala.toml testato, le migrazioni con lo stesso binario, i limiti e cosa fare quando fallisce.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Distribuire un'app Go su Figala

Figala compila il tuo modulo Go in un unico binario statico e lo esegue su server nell'UE, con un database PostgreSQL gestito,
domini personalizzati ed e-mail. Questa guida è stata verificata con Go 1.27, `net/http` e pgx 5.13 il 2026-12-24. Le app Gin, Echo, Chi e
Fiber si avviano allo stesso modo.

Il piano gratuito esegue un'app con il proprio PostgreSQL senza carta; l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla successiva. Pro costa 12 € al mese per progetto, IVA esclusa: nessuna sospensione, un dominio personalizzato, ripristino a qualsiasi secondo degli ultimi 14 giorni
([prezzi](https://figala.dev/pricing.md)).

## Deploy

- **Dalla tua cartella:** `npx figala deploy`. La CLI crea un pacchetto della cartella senza `.env*`, `.git` e i pacchetti installati, ne esegue la build e
  attende che l'app sia online. Senza un account la distribuisce comunque e mostra un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere l'app online su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy go --repo my-app`.

Figala esegue la build con Railpack: un `go.mod` nella radice la rende un'app Go, e la sua riga `go` determina la versione. Il binario si
chiama `out` e si trova nella directory di lavoro. Se hai più comandi sotto `cmd/`, indica quello da compilare:
`figala env set RAILPACK_GO_BIN=server --build`.

## Configurazione

Questo `figala.toml` nella radice del repository è quello che abbiamo eseguito:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "./out"
predeploy = "./out migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` viene eseguito una volta per deployment con la nuova immagine, prima che il traffico venga spostato; se fallisce, la vecchia versione continua
  a servire le richieste. La toolchain Go non è presente nell'immagine finale, quindi la migrazione è una modalità del tuo stesso binario, non `go run`.

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora il traffico non viene spostato sulla nuova versione.
## Go su Figala

- **La porta e il database** provengono dall'ambiente:

  ```go
  package main

  import (
  	"context"
  	"log"
  	"net/http"
  	"os"

  	"github.com/jackc/pgx/v5/pgxpool"
  )

  func main() {
  	ctx := context.Background()
  	pool, err := pgxpool.New(ctx, os.Getenv("DATABASE_URL"))
  	if err != nil {
  		log.Fatal(err)
  	}
  	if len(os.Args) > 1 && os.Args[1] == "migrate" {
  		if _, err := pool.Exec(ctx, "create table if not exists visits (id serial primary key)"); err != nil {
  			log.Fatal(err)
  		}
  		return
  	}
  	http.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
  		if err := pool.Ping(r.Context()); err != nil {
  			http.Error(w, "database error", http.StatusServiceUnavailable)
  		}
  	})
  	log.Fatal(http.ListenAndServe(":"+os.Getenv("PORT"), nil))
  }
  ```

- **Gli strumenti di migrazione** come goose o golang-migrate funzionano come libreria in quella modalità, con i file SQL incorporati
  (`//go:embed`).
- **I file accanto al binario** (template, file statici) vengono letti dalla directory di lavoro; con `embed` il problema non si pone.
- **Lavoro in background:** un secondo servizio con `start = "./out worker"` nello stesso `figala.toml` (a partire dal piano Pro), oppure un servizio
  `cron`.
- **WebSocket e server-sent events** funzionano; invia un heartbeat almeno ogni 30 secondi.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto. Ulteriori informazioni: [Variabili e segreti](../variables.md).
- Una nuova variabile è un segreto (mascherato, mai più mostrato) a meno che il suo nome non abbia un prefisso pubblico.

## Quanto tempo richiede

La nostra app di prova è passata da `figala deploy` a un indirizzo online in 4 minuti e 9 secondi il 2026-12-24, nella prima build Go del progetto.
Le build successive riutilizzano i pacchetti installati.

## Quando fallisce

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su una porta fissa invece che su `PORT`, `go.sum` non è incluso nel commit, oppure il package main non si trova nella radice
  o sotto `cmd/`.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
- I valori che ogni app deve rispettare (dimensione delle richieste, memoria di build, la sandbox): [Limiti](../limits.md).
