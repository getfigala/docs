---
description: Migra una aplicación a Figala desde Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable o Bolt: una guía por plataforma, el informe de compatibilidad, las variables, la base de datos Postgres con una comprobación del número de filas y el cambio de dominio.
nav: Migrar desde otra plataforma
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Migrar desde otra plataforma

Una migración tiene seis pasos. La plataforma antigua sigue atendiendo a tus usuarios hasta el último:

1. Elige la plataforma de origen y el repositorio.
2. Lee el **informe de compatibilidad**: qué partes del código están ligadas a la plataforma antigua, con su sustituto en Figala.
3. Pega las variables.
4. Copia la base de datos Postgres. Figala compara el número de filas de cada tabla.
5. Comprueba la aplicación en su dirección de Figala.
6. Cambia el dominio, solo después de que lo apruebes.

En el panel, esto es la página **Migración** de tu organización (Primeros pasos → Con una migración). Todo lo que
sigue funciona también con la [API](/docs/api), así que un agente puede hacer lo mismo.

## Una guía por plataforma

Cada guía traslada la configuración de la plataforma antigua a `figala.toml` línea por línea, explica cómo extraer las variables y la base de
datos, y enumera lo que es diferente o falta en Figala:

| Desde | Qué se traslada |
|---|---|
| [Heroku](migrate/heroku.md) | el `Procfile`, las variables de configuración, Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, variables de entorno, Render Postgres, tareas cron, discos |
| [Railway](migrate/railway.md) | `railway.json` o `railway.toml`, variables, Postgres, volúmenes, programaciones cron |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, secretos, Managed Postgres, volúmenes, tareas programadas |
| [Vercel](migrate/vercel.md) | funciones, `vercel.json`, crons, variables de entorno, una base de datos del Marketplace |
| [Netlify](migrate/netlify.md) | `netlify.toml`, funciones, formularios, funciones programadas, variables de entorno |
| [Coolify](migrate/coolify.md) | aplicaciones, recursos de Docker Compose, bases de datos, tareas programadas |
| [Koyeb](migrate/koyeb.md) | servicios, variables de entorno, un Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | aplicaciones con `Deno.serve`, Deno KV, `Deno.cron`, una base de datos Prisma Postgres |
| [Val Town](migrate/val-town.md) | vals HTTP y cron, `std/sqlite`, `std/blob` |
| Lovable o Bolt | [Alojar una aplicación de Lovable](choose/lovable-app-hosting.md) |
| un archivo Docker Compose en cualquier servidor | [Desplegar desde un archivo Docker Compose](/docs/docker-compose) |

Desde una plataforma que no aparece en la lista funcionan los mismos tres comandos: `npx figala deploy` en la carpeta, `figala env push .env` para las
variables y `figala db shell -- -f dump.sql` para un volcado de Postgres.

## El informe de compatibilidad

Figala lee el repositorio y enumera lo que no funcionará igual fuera de la plataforma antigua. Cada hallazgo incluye el
patrón, los archivos y el sustituto:

| Hallazgo | Sustituto en Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | El paquete `pg` con `DATABASE_URL`, una base de datos Valkey con `REDIS_URL`, almacenamiento de archivos con cualquier cliente S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Solo miden en Vercel: elimínalos o despliega la plantilla de Umami |
| `export const runtime = 'edge'` | Borra la línea: Figala ejecuta Node, la ruta funciona igual |
| Redirecciones, reescrituras y cabeceras de `vercel.json` | Las del propio framework (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Crons de `vercel.json` | Un servicio cron en `figala.toml` |
| Funciones de `api/` (Vercel, sin Next.js), `netlify/functions/` | Rutas de la aplicación o un servicio independiente |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; el formulario lo gestiona la aplicación y el correo se envía con el [correo de la aplicación](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Servicios y bases de datos en [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Se convierte a `figala.toml` por ti: [Desplegar desde un archivo Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` y otras variables de la plataforma | Tu propia variable o la dirección del servicio |

Inicia un informe desde un repositorio de la instalación de GitHub de tu organización (Figala solo lo lee):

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

Pega el `.env` de la plataforma antigua en un servicio con `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Cada valor se guarda como secreto. Las variables propias de la plataforma antigua
se omiten: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` y
`FIGALA_*`. La respuesta enumera las claves, nunca los valores. El siguiente despliegue arranca con ellas.

## Base de datos

Figala copia una base de datos Postgres en una base de datos Postgres del proyecto con `pg_dump` y `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- La base de datos de destino debe estar lista. Sus tablas con los mismos nombres se reemplazan, así que copia en una base de datos nueva.
- Se copian el esquema, los datos, las secuencias, los índices, las vistas y las restricciones. Los propietarios y los permisos no:
  todo pertenece al usuario propio de la base de datos.
- Si el origen usa extensiones, actívalas primero en el destino ([Bases de datos](/docs/databases)).
- La base de datos antigua debe aceptar conexiones desde internet con contraseña (la mayoría de los proveedores tienen una cadena de
  conexión para esto).
- La importación se ejecuta en segundo plano. `GET /v1/imports/{id}` muestra `database.status`: `queued`, `running` y después `done`
  con el número de tablas y filas en ambos lados, o `failed` con el error. Si el número de filas de una tabla difiere, la tabla aparece
  en la lista y la importación se considera fallida.
- La cadena de conexión se guarda cifrada y se elimina cuando termina la importación.

Si no se puede acceder a la base de datos antigua desde internet, haz un volcado desde un lugar donde sí sea accesible
(`pg_dump --no-owner --no-acl -f dump.sql …`) y cárgalo a través de un túnel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey y otras bases de datos no se copian de esta manera: exporta desde el proveedor antiguo e importa con las
herramientas propias de la base de datos.

## Primero la dirección de figala.app, después el dominio

La aplicación funciona en su dirección de Figala (`<service>--<project>.figala.app`) mientras la plataforma antigua sigue sirviendo el dominio.
Cuando todo funcione ahí, añade el dominio al servicio y cambia los registros como se
describe en [Dominios propios](/docs/domains). Hasta que lo hagas, no se mueve nada.

## Plataformas que van a cerrar

- **Val Town** deja de ejecutar vals el 10 de enero de 2027. Un val se traslada a Figala como una pequeña aplicación de Deno o Node, y su handler se queda como está:
  [Migrar desde Val Town](migrate/val-town.md).
- **Deno Deploy** cierra en abril de 2027. La aplicación conserva `Deno.serve`; Deno KV se traslada a Postgres con un script:
  [Migrar desde Deno Deploy](migrate/deno-deploy.md).

## Crédito por migración

Sube la última factura del proveedor antiguo (PDF, como máximo 5 MB) con `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rol de propietario o de facturación). Cuando un administrador de Figala la aprueba, recibes dos meses de cuotas como
crédito: en un plan mensual, un 100 % de descuento durante dos meses; en un plan anual, las cuotas de dos meses en el saldo. Se concede una vez por
organización.

## Con un agente

Dale a tu agente el informe y esta página, por ejemplo: «Lee figala.dev/docs/migrate y haz los cambios del informe de
compatibilidad de Figala en este repositorio; el informe es `GET /v1/imports/<id>/report`». El panel tiene esta frase
lista para copiar. El cambio de dominio queda en tus manos.
