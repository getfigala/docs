---
description: Despliega una app de Next.js en Figala con PostgreSQL y Drizzle: el figala.toml probado, las migraciones, las variables, los límites y qué hacer cuando falla.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Desplegar Next.js en Figala

Figala ejecuta tu app de Next.js como un servidor en la UE, con una base de datos PostgreSQL opcional, dominios
propios y correo. Esta guía se comprobó con Next.js 16.4 el 2026-11-19.

## Desplegar

- **Desde tu carpeta:** `npx figala deploy` (la CLI empaqueta la carpeta sin `.env*`, `.git` y `node_modules`, hace el build
  y espera hasta que la app esté en producción). Sin cuenta, despliega igualmente y muestra un enlace para reclamar la app.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  despliega, y con el plan Pro cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la app en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy nextjs --repo my-app` crea tu repositorio a partir de la plantilla Next.js + Drizzle.

Figala hace el build con Railpack: detecta npm, pnpm, yarn o bun a partir del lockfile, la versión de Node a partir de `engines.node`,
y ejecuta `install`, `build` y `start` de `package.json`. La app debe escuchar en la variable `PORT`.

## Configuración

Un `figala.toml` opcional en la raíz del repositorio describe los servicios, la base de datos y las variables. El que
aparece a continuación es la configuración probada de la plantilla:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`next start` (el script `start` predeterminado) escucha en `PORT`; no hace falta `output: "standalone"`.

La comprobación de estado (`health`) debe responder 2xx cuando la app esté lista; hasta entonces no se dirige tráfico a la nueva versión.

## Next.js en Figala

- **Server Actions y despliegues:** Figala establece `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` una vez por servicio (la misma en
  cada build) y `NEXT_DEPLOYMENT_ID` por build, de modo que las Server Actions siguen funcionando entre despliegues e instancias.
- **Renderizado dinámico:** Next.js 16 renderiza de forma estática por defecto. Una página que lee la base de datos en el momento de la petición debe
  activarlo explícitamente, por ejemplo con `await connection()` de `next/server` antes de la consulta; si no, el build lee la
  base de datos una sola vez.
- **Imágenes:** `next/image` optimiza en el servidor (con sharp); las imágenes optimizadas cuentan para la memoria y el
  almacenamiento temporal de la app.
- **ISR con más de una instancia:** la caché predeterminada es por instancia. Con `replicas > 1` (en Business el valor predeterminado
  es 2) usa una caché compartida (un servicio Valkey y un gestor de caché), o establece `replicas = 1`.
- **Migraciones:** ponlas en `predeploy` (`npm run db:migrate` con Drizzle, `npx prisma migrate deploy` con Prisma):
  se ejecutan una vez por despliegue, con la nueva imagen, antes de que se cambie el tráfico; si fallan, la versión anterior sigue
  sirviendo.

## Variables de entorno

- Establécelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del estilo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto.
- Una variable nueva es un secreto (enmascarado, nunca se vuelve a mostrar) salvo que su nombre tenga un prefijo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); las variables con prefijo público también están disponibles en tiempo de build, por lo que cambiar una
  requiere un nuevo build (el resultado lo indica).

## Límites

- **Peticiones:** el cuerpo de una petición tiene como máximo 100 MB, y la respuesta debe empezar en un plazo de 125 segundos (el edge delante de
  Figala). Transmite el trabajo largo en streaming o ejecútalo como tarea puntual (`figala job run`).
- **Build:** cada build recibe 2 vCPU y 2 GiB de memoria. Un build muy grande (un bundle de administración grande, un monorepo) puede quedarse sin memoria;
  el fallo indica `build.oom`. Aligera el build o divídelo.
- **Sandbox:** las apps se ejecutan bajo gVisor. No están disponibles ICMP en bruto (ping) ni Docker dentro de la app.
- **Memoria:** la memoria del plan la comparten los servicios de un proyecto (plan gratuito: 512 MB para una app). Establece el tamaño de un servicio en
  `figala.toml` (`size = "1gb"`).

## Cuánto tarda

La plantilla (Next.js 16 + Drizzle + PostgreSQL) pasó a estar en producción desde una carpeta en 6 minutos con un build en frío (11-19); los builds posteriores reutilizan la caché.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más comunes: la app escucha en `localhost` en lugar de `0.0.0.0`, falta el script `start`, la
  ruta de la comprobación de estado no existe o falta una variable necesaria en tiempo de build.
- Registros: `figala logs --since 1h` (la app) y `figala logs --build` (el último build).
