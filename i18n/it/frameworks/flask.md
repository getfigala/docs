---
description: Distribuire un'app Flask con PostgreSQL su server nell'UE: il figala.toml testato con gunicorn, un comando di migrazione prima di ogni release, gli header del proxy, i limiti e cosa fare quando qualcosa non riesce.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Distribuire Flask su Figala

Figala esegue la tua app Flask con gunicorn su server nell'UE, con un database PostgreSQL gestito, domini personalizzati ed
e-mail. Questa guida è stata verificata con Flask 3.1, gunicorn 27 e psycopg 3.3 su Python 3.13 il 2026-12-24.

Il piano gratuito esegue un'app con il proprio PostgreSQL senza carta; l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla successiva. Pro costa €12 al mese per progetto, IVA esclusa: nessuna sospensione, un dominio personalizzato, ripristino a qualsiasi secondo degli ultimi 14 giorni
([prezzi](https://figala.dev/pricing.md)).

## Distribuire

- **Dalla tua cartella:** `npx figala deploy`. La CLI crea un pacchetto della cartella senza `.env*`, `.git` e i pacchetti installati, ne esegue la build e
  attende che l'app sia online. Senza un account la distribuisce comunque e mostra un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere l'app online su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy flask --repo my-app`.

Figala esegue la build con Railpack: un `requirements.txt`, un `pyproject.toml` con `uv.lock`, `poetry.lock` o `pdm.lock`, oppure un
`Pipfile` la rende un'app Python. La versione di Python viene da `.python-version` o `runtime.txt`, altrimenti è la 3.13.

## Configurazione

Questo `figala.toml` nella radice del repository è quello che abbiamo eseguito:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "flask --app app migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `app:app` indica il file e la variabile della tua app; con una factory è `"app:create_app()"`.
- gunicorn deve essere presente nel tuo `requirements.txt`: `flask run` è il server di sviluppo.
- `predeploy` viene eseguito una volta per deployment con la nuova immagine, prima che il traffico venga spostato; se non riesce, la vecchia versione continua
  a servire le richieste. Qui è un comando dell'app stessa (`@app.cli.command("migrate")`); con Flask-Migrate è `flask db upgrade`.

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora il traffico non viene spostato sulla nuova versione.
## Flask su Figala

- **Il database** viene creato con il primo deployment e `DATABASE_URL` è un normale indirizzo `postgresql://`, che psycopg 3
  accetta così com'è. Con SQLAlchemy e psycopg 3 sostituisci `postgresql://` con `postgresql+psycopg://`.
- **HTTPS dietro il proxy:** Figala termina HTTPS sull'edge e inoltra lo schema originale. Per `url_for(..., _external=True)`
  e i reindirizzamenti sicuri, avvolgi l'app una sola volta:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **La chiave di sessione:** `SECRET_KEY = { generate = "secret" }` sotto `[services.web.env]` ne crea una al primo deployment e
  la mantiene in seguito.
- **Memoria:** ogni worker di gunicorn è un processo a sé. Due worker di una piccola app rientrano nei 512 MB del piano gratuito; aggiungi thread
  (`--threads 4`) prima di aggiungere worker.
- **Lavoro in background** (dal piano Pro): un secondo servizio con il proprio `start`, per esempio `celery -A app worker`, nello stesso
  `figala.toml`. Il broker è un container Valkey accanto a esso, raggiungibile all'indirizzo `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **I file caricati** non restano sul disco dell'app dopo un deployment: usa l'[archiviazione file](../storage.md) o un volume.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto. Per saperne di più: [Variabili e segreti](../variables.md).
- Una nuova variabile è un segreto (mascherato, mai più mostrato), a meno che il suo nome non abbia un prefisso pubblico.

## Quanto tempo richiede

La nostra app di prova è passata da `figala deploy` a un indirizzo online in 2 minuti e 27 secondi il 2026-12-24, in un progetto che aveva già eseguito la build di un'app Python
in precedenza. La primissima build di un progetto richiede da 4 a 6 minuti, perché scarica e decomprime l'immagine di build.

## Quando non riesce

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: gunicorn manca in `requirements.txt`, l'app è in ascolto su `127.0.0.1` invece che su `0.0.0.0`, oppure il nome del modulo
  in `start` è sbagliato.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
- I valori che ogni app deve rispettare (dimensione delle richieste, memoria di build, la sandbox): [Limiti](../limits.md).
