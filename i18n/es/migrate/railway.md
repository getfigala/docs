---
description: Traslada un proyecto de Railway a Figala: railway.json o railway.toml como figala.toml, variables, Postgres de Railway con comprobación del número de filas, volúmenes, cron, el dominio y qué cambia.
nav: Desde Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Migrar desde Railway

Un proyecto de Railway se traslada a Figala servicio por servicio: el mismo comando de inicio, la misma herramienta de build (ambos usan Railpack), una base de datos
Postgres y sus variables.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página la ha escrito Figala; lo que
dice sobre Railway se leyó en la propia documentación de Railway el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Escribe figala.toml

Railway lee `railway.json` y `railway.toml` hasta el 1 de enero de 2027; después solo cuenta su archivo más reciente, `.railway/railway.ts`. Si de todos modos tienes
que reescribir el archivo, en esto se convierte cada clave en Figala:

| En Railway | En `figala.toml` |
|---|---|
| un servicio del proyecto | `[services.<name>]`; el público lleva `primary = true` |
| `build.buildCommand` | `build`, solo si el detectado no es correcto |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | un servicio con `type = "cron"`, `schedule` (UTC) y `command` |
| `deploy.numReplicas` | `replicas` |
| un volumen | `volume = { path = "/data", size = "1gb" }` |
| el servicio Postgres | `[databases.db]` con `engine = "postgres"` |
| el servicio Redis | `engine = "valkey"` si es la única base de datos, o un contenedor de Valkey junto a Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: la misma sintaxis, con el nombre que le has dado a la base de datos |
| red privada (`<service>.railway.internal`) | `<service>` como nombre de host, dentro del proyecto |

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

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. Igual que en Railway, la aplicación escucha en `PORT`. Un worker necesita el plan Pro; el plan gratuito ejecuta un servicio
web y una tarea cron.

## 2. Traslada las variables

```bash
railway variable list --kv -s <service> > .env
```

Elimina del archivo `DATABASE_URL` y las demás direcciones de los servicios propios de Railway: en Figala proceden de los recursos
del propio proyecto. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente es `set_env`. El código que lee `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` o `RAILWAY_GIT_COMMIT_SHA` necesita un valor que definas tú. Borra el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

Las bases de datos de Railway son privadas de forma predeterminada. Para la copia, añade **Public Access** en los Settings del servicio Postgres, en Networking; la
dirección aparece entonces en la variable `DATABASE_PUBLIC_URL`. Railway factura el tráfico que sale de ella. Vuelve a desactivar el acceso después del
cambio.

Figala copia la base de datos por ti y compara el número de filas de cada tabla en ambos lados. En el panel es la página
**Migration**; con la API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` es el del informe de compatibilidad ([cómo iniciar uno](../migrate.md#the-compatibility-report)). La cadena de conexión se
guarda cifrada y se elimina cuando termina la copia.

A mano:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` ejecuta el `psql` de tu ordenador contra la base de datos de Figala a través de un túnel; no hay que abrir nada a
internet.

La copia es una instantánea: las filas que se escriban en la base de datos antigua después de hacerla no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o copia una vez para probar y otra justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), indícalas primero en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

## 4. Comprueba y luego cambia el dominio

La aplicación se ejecuta primero en `<project>.figala.app`. Cuando todo funcione ahí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se traslade el tráfico ([trasladar un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, sustituye el `CNAME` a Railway por el que muestra Figala y elimina el registro `TXT` de verificación propio de Railway
después del cambio.

Conserva la aplicación antigua unos días. Para volver atrás, apunta de nuevo el registro a la dirección antigua.

## Qué es diferente

- **Un precio fijo en lugar de pago por uso.** Railway factura la memoria, el procesador, el volumen y el tráfico según el uso. En Figala, Pro cuesta 12 € al mes
  sin IVA por proyecto, con la base de datos incluida, y no aumenta: al llegar al límite, la aplicación se ralentiza o se reinicia, y recibes un aviso al 80 %.
  [Figala frente a Railway](https://figala.dev/compare/railway) calcula tres cargas de trabajo línea por línea, también donde Railway es más barato.
- **La memoria tiene un tope.** Railway deja que un servicio crezca con la carga. En Figala, los servicios de un proyecto comparten la memoria del plan: 1 GB en Pro,
  4 GB en Business. A una aplicación con picos cortos y altos puede convenirle más la facturación por uso.
- **Una sola región**, Núremberg, en Alemania.
- **El correo** forma parte de la plataforma: [correo de la aplicación](../email.md) por SMTP.
- **Agentes:** Figala tiene un [servidor MCP alojado](../mcp.md) y una CLI con salida JSON; un agente puede desplegar antes de que nadie haya iniciado sesión, y tú
  [reclamas la aplicación](../claim.md) con un enlace.

## Dos meses de crédito

Con tu última factura de Railway recibes dos meses de cuotas de Figala como crédito, una vez por organización: [cómo
enviarla](../migrate.md#migration-credit).

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Traslada esta aplicación de Railway a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/railway.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Sources

Leídas el 24 de diciembre de 2026:

- [Infraestructura como código, con el fin de railway.json y railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Referencia de configuración como código](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL en Railway](https://docs.railway.com/databases/postgresql)
- [Comprobaciones de estado y la variable PORT](https://docs.railway.com/deployments/healthchecks)
- [Trabajar con dominios](https://docs.railway.com/networking/domains/working-with-domains)
- [Referencia de variables](https://docs.railway.com/variables/reference)
