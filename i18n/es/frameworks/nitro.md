---
description: Despliega un servidor Nitro en Figala: el figala.toml probado, una base de datos, variables, límites y qué hacer cuando falla.
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Desplegar Nitro en Figala

Figala ejecuta tu aplicación Nitro como un servidor en la UE, con una base de datos PostgreSQL opcional, dominios
propios y correo de la aplicación. Esta guía se comprobó con Nitro 2.13 el 2026-11-19.

## Desplegar

- **Desde tu carpeta:** `npx figala deploy` (la CLI empaqueta la carpeta sin `.env*`, `.git` ni `node_modules`, hace el build
  y espera hasta que la aplicación esté en producción). Sin cuenta, despliega igualmente e imprime un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  lanza un despliegue y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy nitro --repo my-app`.

Figala hace el build con Railpack: detecta npm, pnpm, yarn o bun a partir del lockfile y la versión de Node a partir de `engines.node`,
y ejecuta `install`, `build` y `start` de `package.json`. La aplicación debe escuchar en el puerto de la variable `PORT`.

## Configuración

Un `figala.toml` opcional en la raíz del repositorio describe los servicios, la base de datos y las variables. El
siguiente es la configuración probada de la plantilla:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Sin un preset, Nitro hace el build para `node-server`; el servidor es `.output/server/index.mjs`. Lee `PORT` y escucha en todas las interfaces; `HOST` es opcional (medido el 2026-11-19).

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación esté lista; hasta entonces no se dirige tráfico a la nueva versión.

## Nitro en Figala

- **No hace falta ningún preset de Figala:** la salida predeterminada `node-server` es lo que ejecuta Figala.
- **Almacenamiento:** `useStorage()` de Nitro con el driver de memoria predeterminado es por instancia y se pierde al reiniciar. Para los datos que
  deben persistir, usa la base de datos del proyecto (`DATABASE_URL`), el almacenamiento de archivos (`[buckets.<name>]` en `figala.toml`, las variables
  `S3_*`) o un servicio Valkey.
- **Tareas programadas:** prefiere un servicio cron de Figala (`type = "cron"`, `schedule`, `command`) al programador en proceso
  de Nitro cuando se ejecuta más de una instancia (en Business un servicio web ejecuta 2 por defecto).

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del estilo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto.
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar) salvo que su nombre tenga un prefijo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); las variables con prefijo público también están disponibles durante el build, así que cambiar una
  requiere un nuevo build (el resultado lo indica).

## Límites

- **Solicitudes:** el cuerpo de una solicitud puede ocupar 100 MB como máximo, y la respuesta debe empezar en un plazo de 125 segundos (el edge delante de
  Figala). Usa streaming para el trabajo largo o ejecútalo como tarea puntual (`figala job run`).
- **Build:** cada build dispone de 2 vCPU y 2 GiB de memoria. Un build muy grande (un bundle de administración grande, un monorepo) puede quedarse sin memoria;
  el fallo indica `build.oom`. Aligera el build o divídelo.
- **Sandbox:** las aplicaciones se ejecutan con gVisor. No están disponibles ICMP en bruto (ping) ni Docker dentro de la aplicación.
- **Memoria:** la memoria del plan la comparten los servicios de un proyecto (plan gratuito: 512 MB para una aplicación). Define el tamaño de un servicio en
  `figala.toml` (`size = "1gb"`).

## Cuánto tarda

La plantilla pasó a producción desde una carpeta en unos 4.5 minutos con un build en frío (11-19).

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más comunes: la aplicación escucha en `localhost` en lugar de `0.0.0.0`, falta el script `start`, la
  ruta de la comprobación de estado no existe o falta una variable necesaria durante el build.
- Registros: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
