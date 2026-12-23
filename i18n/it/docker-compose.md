---
description: Trasforma un docker-compose.yml in un figala.toml e distribuiscilo: container come servizi, Postgres, MariaDB o Redis come database gestito, password come riferimenti e un elenco di ciò che non ha equivalente.
nav: Distribuire da Docker Compose
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Distribuire da un file Docker Compose

Figala legge il tuo `docker-compose.yml` e scrive il [`figala.toml`](/docs/figala-toml) corrispondente. Tu controlli il file,
poi lo distribuisci. La conversione non crea nulla e non richiede un account.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

La risposta contiene il file in `data.toml`, ciò che c'è da sapere sul file in `data.notes` e le variabili che devi impostare
tu stesso in `data.set_after`. Per scrivere il file in un solo passaggio:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

Con la CLI (0.3.0 o più recente) l'equivalente è `figala init` nella cartella del file Compose, oppure
`figala init --from docker-compose.prod.yml` per un altro file. Un agente collegato al server MCP chiama
`validate_config` con il testo del file in `compose`.

## Che cosa diventa cosa

| In Compose | Su Figala |
|---|---|
| un servizio con `ports` | un servizio pubblico con il proprio indirizzo HTTPS |
| un servizio senza `ports` | un worker, raggiungibile solo all'interno del progetto con il proprio nome |
| `build` | lo stesso Dockerfile, con la build eseguita su Figala |
| `image` | la stessa immagine; la nota avvisa se il tag manca o è `latest` |
| il container `postgres`, `mariadb` o `mysql` | il [database](/docs/databases) gestito del progetto, con backup |
| `redis` o `valkey` accanto a esso | un container all'interno del progetto; il database gestito se non ce n'è un altro |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` e simili | riferimenti al database gestito: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` e stringhe casuali simili | un segreto generato, condiviso dai servizi che lo condividevano |
| altre password e chiavi API | omesse ed elencate: le imposti con `figala env set` |
| `http://localhost:8000` per una porta pubblicata | l'indirizzo pubblico di quel servizio: `${{web.PUBLIC_URL}}` |
| un volume con nome o una cartella montata dall'host | un volume; il contenuto non viene copiato |
| un servizio di migrazione a esecuzione singola con la stessa immagine | `predeploy`: viene eseguito una volta prima di ogni nuova versione |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | omessi: quel lavoro lo svolge la piattaforma |

Nessuna password del file Compose finisce in `figala.toml` o nella risposta.

## Un esempio

```yaml docker-compose.yml
services:
  web:
    build: .
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
      STRIPE_API_KEY: ${STRIPE_API_KEY}
      SITE_URL: http://localhost:8000
  worker:
    build: .
    command: celery -A app worker
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
  db:
    image: postgres:17
  cache:
    image: redis:8
  proxy:
    image: traefik:v3.6
```

diventa

```toml figala.toml
project = "my-app"

[services.web]
type = "web"
primary = true
dockerfile = "Dockerfile"
port = 8000

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = { generate = "secret" }
SITE_URL = "${{web.PUBLIC_URL}}"

[services.worker]
type = "worker"
dockerfile = "Dockerfile"
start = "celery -A app worker"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = "${{web.SECRET_KEY}}"

[services.cache]
type = "worker"
image = "docker.io/library/redis:8"
port = 6379
size = "256mb"

[databases.db]
engine = "postgres"
version = "17"
```

`STRIPE_API_KEY` è in `set_after` e il proxy è indicato nelle note come omesso.

## Distribuirlo

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` applica `figala.toml`: crea i servizi e il database, avvia i servizi che vengono eseguiti da
un'immagine, poi esegue la build di quello principale. Ogni altro servizio la cui build parte dalla cartella si distribuisce con `--service`. Una
variabile ha effetto dal deployment successivo.

Questo progetto richiede il piano Pro: il piano gratuito prevede un servizio web e un servizio cron per progetto, mentre Pro ha spazio
per tre servizi oltre al database.

## Che cosa non viene trasferito

- **I dati.** Carica il vecchio database Postgres come descritto in [Migrare da un'altra piattaforma](/docs/migrate), oppure con `pg_restore`
  tramite `figala db connect`. Il contenuto dei volumi non viene copiato.
- **Singoli file montati dall'host** (`./nginx.conf:/etc/nginx/nginx.conf`): inseriscili nell'immagine con `COPY`.
- **Il socket Docker, la rete dell'host, i container privilegiati, le porte UDP.** Le app vengono eseguite isolate l'una dall'altra in gVisor;
  un container che gestisce altri container non funziona.
- **`profiles`, `include` ed `extends`**: i servizi associati a un profilo vengono omessi, i file inclusi non vengono letti. Uniscili
  prima con `docker compose config`.
- **Più di un volume per servizio**: il primo viene mantenuto, la nota indica gli altri.

Il file Compose può avere una dimensione massima di 64 KiB e contenere al massimo 30 servizi.
