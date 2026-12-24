---
description: Mueve una aplicación de Koyeb a Figala: servicios y puertos en figala.toml, variables de entorno, la base de datos Postgres, el dominio y qué cambió en Koyeb en 2026.
nav: Desde Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Migrar desde Koyeb

Koyeb se unió a Mistral AI en febrero de 2026 y anunció que su plan Starter desaparece para los usuarios nuevos, mientras que las organizaciones existentes conservan
lo que tienen. Si quieres mover una aplicación web y su base de datos Postgres, este es el camino a Figala.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página la ha escrito Figala; lo que
dice sobre Koyeb se leyó en la propia documentación de Koyeb el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Escribe figala.toml

Koyeb guarda la configuración de un servicio en su panel, no en un archivo, así que anótala una vez:

| En Koyeb | En `figala.toml` |
|---|---|
| un Web Service | un servicio con `primary = true` |
| un Worker | `type = "worker"` (plan Pro y superiores) |
| Build command, Run command | `build`, `start`; omítelos cuando el detectado sea correcto |
| `web:` en un `Procfile` | `start` |
| el puerto expuesto | `port`, o escucha en `PORT` |
| comprobación de estado HTTP | `health` |
| un Volume | `volume = { path = "/data", size = "1gb" }` |
| un Database Service | `[databases.db]` con `engine = "postgres"` |
| un Secret | `figala env set KEY=value` |
| Autoscaling, más regiones | no disponible: `replicas` es un número fijo, en una sola región |
| instancias con GPU | no disponible |

Un ejemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. La documentación de Koyeb no describe ningún comando previo al despliegue ni cron; en Figala son `predeploy` y un servicio con
`type = "cron"`.

## 2. Mueve las variables

En los Settings del servicio, en **Environment variables and files**, abre **Bulk Edit**: muestra las variables como líneas `NAME=VALUE`. Cópialas
en un archivo `.env`. Si un valor procede de un secreto de Koyeb, `koyeb secrets reveal <name>` lo muestra. Omite la dirección de la base de
datos, que en Figala procede de la propia base de datos del proyecto. Después:

```bash
figala env push .env
```

Todos los valores se guardan como secretos; con un agente es `set_env`. El código que lee `KOYEB_PUBLIC_DOMAIN` o `KOYEB_APP_NAME` necesita un valor que definas tú. Borra el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

La cadena de conexión está en la pestaña **Connection Details** del Database Service; el icono del ojo muestra la contraseña. Conserva `sslmode=require` al final.

Figala copia la base de datos por ti y compara el número de filas de cada tabla en ambos lados. En el panel es la
página **Migration**; con la API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` es el del informe de compatibilidad ([cómo iniciar uno](../migrate.md#the-compatibility-report)). La cadena de conexión se
guarda cifrada y se elimina cuando termina la copia.

A mano:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` ejecuta el `psql` de tu ordenador contra la base de datos de Figala a través de un túnel; no hay que abrir nada a
internet.

La copia es una instantánea: las filas que se escriban después en la base de datos antigua no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o copia una vez para probar y otra justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), indícalas antes en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

## 4. Comprueba y después cambia el dominio

La aplicación se ejecuta primero en `<project>.figala.app`. Cuando todo funcione ahí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se mueva el tráfico ([mover un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, sustituye el `CNAME` a `….cname.koyeb.app` por el que muestra Figala.

Conserva la aplicación antigua unos días. Para volver atrás, apunta de nuevo el registro a la dirección antigua.

## Qué es diferente

- **Un precio fijo por proyecto.** Pro cuesta 12 € al mes sin IVA para un máximo de 3 servicios en 1 GB de memoria, con la base de datos incluida
  ([precios](https://figala.dev/pricing.md)).
- **El plan gratuito** ejecuta un servicio web, una tarea cron y una base de datos Postgres sin tarjeta, también para uso comercial; la aplicación se suspende tras 15
  minutos sin peticiones.
- **Una sola región**, Núremberg, en Alemania, y sin GPU. Para servir modelos de IA, Koyeb sigue siendo la opción más adecuada.
- **El correo** forma parte de la plataforma: [correo de la aplicación](../email.md) por SMTP.

## Dos meses de crédito

Con tu última factura de Koyeb recibes como crédito dos meses de cuotas de Figala, una vez por organización: [cómo
enviarla](../migrate.md#migration-credit).

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Mueve esta aplicación de Koyeb a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/koyeb.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Leídas el 24 de diciembre de 2026:

- [Koyeb se une a Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Variables de entorno](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build desde Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Bases de datos](https://www.koyeb.com/docs/databases)
- [Referencia de la CLI de Koyeb](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Dominios](https://www.koyeb.com/docs/run-and-scale/domains)
