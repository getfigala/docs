---
description: Mueve una aplicación a Figala desde Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt o Val Town: el informe de compatibilidad con la alternativa para cada hallazgo, las variables, la base de datos Postgres con comprobación del número de filas, la dirección figala.app y el cambio de dominio.
nav: Migrar desde otra plataforma
updated: 2026-12-21
source: migrate.md
source_hash: f3bd7ea6c06df176
translation: machine
---
# Migrar desde otra plataforma

Una migración tiene seis pasos. La plataforma anterior sigue atendiendo a tus usuarios hasta el último:

1. Elige la plataforma de origen y el repositorio.
2. Lee el **informe de compatibilidad**: lo que en el código está ligado a la plataforma anterior, con la alternativa en Figala.
3. Pega las variables.
4. Copia la base de datos Postgres. Figala compara el número de filas de cada tabla.
5. Comprueba la aplicación en su dirección de Figala.
6. Cambia el dominio, solo cuando tú lo apruebes.

En el panel, esta es la página **Migración** de tu organización (Empezar → Con una migración). Todo lo que sigue
funciona también con la [API](/docs/api), así que un agente puede hacer lo mismo.

## El informe de compatibilidad

Figala lee el repositorio y enumera lo que no funcionará igual fuera de la plataforma anterior. Cada hallazgo indica el
patrón, los archivos y la alternativa:

