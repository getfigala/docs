---
description: Mueve un sitio o una aplicación de Netlify a Figala: netlify.toml, Netlify Functions y Forms, variables de entorno, funciones programadas, la base de datos, el dominio y qué cambia.
nav: Desde Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Migrar desde Netlify

Un sitio estático se mueve a Figala con dos líneas de configuración. Una aplicación con parte de servidor se ejecuta como un único servidor de larga duración en lugar de
funciones. Las funciones, los formularios y las funciones programadas necesitan un pequeño cambio en el código.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página la ha escrito Figala; lo que
dice sobre Netlify se leyó en la propia documentación de Netlify el 24 de diciembre de 2026 ([fuentes](#sources)).

## 1. Revisa el código

Inicia un [informe de compatibilidad](../migrate.md#the-compatibility-report): lee el repositorio y enumera cada uno de estos elementos con los archivos correspondientes.

| En Netlify | En Figala |
|---|---|
| `[build] command` | `build`, solo si el detectado no es correcto |
| `[build] publish` de un sitio estático | un servicio con `type = "static"`; la carpeta de salida del build se reconoce |
| `[build] base` | `root` |
| `netlify/functions/` | rutas de la aplicación (route handlers de Next.js, Express, Hono) o un servicio aparte |
| `schedule` de una función | un servicio con `type = "cron"`, `schedule` (UTC en ambos) y un `command`; el límite de 30 segundos desaparece |
| `netlify/edge-functions/` | middleware o rutas en Node |
| `[[redirects]]`, `[[headers]]` | los del propio framework |
| Netlify Forms (`data-netlify="true"`) | una ruta que recibe el formulario y lo envía con el [correo de la aplicación](../email.md) |
| Netlify Blobs | [almacenamiento de archivos](../storage.md) con cualquier cliente de S3 |
| `URL`, `DEPLOY_PRIME_URL` | una variable propia |

`figala.toml` para un sitio estático:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Para una aplicación con un servidor y una tarea programada:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. Quita el adaptador de Netlify del framework (`@netlify/plugin-nextjs`, `@astrojs/netlify` y similares) y usa su adaptador de
Node; las [guías de frameworks](../frameworks/README.md) lo muestran.

## 2. Mueve las variables

```bash
netlify env:list --plain --context production > .env
```

Netlify no devuelve el valor de una variable marcada como secreta: consigue esos valores en su lugar de origen o crea otros nuevos. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente es `set_env`. Sin `--context production`, Netlify escribe los valores del desarrollo local. Elimina el archivo `.env` cuando termines.

## 3. Copia la base de datos Postgres

Si tus datos están en otro proveedor (Neon, Supabase), puedes dejarlos allí y mover solo la variable. En el caso de una Netlify Database, esto muestra la
cadena de conexión con la contraseña:

```bash
netlify database status --branch production --show-credentials
```

La documentación de Netlify no dice si esa dirección responde desde fuera de Netlify. Pruébala primero con `psql`. Si responde:

Figala copia la base de datos por ti y compara el número de filas de cada tabla en ambos lados. En el panel es la página
**Migración**; con la API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` es el del informe de compatibilidad ([cómo iniciar uno](../migrate.md#the-compatibility-report)). La cadena de conexión se
guarda cifrada y se elimina cuando termina la copia.

La copia es una instantánea: las filas que se escriban en la base de datos antigua después de ella no se trasladan. Pon la aplicación antigua en modo de solo lectura o de mantenimiento
para la copia final, o copia una vez para probar y otra justo antes del cambio, en una base de datos nueva. Si la base de datos antigua usa extensiones
(`pgvector`, `postgis`), indícalas primero en `figala.toml` ([Bases de datos](../databases.md#postgres-only)).

## 4. Comprueba y luego cambia el dominio

La aplicación se ejecuta primero en `<project>.figala.app`. Cuando todo funcione allí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se mueva el tráfico ([mover un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, sustituye el `CNAME` a `….netlify.app` por el que muestra Figala; en el caso de un dominio raíz, elimina el registro `A` `75.2.60.5`
y sigue [el dominio raíz (apex)](../domains.md#the-apex-domain-examplecom). Si los servidores de nombres son los de Netlify, mueve antes la zona a un proveedor de DNS: Figala
no gestiona zonas DNS.

Conserva la aplicación antigua unos días. Para volver atrás, apunta de nuevo el registro a la dirección antigua.

## Qué cambia

- **Un servidor, no funciones:** los WebSockets funcionan, la memoria se conserva entre solicitudes y una solicitud no se corta al llegar al límite de tiempo de una función; el
  primer byte tiene que llegar en un máximo de 125 segundos.
- **Un precio fijo, sin créditos.** Netlify contabiliza el ancho de banda, el cómputo y las solicitudes en créditos. En Figala, Pro cuesta 12 € al mes sin IVA por proyecto, con
  la base de datos, 2500 correos y 500 GB de tráfico incluidos, y sin cargos por exceso de uso ([precios](https://figala.dev/pricing.md)).
- **Si solo tienes un sitio estático**, puede que el plan gratuito de Netlify sea todo lo que necesitas: se detiene al llegar a 300 créditos al mes y sirve desde una red global.
  Figala sirve los archivos estáticos desde Núremberg a través del edge de Cloudflare.
- **Sin split testing, sin editor visual y sin servicio de identidad.**

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Mueve esta aplicación de Netlify a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/netlify.md. Escribe
> figala.toml, despliega y avísame antes de copiar la base de datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Leídas el 24 de diciembre de 2026:

- [Configuración basada en archivos](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Variables de entorno](https://docs.netlify.com/build/environment-variables/get-started)
- [Valores secretos](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Funciones programadas](https://docs.netlify.com/build/functions/scheduled-functions)
- [CLI de Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [DNS externo](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Actualización de precios, abril de 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
