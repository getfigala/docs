---
description: Despliega una aplicación de React Router (modo framework) en Figala: el figala.toml probado, una base de datos, variables, límites y qué hacer cuando falla.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# Despliega React Router (modo framework) en Figala

Figala ejecuta tu aplicación de React Router como un servidor en la UE, con una base de datos PostgreSQL opcional, dominios
propios y correo. Esta guía se comprobó con React Router 8.5 el 2026-11-19.

## Desplegar

- **Desde tu carpeta:** `npx figala deploy` (la CLI empaqueta la carpeta sin `.env*`, `.git` ni `node_modules`, hace el build
  y espera hasta que la aplicación esté en producción). Sin cuenta, despliega igualmente e imprime un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  despliega, y con el plan Pro cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy react-router --repo my-app`.

Figala hace el build con Railpack: detecta npm, pnpm, yarn o bun a partir del lockfile, la versión de Node a partir de `engines.node`,
y ejecuta `install`, `build` y `start` de `package.json`. La aplicación debe escuchar en la variable `PORT`.

## Configuración

Un `figala.toml` opcional en la raíz del repositorio describe los servicios, la base de datos y las variables. El que
aparece a continuación es la configuración probada de la plantilla:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (el script `start` predeterminado) sirve las rutas renderizadas en el servidor y los recursos del cliente; lee `PORT` y `HOST`.

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación esté lista; hasta entonces no se dirige tráfico a la nueva versión.

## React Router en Figala

- **Renderizado en el servidor:** mantén `ssr: true` en `react-router.config.ts`; los loaders y las actions se ejecutan en Figala.
- **Una ruta de estado:** una ruta de recurso sin UI (`app/routes/health.ts` que exporta un `loader` que devuelve JSON) es una
  buena comprobación de estado; añádela a `app/routes.ts`.
- **Una base de datos:** añade `[databases.db]` y lee `process.env.DATABASE_URL` en los loaders y las actions (módulos solo de servidor).

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del estilo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto.
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); las variables con prefijo público también están disponibles en tiempo de build, así que cambiar una
  requiere un nuevo build (el resultado lo indica).

## Límites

- **Peticiones:** el cuerpo de una petición puede ocupar como máximo 100 MB, y la respuesta debe empezar en un plazo de 125 segundos (el edge delante de
  Figala). Transmite el trabajo largo en streaming o ejecútalo como tarea puntual (`figala job run`).
- **Build:** cada build dispone de 2 vCPU y 2 GiB de memoria. Un build muy grande (un bundle de administración grande, un monorepo) puede quedarse sin memoria;
  el fallo indica `build.oom`. Aligera el build o divídelo.
- **Entorno aislado:** las aplicaciones se ejecutan con gVisor. No están disponibles ICMP en bruto (ping) ni Docker dentro de la aplicación.
- **Memoria:** la memoria del plan la comparten los servicios de un proyecto (plan gratuito: 512 MB para una aplicación). Define el tamaño de un servicio en
  `figala.toml` (`size = "1gb"`).

## Cuánto tarda

La plantilla pasó a estar en producción desde una carpeta en unos 4 minutos con un build en frío (11-19).

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más comunes: la aplicación escucha en `localhost` en lugar de `0.0.0.0`, falta el script `start`, la
  ruta de la comprobación de estado no existe o falta una variable de tiempo de build.
- Registros: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
