---
description: Distribuire (deploy) un'app FastAPI con PostgreSQL su server nell'UE: il figala.toml testato con uvicorn, migrazioni prima di ogni rilascio, connessioni asincrone, limiti e cosa fare in caso di errore.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# Distribuire FastAPI su Figala

Figala esegue la tua app FastAPI come server nell'UE, con un database PostgreSQL gestito, domini personalizzati ed e-mail. Questa
guida è stata verificata con FastAPI 0.168, uvicorn 0.58 e asyncpg 0.32 su Python 3.13 il 2026-12-24.

Il piano gratuito esegue un'app con il proprio PostgreSQL senza carta; l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla successiva. Pro costa 12 € al mese per progetto, IVA esclusa: nessuna sospensione, un dominio personalizzato, ripristino a qualsiasi secondo degli ultimi 14 giorni
([prezzi](https://figala.dev/pricing.md)).

## Distribuire (deploy)

- **Dalla tua cartella:** `npx figala deploy`. La CLI crea un pacchetto della cartella senza `.env*`, `.git` e i pacchetti installati, ne esegue la build e
  attende che l'app sia online. Senza un account la distribuisce comunque e mostra un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere l'app online su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy fastapi --repo my-app`.

Figala esegue la build con Railpack: un `requirements.txt`, un `pyproject.toml` con `uv.lock`, `poetry.lock` o `pdm.lock`, oppure un
`Pipfile` la rende un'app Python. La versione di Python viene da `.python-version` o `runtime.txt`, altrimenti è la 3.13.

## Configurazione

Questo `figala.toml` nella radice del repository è quello che abbiamo eseguito:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "uvicorn main:app --host 0.0.0.0 --port $PORT --forwarded-allow-ips '*'"
predeploy = "python migrate.py"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `main:app` indica il file e la variabile della tua app; per un package è ad esempio `app.main:app`.
- `--forwarded-allow-ips '*'` fa leggere a uvicorn lo schema originale, quindi i reindirizzamenti e `request.url` riportano `https`. Solo
  il proxy di Figala e i servizi del progetto stesso possono raggiungere l'app, quindi qui è sicuro considerarli attendibili.
- `predeploy` viene eseguito una volta per deployment con la nuova immagine, prima che il traffico venga spostato; se fallisce, la versione precedente continua
  a servire il traffico. Con Alembic è `alembic upgrade head`.

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora il traffico non viene spostato sulla nuova versione.
## FastAPI su Figala

- **Il database** viene creato con il primo deployment e `DATABASE_URL` è un normale indirizzo `postgresql://`. asyncpg lo accetta
  così com'è:

  ```python
  import os
  from contextlib import asynccontextmanager

  import asyncpg
  from fastapi import FastAPI


  @asynccontextmanager
  async def lifespan(app: FastAPI):
      app.state.pool = await asyncpg.create_pool(os.environ["DATABASE_URL"], min_size=1, max_size=5)
      yield
      await app.state.pool.close()


  app = FastAPI(lifespan=lifespan)


  @app.get("/health")
  async def health():
      await app.state.pool.fetchval("select 1")
      return {"ok": True}
  ```

- **SQLAlchemy** richiede il driver nell'indirizzo: sostituisci `postgresql://` con `postgresql+asyncpg://` (asincrono) o
  `postgresql+psycopg://` nelle tue impostazioni.
- **Più worker:** `--workers 2` avvia due processi; ognuno ha il proprio pool di connessioni e la propria memoria. Con il piano gratuito
  (512 MB) un worker è il punto di partenza giusto.
- **Lavoro in background:** un secondo servizio con un proprio `start` nello stesso `figala.toml`, oppure un servizio `cron`. Il piano gratuito ha spazio
  per un servizio web e un cron job; un worker permanente richiede Pro.
- **Ricerca vettoriale:** `extensions = ["pgvector"]` sotto `[databases.db]`.
- **WebSocket e server-sent events** funzionano; invia un heartbeat almeno ogni 30 secondi.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto. Per saperne di più: [Variabili e segreti](../variables.md).
- Una nuova variabile è un segreto (mascherato, mai più mostrato), a meno che il suo nome non abbia un prefisso pubblico.

## Quanto tempo richiede

La nostra app di prova è passata da `figala deploy` a un indirizzo online in 5 minuti e 47 secondi il 2026-12-24, con un archivio di build vuoto: la prima
build scarica e decomprime l'immagine di build e Python. Il secondo deployment della stessa app, con i pacchetti installati riutilizzati, ha richiesto 2 minuti e 3 secondi.

## In caso di errore

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: l'app è in ascolto su `127.0.0.1` invece che su `0.0.0.0`, il nome del modulo in `start` è sbagliato, oppure un pacchetto richiede una
  libreria di sistema che non è presente nell'immagine (in tal caso usa un `Dockerfile`).
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
- I numeri che ogni app deve rispettare (dimensione delle richieste, memoria di build, sandbox): [Limiti](../limits.md).
