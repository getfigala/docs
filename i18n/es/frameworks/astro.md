---
description: Despliega un sitio Astro con renderizado en servidor en Figala: el adaptador de Node, HOST, el figala.toml probado, los límites y qué hacer cuando falla.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Desplegar Astro (renderizado en servidor) en Figala

Figala ejecuta tu aplicación Astro como un servidor en la UE, con una base de datos PostgreSQL opcional, dominios
propios y correo. Esta guía se comprobó con Astro 7.4 el 2026-11-19.

## Desplegar

- **Desde tu carpeta:** `npx figala deploy` (la CLI empaqueta la carpeta sin `.env*`, `.git` y `node_modules`, hace el build
  y espera hasta que la aplicación está en producción). Sin cuenta, despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  despliega y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy astro --repo my-app`.

Figala hace el build con Railpack: detecta npm, pnpm, yarn o bun a partir del lockfile, la versión de Node a partir de `engines.node`,
y ejecuta `install`, `build` y `start` de `package.json`. La aplicación debe escuchar en la variable `PORT`.

## Configuración

Un `figala.toml` opcional en la raíz del repositorio describe los servicios, la base de datos y las variables. La
siguiente es la configuración probada de la plantilla:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Con `output: 'server'` y `@astrojs/node` en modo `standalone`, el servidor es `dist/server/entry.mjs`; lee `PORT` y `HOST`. Establece `HOST = "0.0.0.0"` (de lo contrario, el servidor standalone escucha en el host de `astro.config.mjs`, que por defecto no es accesible desde fuera del contenedor).

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación esté lista; hasta entonces no se dirige tráfico a la nueva versión.

## Astro en Figala

- **El adaptador:** `@astrojs/node` con `mode: 'standalone'` (consulta `astro.config.mjs`); esta guía trata el renderizado
  en servidor.
- **Variables:** las variables `PUBLIC_` se pasan al build; el resto se leen en tiempo de ejecución en el servidor
  (`import.meta.env` / `process.env` en el código de servidor).
- **Una base de datos:** añade `[databases.db]` y lee `process.env.DATABASE_URL` en los endpoints de servidor y en las islas de servidor.

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del estilo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto.
- Una variable nueva es un secreto (enmascarado, nunca se vuelve a mostrar) salvo que su nombre tenga un prefijo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); las variables con prefijo público también están disponibles en tiempo de build, así que cambiar una
  requiere un nuevo build (el resultado lo indica).

## Límites

- **Peticiones:** el cuerpo de una petición ocupa como máximo 100 MB, y la respuesta debe empezar en un plazo de 125 segundos (el edge delante de
  Figala). Para el trabajo largo, usa streaming o ejecútalo como tarea (`figala job run`).
- **Build:** cada build dispone de 2 vCPU y 2 GiB de memoria. Un build muy grande (un bundle de administración grande, un monorepo) puede quedarse sin memoria;
  el fallo indica `build.oom`. Aligera el build o divídelo.
- **Sandbox:** las aplicaciones se ejecutan bajo gVisor. No están disponibles ICMP en bruto (ping) ni Docker dentro de la aplicación.
- **Memoria:** la memoria del plan la comparten los servicios de un proyecto (plan gratuito: 512 MB para una aplicación). Define el tamaño de un servicio en
  `figala.toml` (`size = "1gb"`).

## Cuánto tarda

La plantilla pasó a estar en producción desde una carpeta en unos 4.5 minutos con un build en frío (11-19).

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más comunes: la aplicación escucha en `localhost` en lugar de `0.0.0.0`, falta el script `start`, la
  ruta de la comprobación de estado no existe o falta una variable de tiempo de build.
- Registros: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
