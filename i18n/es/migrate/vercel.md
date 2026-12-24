---
description: Mueve una aplicación Next.js o de otro tipo de Vercel a Figala: qué cambia en el código, las variables de entorno, la base de datos Postgres, las tareas cron, el dominio y qué es diferente en un servidor de ejecución continua.
nav: Desde Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Migrar desde Vercel

En Vercel tus rutas se ejecutan como funciones; en Figala la aplicación es un único servidor Node de ejecución continua. La mayoría de las aplicaciones Next.js se mueven sin cambios en el código. Lo que
requiere trabajo es lo que se construyó sobre los servicios propios de Vercel.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página la ha escrito Figala; lo que
dice sobre Vercel se leyó en la propia documentación de Vercel el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Revisa el código

Inicia un [informe de compatibilidad](../migrate.md#the-compatibility-report): lee el repositorio y enumera cada uno de estos elementos con los archivos.

| En Vercel | En Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | el servidor propio del framework; consulta las [guías de frameworks](../frameworks/README.md) |
| `export const runtime = "edge"` | elimina la línea: la ruta se ejecuta en Node |
| funciones de `api/` sin framework | rutas de un servidor pequeño (Express, Hono) |
| `crons` en `vercel.json` | un servicio con `type = "cron"`, `schedule` (UTC en ambos) y un `command`; Vercel llama a una ruta, Figala ejecuta un comando |
| `redirects`, `rewrites`, `headers` en `vercel.json` | los propios del framework (`next.config`) |
| `maxDuration` | no hace falta: el primer byte tiene que llegar en un plazo de 125 segundos, una tarea puede ejecutarse durante una hora |
| `@vercel/postgres` | el paquete `pg` con `DATABASE_URL` |
| `@vercel/kv` | Valkey con `REDIS_URL` |
| `@vercel/blob` | [almacenamiento de archivos](../storage.md) con cualquier cliente S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | elimínalos o despliega la plantilla de Umami |
| `VERCEL_URL`, `VERCEL_ENV` | una variable tuya |
| despliegues de vista previa | [vistas previas](../previews.md) por pull request, a partir del plan Pro |

`figala.toml` para una aplicación Next.js con una tarea diaria:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. La [guía de Next.js](../frameworks/nextjs.md) contiene los detalles: imágenes, caché, salida standalone.

## 2. Mueve las variables

```bash
vercel env pull .env --environment=production
```

Vercel no devuelve el valor de un **secreto**: en su lugar, el archivo contiene un marcador de posición. Obtén esos valores de donde procedían (Stripe, tu
proveedor de correo) o crea otros nuevos, lo que es un buen momento para rotarlos. Elimina también `DATABASE_URL` o `POSTGRES_URL` si la base de datos se mueve. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente es `set_env`. Los valores `NEXT_PUBLIC_*` se incorporan al código del navegador: necesitan un build, y `figala deploy` hace uno. Elimina el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

Vercel no tiene un Postgres propio desde diciembre de 2024: tu base de datos está en Neon, Supabase u otro proveedor del Marketplace. Puedes dejarla
allí y mover solo la variable. Si la quieres junto a la aplicación, usa la dirección **directa** del proveedor, no la que pasa por el pool de conexiones:

Figala copia la base de datos por ti y compara el número de filas de cada tabla en ambos lados. En el panel es la página
**Migración**; con la API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` es el del informe de compatibilidad ([cómo iniciar uno](../migrate.md#the-compatibility-report)). La cadena de conexión se
guarda cifrada y se elimina cuando termina la copia.

La copia es una instantánea: las filas que se escriban en la base de datos antigua después de ella no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o copia una vez para probar y otra justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), indícalas primero en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

## 4. Comprueba y después cambia el dominio

La aplicación se ejecuta primero en `<project>.figala.app`. Cuando todo funcione allí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se mueva el tráfico ([mover un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, sustituye el `CNAME` de Vercel, o su registro `A` en el caso de un dominio raíz, por lo que muestra Figala. Si los servidores de nombres del dominio son
los de Vercel, mueve primero la zona a un proveedor de DNS: Figala no gestiona zonas DNS.

Conserva la aplicación antigua unos días. Para volver atrás, apunta el registro de nuevo a la dirección antigua.

## Qué es diferente

- **Un servidor, no funciones.** La memoria se conserva entre peticiones, los WebSockets funcionan y no hay arranque en frío en un plan de pago. Un proceso con
  fugas de memoria también se nota: al llegar al límite se reinicia.
- **Sin red edge para tu código.** Las peticiones llegan a través del edge de Cloudflare; el código se ejecuta en un único lugar, Núremberg, en Alemania.
- **Un precio fijo por proyecto, no por usuario.** Pro cuesta 12 € al mes sin IVA, con la base de datos incluida.
  [Figala frente a Vercel](https://figala.dev/compare/vercel) calcula tres cargas de trabajo línea por línea, también donde Vercel es más barato.
- **El plan gratuito permite el uso comercial.** El plan Hobby de Vercel es para uso personal y no comercial.

## Dos meses de crédito

Con tu última factura de Vercel obtienes dos meses de tarifas de Figala como crédito, una vez por organización: [cómo
enviarla](../migrate.md#migration-credit).

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Mueve esta aplicación de Vercel a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/vercel.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Consultadas el 24 de diciembre de 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Variables de entorno sensibles](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres en Vercel](https://vercel.com/docs/postgres)
- [Tareas cron](https://vercel.com/docs/cron-jobs)
- [Duración de las funciones](https://vercel.com/docs/functions/configuring-functions/duration)
- [Variables de entorno del sistema](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Añadir un dominio](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Términos del servicio: el plan Hobby](https://vercel.com/legal/terms)
