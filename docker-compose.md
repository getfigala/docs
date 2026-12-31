---
description: Turn a docker-compose.yml into a figala.toml and deploy it: containers as services, Postgres, MariaDB or Redis as the managed database, passwords as references, and a list of what has no equivalent.
updated: 2026-12-23
nav: Deploy from Docker Compose
---

# Deploy from a Docker Compose file

Figala reads your `docker-compose.yml` and writes the matching [`figala.toml`](/docs/figala-toml). You check the file,
then deploy it. The conversion creates nothing and needs no account.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

The answer has the file in `data.toml`, what to know about it in `data.notes`, and the variables that you have to set
yourself in `data.set_after`. To write the file in one step:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

With the CLI (0.3.0 or newer) the same is `figala init` in the folder of the Compose file, or
`figala init --from docker-compose.prod.yml` for another file. An agent connected to the MCP server calls
`validate_config` with the text of the file in `compose`.

## What becomes what

| In Compose | On Figala |
|---|---|
| a service with `ports` | a public service with its own HTTPS address |
| a service without `ports` | a worker, reachable only inside the project under its own name |
| `build` | the same Dockerfile, built on Figala |
| `image` | the same image; the note warns if the tag is missing or `latest` |
| the `postgres`, `mariadb` or `mysql` container | the project's managed [database](/docs/databases), with backups |
| `redis` or `valkey` next to it | a container inside the project; the managed database if there is no other |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` and the like | references to the managed database: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` and similar random strings | a generated secret, shared by the services that shared it |
| other passwords and API keys | left out and listed: you set them with `figala env set` |
| `http://localhost:8000` for a published port | the public address of that service: `${{web.PUBLIC_URL}}` |
| a named volume, or a folder mounted from the host | a volume; the content is not copied |
| a one-shot migration service with the same image | `predeploy`: it runs once before each new version |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | left out: the platform does that work |

No password from the Compose file gets into `figala.toml` or into the answer.

## An example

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

becomes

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

`STRIPE_API_KEY` is in `set_after`, and the proxy is in the notes as left out.

## Deploy it

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala redeploy --service web
```

`figala deploy` applies `figala.toml`: it creates the services and the database, starts the services that run from an
image, and builds and deploys every service that is built from the folder: here `web` and `worker`, from one upload.
Services with the same code and build settings share one image. With `--service` it deploys only that one. A variable takes
effect with the next deployment, so the last line starts `web` again with its key.

This project needs the Pro plan: the free plan has one web service and one cron service per project, and Pro has room
for three services next to the database.

## What does not come over

- **The data.** Load the old Postgres database as in [Migrate from another platform](/docs/migrate), or with `pg_restore`
  through `figala db connect`. The content of volumes is not copied.
- **Single files mounted from the host** (`./nginx.conf:/etc/nginx/nginx.conf`): put them into the image with `COPY`.
- **The Docker socket, host networking, privileged containers, UDP ports.** Apps run isolated from each other in gVisor;
  a container that manages other containers does not work.
- **`profiles`, `include` and `extends`**: services behind a profile are left out, included files are not read. Merge
  them first with `docker compose config`.
- **More than one volume per service**: the first is kept, the note names the others.

The Compose file can be at most 64 KiB, with at most 30 services.
