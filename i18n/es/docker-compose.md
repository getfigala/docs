---
description: Convierte un docker-compose.yml en un figala.toml y despliégalo: contenedores como servicios, Postgres, MariaDB o Redis como base de datos gestionada, contraseñas como referencias y una lista de lo que no tiene equivalente.
nav: Desplegar desde Docker Compose
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Desplegar desde un archivo de Docker Compose

Figala lee tu `docker-compose.yml` y escribe el [`figala.toml`](/docs/figala-toml) correspondiente. Tú revisas el archivo
y después lo despliegas. La conversión no crea nada y no necesita ninguna cuenta.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

La respuesta contiene el archivo en `data.toml`, lo que hay que saber sobre él en `data.notes` y las variables que tienes que definir
tú en `data.set_after`. Para escribir el archivo en un solo paso:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

Con la CLI (0.3.0 o posterior), lo mismo se hace con `figala init` en la carpeta del archivo de Compose, o con
`figala init --from docker-compose.prod.yml` para otro archivo. Un agente conectado al servidor MCP llama a
`validate_config` con el texto del archivo en `compose`.

## Qué se convierte en qué

| En Compose | En Figala |
|---|---|
| un servicio con `ports` | un servicio público con su propia dirección HTTPS |
| un servicio sin `ports` | un worker, accesible solo dentro del proyecto con su propio nombre |
| `build` | el mismo Dockerfile, con el build en Figala |
| `image` | la misma imagen; la nota avisa si falta la etiqueta o si es `latest` |
| el contenedor `postgres`, `mariadb` o `mysql` | la [base de datos](/docs/databases) gestionada del proyecto, con copias de seguridad |
| `redis` o `valkey` junto a ella | un contenedor dentro del proyecto; la base de datos gestionada si no hay otra |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` y similares | referencias a la base de datos gestionada: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` y cadenas aleatorias similares | un secreto generado, compartido por los servicios que lo compartían |
| otras contraseñas y claves de API | se omiten y se enumeran: las defines con `figala env set` |
| `http://localhost:8000` para un puerto publicado | la dirección pública de ese servicio: `${{web.PUBLIC_URL}}` |
| un volumen con nombre, o una carpeta montada desde el host | un volumen; el contenido no se copia |
| un servicio de migración de una sola ejecución con la misma imagen | `predeploy`: se ejecuta una vez antes de cada versión nueva |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | se omiten: la plataforma hace ese trabajo |

Ninguna contraseña del archivo de Compose llega a `figala.toml` ni a la respuesta.

## Un ejemplo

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

se convierte en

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

`STRIPE_API_KEY` está en `set_after`, y el proxy figura en las notas como omitido.

## Despliégalo

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` aplica `figala.toml`: crea los servicios y la base de datos, inicia los servicios que se ejecutan a partir de una
imagen y después hace el build del principal. Cualquier otro servicio cuyo build se haga a partir de la carpeta se despliega con `--service`. Una
variable surte efecto con el siguiente despliegue.

Este proyecto necesita el plan Pro: el plan gratuito tiene un servicio web y un servicio cron por proyecto, y Pro tiene espacio
para tres servicios además de la base de datos.

## Qué no se traslada

- **Los datos.** Carga la base de datos Postgres antigua como se explica en [Migrar desde otra plataforma](/docs/migrate), o con `pg_restore`
  a través de `figala db connect`. El contenido de los volúmenes no se copia.
- **Archivos individuales montados desde el host** (`./nginx.conf:/etc/nginx/nginx.conf`): inclúyelos en la imagen con `COPY`.
- **El socket de Docker, la red del host, los contenedores privilegiados, los puertos UDP.** Las aplicaciones se ejecutan aisladas unas de otras en gVisor;
  un contenedor que gestiona otros contenedores no funciona.
- **`profiles`, `include` y `extends`**: los servicios asociados a un perfil se omiten y los archivos incluidos no se leen. Combínalos
  antes con `docker compose config`.
- **Más de un volumen por servicio**: se conserva el primero y la nota indica los demás.

El archivo de Compose puede tener como máximo 64 KiB y como máximo 30 servicios.
