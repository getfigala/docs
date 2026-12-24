---
description: Migra aplicaciones de un servidor Coolify autoalojado a Figala: recursos como servicios, Docker Compose, variables de entorno, la base de datos Postgres, tareas programadas, el dominio y cuándo quedarse en Coolify.
nav: Desde Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Migrar desde Coolify

Coolify ejecuta tus aplicaciones en un servidor que mantienes tú. Al pasar a Figala, el servidor, sus actualizaciones, sus copias de seguridad y su monitorización dejan de ser
tarea tuya. Las aplicaciones en sí cambian poco: Figala construye el mismo Dockerfile, el mismo archivo Compose y los mismos proyectos de Railpack.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página la ha escrito Figala; lo que
dice sobre Coolify se consultó en la propia documentación de Coolify el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Escribe figala.toml

| En Coolify | En Figala |
|---|---|
| una aplicación desde Git, construida con Nixpacks o Railpack | un servicio; Railpack la detecta, casi siempre sin configuración |
| una aplicación con un Dockerfile | el mismo `Dockerfile` |
| un recurso de Docker Compose | `figala init --from docker-compose.yml` escribe el `figala.toml` ([Docker Compose](../docker-compose.md)) |
| una imagen ya creada | `type = "image"` con una etiqueta exacta |
| Ports Exposes | `port`, o escucha en `PORT` |
| Pre-deployment command | `predeploy`: se ejecuta en la imagen nueva antes del cambio; Coolify lo ejecuta en el contenedor antiguo |
| Post-deployment command | una [tarea puntual](../cli.md#figala-job) |
| Scheduled Tasks | un servicio con `type = "cron"`, `schedule` y `command`; la programación de Figala está en UTC, la de Coolify sigue la zona horaria del servidor |
| Persistent storage | `volume = { path = "/data", size = "1gb" }`, o [almacenamiento de archivos](../storage.md) |
| un recurso de Postgres | `[databases.db]` con `engine = "postgres"` |
| un servicio de un clic (n8n, Umami, …) | una de las [plantillas](https://figala.dev/templates), o su imagen |

Un ejemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. Un proyecto de Figala es una aplicación con sus servicios y una base de datos; crea un proyecto por cada aplicación del servidor.

## 2. Traslada las variables

En la página **Environment Variables** del recurso, cambia a la vista Developer: muestra todos los valores en formato `.env`. Cópialos en un
archivo `.env`. Un valor bloqueado no se puede volver a leer: recupéralo de donde salió o crea uno nuevo. Elimina la dirección de la base de datos, que en Figala
viene de la base de datos del propio proyecto. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente, es `set_env`. El código que lee `COOLIFY_URL`, `COOLIFY_FQDN` o una variable `SERVICE_FQDN_…` necesita un valor tuyo. Borra el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

Tienes el servidor, así que no hay que abrir nada. Por SSH, con el nombre del contenedor de la base de datos:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` ejecuta el `psql` de tu ordenador contra la base de datos de Figala a través de un túnel; no hay que abrir nada a
internet.

Después, compara el número de filas de tus tablas más importantes: `figala db query "select count(*) from users"`. Un archivo de copia de seguridad
creado por Coolify está en el formato personalizado de `pg_dump`; `pg_restore --no-owner --no-acl -f dump.sql <file>` lo convierte en SQL.

La copia es una instantánea: las filas que se escriban después en la base de datos antigua no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o copia una vez para probar y otra justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), indícalas antes en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

## 4. Comprueba y luego cambia el dominio

La aplicación funciona primero en `<project>.figala.app`. Cuando todo funcione ahí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se mueva el tráfico ([trasladar un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, elimina el registro `A` que apunta a tu servidor y configura el `CNAME` que muestra Figala. Para el dominio raíz, consulta
[el dominio raíz (apex)](../domains.md#the-apex-domain-examplecom).

Conserva la aplicación antigua unos días. Para volver atrás, apunta de nuevo el registro a la dirección antigua.

## Cuándo quedarse en Coolify

- **Muchas aplicaciones pequeñas en un servidor:** el servidor cuesta lo mismo sin importar cuántas aplicaciones ejecute. Para una agencia con diez sitios pequeños, Coolify es
  más barato; [Figala vs Coolify](https://figala.dev/compare/coolify) muestra las cifras.
- **Necesitas root**, puertos TCP o UDP directos, una GPU o software que requiere una máquina entera.
- **Te gusta administrar servidores**, y alguien se encarga cuando estás de vacaciones.

Lo que Figala hace en tu lugar: actualizaciones del sistema y de la base de datos, copias de seguridad con una prueba de restauración, certificados, monitorización, aislamiento
entre aplicaciones con gVisor y entrega de correo. Pro cuesta 12 € al mes sin IVA por proyecto.

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Migra esta aplicación de Coolify a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/coolify.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Consultadas el 24 de diciembre de 2026:

- [Variables de entorno](https://coolify.io/docs/applications/configuration/environment-variables)
- [Configuración general: build packs, antes y después del despliegue](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Copias de seguridad](https://coolify.io/docs/databases/backups)
- [Tareas programadas](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Dominios](https://coolify.io/docs/core/networking/domains)
