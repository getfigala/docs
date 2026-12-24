---
description: Mueve una aplicación de Fly.io a Figala: fly.toml como figala.toml, los secretos, Managed Postgres mediante fly mpg proxy, los volúmenes, las tareas programadas, el dominio y qué es diferente.
nav: Desde Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Migrar desde Fly.io

Una aplicación de Fly.io suele ser un Dockerfile y un `fly.toml`. Figala compila el mismo Dockerfile; `fly.toml` se convierte en `figala.toml`, y la
base de datos se mueve a través del propio proxy de Fly.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página está escrita por Figala; lo que
dice sobre Fly.io se leyó en la propia documentación de Fly.io el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Convierte fly.toml en figala.toml

Si el archivo no está en el repositorio, `fly config save -a <app>` lo escribe.

| En `fly.toml` | En `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; un archivo llamado `Dockerfile` en la raíz se encuentra sin esta opción |
| `[http_service] internal_port` | `port`, o bien omítelo y escucha en `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | un servicio para cada uno: el proceso web con `primary = true`, los demás con `type = "worker"` (plan Pro y superiores) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, Machines programadas | un servicio con `type = "cron"`, `schedule` (UTC) y `command` |
| Managed Postgres | `[databases.db]` con `engine = "postgres"` |
| `<app>.internal` | el nombre del servicio como nombre de host, dentro del proyecto |
| `primary_region`, `fly scale count` en más regiones | no disponible: una sola región, `replicas` para más instancias |

Un ejemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`.

## 2. Mueve las variables

Fly muestra el nombre de un secreto, nunca su valor. Tu aplicación en ejecución los tiene en su entorno:

```bash
fly ssh console -a <app> -C printenv > .env
```

Deja en el archivo solo tus propias variables: elimina `FLY_*`, `PATH`, `HOME` y similares, y también `DATABASE_URL`, que en Figala viene de la
base de datos del propio proyecto. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente es `set_env`. El código que lee `FLY_REGION`, `FLY_APP_NAME` o `PRIMARY_REGION` necesita un valor tuyo, o bien puedes quitar esa línea. Elimina el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

No se puede acceder a Managed Postgres de Fly desde internet, así que cópiala desde tu propio ordenador. En un terminal:

```bash
fly mpg proxy <cluster id>
```

Escucha en `localhost:16380`. En otro, con el usuario, la contraseña y el nombre de la base de datos del clúster:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` ejecuta el `psql` de tu ordenador contra la base de datos de Figala a través de un túnel; no hay que abrir nada a
internet.

Para el Fly Postgres anterior, no gestionado, es `fly proxy 5432 -a <database app>`.

Compara después el número de filas de tus tablas más importantes: `figala db query "select count(*) from users"`.

La copia es una instantánea: las filas que se escriban después en la base de datos antigua no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o haz una copia de prueba y otra justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), indícalas primero en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

## 4. Comprueba y después cambia el dominio

La aplicación se ejecuta primero en `<project>.figala.app`. Cuando todo funcione ahí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se mueva el tráfico ([mover un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, elimina los registros `A` y `AAAA` de Fly para ese nombre y configura el `CNAME` que muestra Figala. Para el dominio raíz, consulta
[el dominio raíz (apex)](../domains.md#the-apex-domain-examplecom).

Conserva la aplicación antigua unos días. Para volver atrás, apunta de nuevo el registro a la dirección antigua.

## Qué es diferente

- **Una sola región.** Si tu aplicación se ejecuta cerca de los usuarios en varios continentes, ese es el punto fuerte de Fly, y Figala no lo sustituye. Figala
  se ejecuta en Núremberg, Alemania, detrás del edge de Cloudflare.
- **Un precio fijo en lugar de pago por uso.** Pro cuesta 12 € al mes sin IVA por proyecto, con la base de datos incluida.
  [Figala frente a Fly.io](https://figala.dev/compare/fly) calcula tres cargas de trabajo línea por línea, también donde Fly.io es más barato.
- **Sin máquina virtual:** las aplicaciones se ejecutan como contenedores con gVisor. No hay `ssh` a la aplicación; las [tareas puntuales](../cli.md#figala-job) ejecutan un comando
  con la imagen y las variables de la versión en producción.
- **Solo HTTP, WebSocket y SSE** entran desde internet: un servicio TCP o UDP sin procesar no se puede mover.
- **La base de datos** tiene restauración a un momento concreto en Pro: cualquier segundo de los últimos 14 días.

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Mueve esta aplicación de Fly.io a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/fly-io.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Leídas el 24 de diciembre de 2026:

- [Referencia de fly.toml](https://docs.fly.io/reference/configuration)
- [Secretos](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: crear y conectar](https://docs.fly.io/postgres/create-and-connect)
- [Programación de tareas](https://docs.fly.io/blueprints/task-scheduling)
- [Dominios propios](https://docs.fly.io/networking/custom-domain)
