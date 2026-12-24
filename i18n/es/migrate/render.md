---
description: Mueve una aplicación de Render a Figala: render.yaml como figala.toml, variables de entorno, Render Postgres con comprobación del número de filas, tareas cron, discos, el dominio y qué es diferente.
nav: Desde Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Migrar desde Render

Render y Figala describen una aplicación de la misma forma: servicios web, workers, tareas cron y una base de datos Postgres, con un comando de build, un
comando de inicio y un comando previo al despliegue. La mayor parte de `render.yaml` se traslada línea por línea.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página la ha escrito Figala; lo que
dice sobre Render se leyó en la propia documentación de Render el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Convierte render.yaml en figala.toml

| En `render.yaml` | En `figala.toml` |
|---|---|
| `type: web` | un servicio con `primary = true` |
| `type: worker` | `type = "worker"` (plan Pro o superior) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) y `command` |
| `type: pserv` (servicio privado) | `type = "worker"` con un `port`: los demás servicios llegan a él, internet no |
| sitio estático | `type = "static"` |
| `buildCommand` | `build`, solo si el detectado no es correcto |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` con `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` con `engine = "postgres"` |
| `fromDatabase` | la referencia `${{db.DATABASE_URL}}` |
| `envVars` con `sync: false` | `figala env set KEY=value` |
| `autoscaling` | no disponible: `replicas` es un número fijo, de 0 a 10 |

Un ejemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. Render espera el puerto 10000 si no indicas otra cosa; Figala define `PORT`, así que lee esa variable en lugar de un número
fijo y escucha en `0.0.0.0`.

## 2. Traslada las variables

La documentación de Render describe cómo importar un archivo `.env`, pero ninguna exportación: copia los valores de la página **Environment** del servicio en un
archivo `.env`. No incluyas la dirección de la base de datos: en Figala procede de la propia base de datos del proyecto. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente es `set_env`. El código que lee `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` o `RENDER_GIT_COMMIT` necesita un valor propio que definas tú. Elimina el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

La **URL externa** está en la página Info de la base de datos. Render acepta conexiones externas de forma predeterminada y las rechaza sin SSL, así que mantén
`sslmode=require` al final; si restringiste las direcciones, permite la copia mientras dure.

Figala copia la base de datos por ti y compara el número de filas de cada tabla en ambos lados. En el panel es la
página **Migración**; con la API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` es el del informe de compatibilidad ([cómo iniciar uno](../migrate.md#the-compatibility-report)). La cadena de conexión se
guarda cifrada y se elimina cuando termina la copia.

A mano:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` ejecuta el `psql` de tu ordenador contra la base de datos de Figala a través de un túnel; no hay que abrir nada a
internet.

La copia es una instantánea: las filas que se escriban en la base de datos antigua después de ella no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o copia una vez para probar y otra vez justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), decláralas primero en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

Una base de datos gratuita de Render Postgres caduca 30 días después de su creación: cópiala antes. La base de datos gratuita de Figala no tiene una fecha
así.

## 4. Comprueba y después cambia el dominio

La aplicación funciona primero en `<project>.figala.app`. Cuando todo funcione allí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se mueva el tráfico ([mover un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, sustituye el `CNAME` a `….onrender.com` por el que muestra Figala. Para un dominio raíz, elimina el registro `A`
`216.24.57.1` y sigue [el dominio raíz (apex)](../domains.md#the-apex-domain-examplecom).

Conserva la aplicación antigua unos días. Para volver atrás, apunta de nuevo el registro a la dirección antigua.

## Qué es diferente

- **El precio es por proyecto, no por servicio.** Pro cuesta 12 € al mes sin IVA para un máximo de 3 servicios en 1 GB de memoria, con
  la base de datos incluida en ella. En Render, las instancias, la base de datos y el tráfico que supera lo incluido en el plan son conceptos separados.
  [Figala frente a Render](https://figala.dev/compare/render) calcula tres cargas de trabajo línea por línea, también donde Render es más barato.
- **El tráfico no se factura.** El espacio de trabajo Hobby de Render incluye 5 GB, y el tráfico adicional cuesta 0.15 $ por GB.
- **El plan gratuito** ejecuta un servicio web, una tarea cron y una base de datos Postgres sin tarjeta; la aplicación se suspende tras 15 minutos
  sin peticiones, como un servicio web gratuito de Render.
- **Sin escalado automático** y **una sola región**: Núremberg, en Alemania. Render también tiene regiones en EE. UU. y en Asia.
- **El correo** forma parte de la plataforma: [correo de la aplicación](../email.md) por SMTP, en puertos que están abiertos.

## Dos meses de crédito

Con tu última factura de Render recibes dos meses de cuotas de Figala como crédito, una vez por organización: [cómo
enviarla](../migrate.md#migration-credit).

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Mueve esta aplicación de Render a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/render.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Leídas el 24 de diciembre de 2026:

- [Especificación de Blueprint](https://render.com/docs/blueprint-spec)
- [Variables de entorno](https://render.com/docs/configure-environment-variables)
- [Conectarse a Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Copias de seguridad de Render Postgres](https://render.com/docs/postgresql-backups)
- [Servicios web: el puerto](https://render.com/docs/web-services)
- [Instancias gratuitas](https://render.com/docs/free)
- [Dominios propios](https://render.com/docs/custom-domains)
- [Nuevos planes de espacio de trabajo](https://render.com/blog/better-pricing-for-fast-growing-teams)
