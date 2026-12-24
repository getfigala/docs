---
description: Migra una aplicación de Heroku a Figala paso a paso: el Procfile como figala.toml, las variables de configuración, Heroku Postgres con comprobación del número de filas, las tareas de Scheduler, el dominio y las diferencias.
nav: Desde Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Migrar desde Heroku

Una aplicación de Heroku pasa a Figala tal como está: el mismo código, iniciado con los mismos comandos. El `Procfile` se convierte en `figala.toml`, las
variables de configuración se trasladan con dos comandos y Figala copia la base de datos Postgres.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes detenerte en cualquier momento. Esta página la ha escrito Figala; lo que
dice sobre Heroku se consultó en la propia documentación de Heroku el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Convierte el Procfile en figala.toml

| En Heroku | En Figala |
|---|---|
| `web:` en el `Procfile` | un servicio con `primary = true` y `start` |
| `worker:` y otros tipos de proceso | un servicio con `type = "worker"` (plan Pro y superiores) |
| `release:` | `predeploy` en el servicio web: se ejecuta una vez antes del cambio y, si falla, se mantiene la versión antigua |
| Heroku Scheduler | un servicio con `type = "cron"`, `schedule` (UTC) y `command` |
| Heroku Postgres | `[databases.db]` con `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"` si es la única base de datos, o un contenedor de Valkey junto a Postgres |
| Buildpacks | detectados por [Railpack](https://railpack.com) a partir del lockfile, o tu `Dockerfile` |
| `heroku-postbuild` en `package.json` | mueve el comando al script `build` |
| Tamaño del dyno | `size` del servicio; la memoria del plan se comparte entre los servicios del proyecto |

Este `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

se convierte en este `figala.toml` en la raíz del repositorio:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. Igual que en Heroku, la aplicación escucha en `PORT`; vincúlala a `0.0.0.0`.

## 2. Traslada las variables

```bash
heroku config -a <app> -s > .env
```

Elimina del archivo `DATABASE_URL`, `REDIS_URL` y las direcciones de los demás complementos: en Figala proceden de los recursos del propio
proyecto. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente se usa `set_env`. El código que lee `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` o `DYNO` necesita un valor que definas tú. Borra el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

Heroku Postgres acepta conexiones externas con SSL, excepto en Private Spaces y en los planes Shield. Obtén la dirección:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala copia la base de datos por ti y compara el número de filas de cada tabla en ambos lados. En el panel es la página
**Migración**; con la API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` es el del informe de compatibilidad ([cómo iniciar uno](../migrate.md#the-compatibility-report)). La cadena de conexión se
guarda cifrada y se elimina cuando termina la copia.

A mano, o desde un Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` ejecuta el `psql` de tu ordenador contra la base de datos de Figala a través de un túnel; no hay que abrir nada a
internet.

La copia es una instantánea: las filas que se escriban después en la base de datos antigua no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o copia una vez para probar y otra vez justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), decláralas antes en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

## 4. Comprueba y después cambia el dominio

La aplicación se ejecuta primero en `<project>.figala.app`. Cuando todo funcione ahí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se traslade el tráfico ([trasladar un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, sustituye el `CNAME` a `….herokudns.com` por el que muestra Figala. Heroku necesita un `ALIAS` o `ANAME` para un dominio
raíz; lo que necesita Figala se explica en [el dominio raíz (apex)](../domains.md#the-apex-domain-examplecom).

Conserva la aplicación antigua unos días. Para volver atrás, apunta el registro de nuevo a la dirección antigua.

## Qué es diferente

- **El precio es fijo por proyecto.** Pro cuesta 12 € al mes sin IVA para un máximo de 3 servicios en 1 GB de memoria, con la base de datos
  incluida en ella. [Figala frente a Heroku](https://figala.dev/compare/heroku) calcula tres cargas de trabajo línea por línea, también donde Heroku es más barato.
- **El plan gratuito** ejecuta un servicio web, una tarea cron y una base de datos Postgres sin tarjeta; la aplicación se suspende tras 15 minutos
  sin peticiones.
- **El disco:** el sistema de archivos de un dyno se descarta en cada reinicio. En Figala, un servicio puede tener un `volume` persistente, y hay
  [almacenamiento de archivos](../storage.md) para los archivos subidos.
- **El correo electrónico** forma parte de la plataforma: el [correo de la aplicación](../email.md) sustituye a un complemento de correo para los mensajes transaccionales.
- **Una sola región**, Núremberg, en Alemania. En Heroku eliges entre Estados Unidos y Europa.
- **No hay un marketplace de complementos.** Un servicio que usas mediante un complemento sigue funcionando con su propia dirección y clave.
- Heroku anunció en 2026 que los nuevos contratos de Enterprise Account solo están disponibles en casos limitados; para los clientes que pagan con
  tarjeta no anunció ningún cambio de precio.

## Dos meses de crédito

Con tu última factura de Heroku recibes dos meses de cuotas de Figala como crédito, una vez por organización: [cómo
enviarla](../migrate.md#migration-credit).

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Migra esta aplicación de Heroku a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/heroku.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Consultadas el 24 de diciembre de 2026:

- [Comandos de la CLI de Heroku](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Conectarse a Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Importar y exportar bases de datos de Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [El Procfile](https://devcenter.heroku.com/articles/procfile)
- [Fase de release](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dynos: sistema de archivos efímero](https://devcenter.heroku.com/articles/dynos)
- [Nombres de dominio propios](https://devcenter.heroku.com/articles/custom-domains)
- [Novedades sobre Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
