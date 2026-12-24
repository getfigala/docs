---
description: Despliega una aplicación Express con PostgreSQL en servidores de la UE: el figala.toml probado, migraciones antes de cada versión, el ajuste del proxy, los límites y qué hacer cuando falla.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Desplegar Express (Node.js) en Figala

Figala ejecuta tu aplicación Express como un servidor Node de larga duración en la UE, con una base de datos PostgreSQL gestionada, dominios propios
y correo. Esta guía se comprobó con Express 5.3 y pg 8.23 en Node 24 el 2026-12-24. Los mismos pasos sirven para Fastify,
Hono o un servidor `node:http` sin más.

El plan gratuito ejecuta una aplicación con su propio PostgreSQL sin tarjeta; la aplicación se suspende tras 15 minutos sin peticiones y se reactiva con
la siguiente. Pro cuesta 12 € al mes por proyecto sin IVA: sin suspensión, un dominio propio y restauración a cualquier segundo de los últimos 14 días
([precios](https://figala.dev/pricing.md)).

## Desplegar

- **Desde tu carpeta:** `npx figala deploy`. La CLI empaqueta la carpeta sin `.env*`, `.git` ni los paquetes instalados, hace el build y
  espera hasta que la aplicación está en producción. Sin una cuenta, la despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  se despliega y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy express --repo my-app`.

Figala hace el build con Railpack: detecta npm, pnpm, yarn o bun a partir del lockfile, la versión de Node a partir de `engines.node`,
y ejecuta `install`, `build` (si existe) y `start` de `package.json`.

## Configuración

Este `figala.toml` en la raíz del repositorio es el que ejecutamos nosotros:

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

- `predeploy` se ejecuta una vez por despliegue con la nueva imagen, antes de que cambie el tráfico; si falla, la versión anterior sigue
  sirviendo. Pon aquí tu herramienta de migración: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación esté lista; hasta entonces no se dirige tráfico a la nueva versión.
## Express en Figala

- **Escucha en el puerto que te da Figala**, en todas las interfaces:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Sin funciones y sin arranque en frío en Pro:** el proceso permanece activo, así que los WebSockets, los eventos enviados por el servidor (server-sent events), los temporizadores y las cachés en memoria
  funcionan como en tu máquina. En el plan gratuito, la aplicación se suspende tras 15 minutos sin peticiones.
- **TypeScript:** añade un script `build` (`tsc`) e inicia el resultado (`node dist/server.js`).
- **Trabajo en segundo plano:** un segundo servicio con su propio `start` (por ejemplo, `node worker.js`) en el mismo `figala.toml` (a partir del plan
  Pro), o un servicio `cron`.
- **La dirección del visitante** está en la cabecera `cf-connecting-ip`; la primera entrada de `x-forwarded-for` se puede falsificar.
- **Los archivos subidos** no permanecen en el disco de la aplicación después de un despliegue: usa el [almacenamiento de archivos](../storage.md) o un volumen.

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del tipo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto. Más información: [Variables y secretos](../variables.md).
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público.

## Cuánto tarda

Nuestra aplicación de prueba pasó de `figala deploy` a una dirección en producción en 4 minutos y 26 segundos el 2026-12-24, en el primer build de Node del proyecto.
Los builds posteriores reutilizan los paquetes instalados.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más habituales: la aplicación escucha en `localhost` o en un puerto fijo en lugar de `PORT`, falta el script `start`, o un paquete que el
  servidor necesita está solo en `devDependencies`.
- Logs: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
- Los números a los que debe ajustarse toda aplicación (tamaño de las peticiones, memoria del build, el sandbox): [Límites](../limits.md).
