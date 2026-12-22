---
description: Despliega una aplicación Nuxt en Figala: el figala.toml probado, la configuración de runtime, una base de datos, variables, límites y qué hacer cuando falla.
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Desplegar Nuxt en Figala

Figala ejecuta tu aplicación Nuxt como un servidor en la UE, con una base de datos PostgreSQL opcional, dominios
propios y correo. Esta guía se comprobó con Nuxt 4.6 el 2026-11-19.

## Desplegar

- **Desde tu carpeta:** `npx figala deploy` (la CLI empaqueta la carpeta sin `.env*`, `.git` ni `node_modules`, hace el build
  y espera hasta que la aplicación esté en producción). Sin una cuenta, despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`). Cada push a la rama
  despliega, y con el plan Pro cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy nuxt --repo my-app`.

Figala hace el build con Railpack: detecta npm, pnpm, yarn o bun a partir del lockfile y la versión de Node a partir de `engines.node`,
y ejecuta `install`, `build` y `start` de `package.json`. La aplicación debe escuchar en el puerto que indica la variable `PORT`.

## Configuración

Un `figala.toml` opcional en la raíz del repositorio describe los servicios, la base de datos y las variables. El
siguiente es la configuración probada de la plantilla:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

Nuxt hace el build con el preset predeterminado de Nitro, `node-server`, y el servidor es `.output/server/index.mjs`. Lee `PORT` y escucha en todas las interfaces. `HOST` es opcional (una aplicación Nuxt sin ella pasó a producción el 2026-11-19, pero la plantilla la define de todos modos).

La comprobación de estado (`health`) debe responder con un 2xx cuando la aplicación esté lista. Hasta entonces no se dirige tráfico a la nueva versión.

## Nuxt en Figala

- **Configuración de runtime:** los valores de `runtimeConfig` se pueden sobrescribir en tiempo de ejecución con variables `NUXT_*`
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`). Una variable `NUXT_PUBLIC_` también se pasa al build.
- **Una base de datos:** añade `[databases.db]` (`engine = "postgres"`) y lee `process.env.DATABASE_URL` en las rutas del servidor
  (`server/api/*`), por ejemplo con Drizzle. Las migraciones van en `predeploy`.
- **El script `postinstall`** (`nuxt prepare`) se ejecuta durante el build como de costumbre.

## Variables de entorno

- Defínelas con `figala env set KEY=value` o con `set_env` (MCP). Las referencias del estilo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto.
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar) salvo que su nombre tenga un prefijo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …). Las variables con prefijo público también están disponibles en tiempo de build, así que cambiar una
  requiere un nuevo build (el resultado lo indica).

## Límites

- **Peticiones:** el cuerpo de una petición puede ocupar como máximo 100 MB, y la respuesta debe empezar en un plazo de 125 segundos (el edge delante de
  Figala). Para trabajos largos, envía la respuesta en streaming o ejecútalos como tarea puntual (`figala job run`).
- **Build:** cada build dispone de 2 vCPU y 2 GiB de memoria. Un build muy grande (un bundle de administración voluminoso, un monorepo) puede agotarlos,
  y entonces el fallo indica `build.oom`. Aligera el build o divídelo.
- **Sandbox:** las aplicaciones se ejecutan bajo gVisor. No están disponibles ni ICMP en bruto (ping) ni Docker dentro de la aplicación.
- **Memoria:** los servicios de un proyecto comparten la memoria del plan (plan gratuito: 512 MB para una aplicación). Define el tamaño de un servicio en
  `figala.toml` (`size = "1gb"`).

## Cuánto tarda

La plantilla pasó a producción desde una carpeta en unos 5.5 minutos con un build en frío (11-19).

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución. Un agente llama a `explain_failure`.
- Las causas más comunes son que la aplicación escucha en `localhost` en lugar de `0.0.0.0`, que falta el script `start`, que la
  ruta de la comprobación de estado no existe o que falta una variable de tiempo de build.
- Registros: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