| Hallazgo | Alternativa en Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | El paquete `pg` con `DATABASE_URL`, una base de datos Valkey con `REDIS_URL`, almacenamiento de archivos con cualquier cliente S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Solo miden en Vercel: elimínalos o despliega la plantilla de Umami |
| `export const runtime = 'edge'` | Borra la línea: Figala ejecuta Node y la ruta funciona igual |
| Redirecciones, reescrituras y cabeceras de `vercel.json` | Las del propio framework (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Tareas cron de `vercel.json` | Un servicio cron en `figala.toml` |
| Funciones en `api/` (Vercel, sin Next.js), `netlify/functions/` | Rutas de la aplicación o un servicio aparte |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; el formulario lo gestiona la aplicación y el correo se envía con el [correo de la aplicación](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Servicios y bases de datos en [`figala.toml`](/docs/figala-toml) |
| `process.env.VERCEL_URL` y otras variables de la plataforma | Una variable propia o la dirección del servicio |

Inicia un informe a partir de un repositorio de la instalación de GitHub de tu organización (Figala solo lo lee):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

O envía los propios archivos (`files`: ruta → contenido, como máximo 300 archivos y 2 MB), por ejemplo desde una carpeta local
que no está en GitHub. Vuelve a leer el informe cuando quieras con `GET /v1/imports/{id}/report`; los hallazgos están en
`findings`, cada uno con `id`, `rule`, `severity` (`warning` o `info`), `pattern`, `files` y `replacement` (en inglés;
el panel lo muestra en tu idioma).

## Variables

Pega el `.env` de la plataforma anterior en un servicio con `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Cada valor se guarda como secreto. Se omiten las variables propias de la plataforma
anterior: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` y
`FIGALA_*`. La respuesta enumera las claves, nunca los valores. El siguiente despliegue se inicia con ellas.

## Base de datos

Figala copia una base de datos Postgres en una base de datos Postgres del proyecto con `pg_dump` y `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- La base de datos de destino debe estar lista. Sus tablas con el mismo nombre se sustituyen, así que copia en una base de datos nueva.
- Se copian el esquema, los datos, las secuencias, los índices, las vistas y las restricciones. Los propietarios y los permisos no:
  todo pertenece al usuario propio de la base de datos.
- Si el origen usa extensiones, actívalas antes en el destino ([Bases de datos](/docs/databases)).
- La base de datos anterior debe aceptar conexiones desde internet con contraseña (la mayoría de los proveedores ofrecen una cadena
  de conexión para ello).
- La importación se ejecuta en segundo plano. `GET /v1/imports/{id}` muestra `database.status`: `queued`, `running` y después `done`
  con el número de tablas y filas en ambos lados, o `failed` con el error. Si una tabla tiene un número de filas distinto, aparece
  en la lista y la importación se considera fallida.
- La cadena de conexión se guarda cifrada y se elimina cuando termina la importación.

MariaDB, Valkey y otras bases de datos no se copian así: exporta desde el proveedor anterior e importa con las herramientas
propias de la base de datos.

## Primero la dirección figala.app, después el dominio

La aplicación se ejecuta en su dirección de Figala (`<service>--<project>.figala.app`) mientras la plataforma anterior sigue sirviendo el dominio.
Cuando todo funcione allí, añade el dominio al servicio y cambia los registros como se describe en
[Dominios propios](/docs/domains). Hasta que lo hagas, no cambia nada.

## Desde Val Town

Val Town deja de ejecutar vals el 10 de enero de 2027; el código es de solo lectura desde el 10 de diciembre de 2026
([anuncio](https://blog.val.town/winding-down), 10 de noviembre de 2026). Un val pasa a Figala como una pequeña aplicación de Deno o Node.
El manejador se queda como está; solo la línea que lo sirve es nueva.

**1. Consigue el código.** Clona cada val con la CLI `vt` de Val Town (`deno install -grAf jsr:@valtown/vt` y después `vt clone <val>`),
o usa su sincronización con GitHub. Las importaciones desde `https://esm.town/v/…` se cargan desde Val Town y dejan de funcionar junto con él: copia esos archivos
en el proyecto.

**2. Sirve el manejador HTTP.** El archivo HTTP de un val exporta una función de `Request` a `Response` (una aplicación Hono exporta
`app.fetch`). Añade `main.ts` a su lado y un `deno.json` con una tarea de arranque:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Las importaciones `npm:` y `jsr:` funcionan como en Val Town. Despliega la carpeta con `figala deploy` (o con la subida del panel); el
build reconoce el `deno.json`. El propio Val Town recomienda Node a largo plazo, porque el alojamiento propio de Deno también va a cerrar:
el mismo manejador funciona en Node con `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Qué sustituye a la biblioteca estándar de Val Town:**

| En Val Town | En Figala |
|---|---|
| `std/sqlite` (libSQL) | una [base de datos Postgres](/docs/databases), con el esquema reescrito para Postgres (un volcado de SQLite no se carga en Postgres tal cual); o el paquete `@libsql/client` con un archivo SQLite en un [volumen](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [almacenamiento de archivos](/docs/storage) con cualquier cliente S3 |
| `std/email` (envío) | [correo de la aplicación](/docs/email) por SMTP; recibir correo en una dirección (`@valtown.email`) no tiene equivalente en Figala |
| Vals cron | un servicio `cron` en [`figala.toml`](/docs/figala-toml): la programación está en UTC, como en Val Town; llama al manejador desde el comando y guarda `lastRunAt` tú mismo si el val lo usaba |
| Variables de entorno | [variables](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` las lee |

**4. La dirección.** Una dirección `*.val.run` ya no se puede redirigir a otro sitio (las redirecciones de Val Town se podían configurar hasta el
10 de diciembre de 2026). Los webhooks y enlaces que la usan necesitan la nueva dirección; un dominio propio se traslada como se describe en
[Dominios propios](/docs/domains). En el plan gratuito, la aplicación se suspende tras 15 minutos sin peticiones y se reactiva con
la siguiente.

## Crédito por migración

Sube la última factura del proveedor anterior (PDF, como máximo 5 MB) con `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rol de propietario o de facturación). Cuando un administrador de Figala la aprueba, recibes dos meses de cuotas como
crédito: en un plan mensual, un 100% de descuento durante dos meses; en un plan anual, dos meses de cuotas en el saldo. Solo se concede una vez por
organización.

## Con un agente

Dale a tu agente el informe y esta página, por ejemplo: «Lee figala.dev/docs/migrate y aplica en este repositorio los cambios del informe
de compatibilidad de Figala; el informe es `GET /v1/imports/<id>/report`». El panel tiene esta frase lista para copiar. El cambio de dominio queda en tus manos.
