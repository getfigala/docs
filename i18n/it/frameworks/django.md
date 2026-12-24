---
description: Distribuire un'app Django con PostgreSQL su server nell'UE: il figala.toml testato con gunicorn, WhiteNoise e migrazioni, una chiave segreta generata, CSRF dietro il proxy, l'utente admin, i limiti e cosa fare quando il deployment fallisce.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Distribuire Django su Figala

Figala esegue la tua app Django con gunicorn su server nell'UE, con un database PostgreSQL gestito, domini personalizzati ed
e-mail. Questa guida è stata verificata con Django 6.1, gunicorn 27 e psycopg 3.3 su Python 3.13 il 2026-11-19.

Il piano gratuito esegue un'app con il proprio PostgreSQL senza carta; l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla successiva. Pro costa 12 € al mese per progetto, IVA esclusa: nessuna sospensione, un dominio personalizzato, ripristino a qualsiasi secondo degli ultimi 14 giorni
([prezzi](https://figala.dev/pricing.md)).

## Distribuire

- **Dalla tua cartella:** `npx figala deploy`. La CLI crea un pacchetto della cartella senza `.env*`, `.git` e i pacchetti installati, ne esegue la build e
  attende che l'app sia online. Senza un account la distribuisce comunque e mostra un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere l'app online su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy django --repo my-app`.

Figala esegue la build con Railpack: un `requirements.txt`, un `pyproject.toml` con `uv.lock`, `poetry.lock` o `pdm.lock`, oppure un
`Pipfile` la rende un'app Python. La versione di Python viene da `.python-version` o `runtime.txt`, altrimenti è la 3.13.

## Configurazione

Questo `figala.toml` nella radice del repository è quello usato dal template (il cui `predeploy` riprova anche due volte, perché un database
creato un minuto fa può ancora riavviarsi):

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
build = "python manage.py collectstatic --noinput"
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "python manage.py migrate --noinput"
health = "/health/"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
DJANGO_SECRET_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

- `config.wsgi` è il package che contiene il tuo `wsgi.py`.
- `predeploy` viene eseguito una volta per deployment con la nuova immagine, prima del passaggio del traffico; se una migrazione fallisce, la vecchia versione
  continua a servire le richieste.
- La chiave segreta generata viene creata al primo deployment e in seguito resta la stessa.

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora il traffico non passa alla nuova versione.
## Django su Figala

- **Le impostazioni che contano** dietro il proxy di Figala:

  ```python
  import os

  SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "")
  DEBUG = os.environ.get("DJANGO_DEBUG") == "1"
  ALLOWED_HOSTS = ["*"]  # Figala routes only your project's addresses to the app; list your domains if you like
  PUBLIC_URL = os.environ.get("FIGALA_PUBLIC_URL", "")
  CSRF_TRUSTED_ORIGINS = [PUBLIC_URL] if PUBLIC_URL else []
  SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
  SESSION_COOKIE_SECURE = CSRF_COOKIE_SECURE = not DEBUG
  ```

  Con un dominio personalizzato, aggiungilo a `CSRF_TRUSTED_ORIGINS`, altrimenti il modulo di accesso dell'admin risponde 403.
- **Il database:** `DATABASE_URL` è un normale indirizzo `postgresql://`; `dj-database-url` o poche righe con `urllib.parse` lo trasformano
  nella voce `DATABASES`.
- **File statici:** WhiteNoise li serve dall'app (`whitenoise.middleware.WhiteNoiseMiddleware` subito dopo
  `SecurityMiddleware`); `collectstatic` viene eseguito nella build.
- **L'utente admin:** `figala run -- python manage.py createsuperuser` esegue il comando sulla tua macchina con le variabili del
  servizio e raggiunge il database attraverso un tunnel.
- **I file multimediali caricati** non restano sul disco dell'app dopo un deployment: usa l'[archiviazione file](../storage.md) con
  `django-storages`, oppure un volume.
- **Celery** (a partire dal piano Pro): un secondo servizio con `start = "celery -A config worker"` nello stesso `figala.toml`; il broker è un
  container Valkey accanto ad esso, come nella [guida a Flask](flask.md#flask-on-figala).

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto. Ulteriori informazioni: [Variabili e segreti](../variables.md).
- Una nuova variabile è un segreto (mascherato, mai più mostrato), a meno che il suo nome non abbia un prefisso pubblico.

## Quanto tempo richiede

Il template è andato online da una cartella in meno di 5 minuti con una build a freddo (da 229 a 287 secondi, 2026-11-19); le build successive riutilizzano la
cache.

## Quando fallisce

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: il nome del package in `start` è sbagliato, `collectstatic` fallisce perché un'impostazione richiede una variabile di cui la build non
  dispone (assegnale un valore predefinito), oppure il percorso del controllo di salute non ha la barra finale e risponde con un reindirizzamento.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
- I valori che ogni app deve rispettare (dimensione delle richieste, memoria di build, la sandbox): [Limiti](../limits.md).
