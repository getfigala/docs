---
description: Despliega una aplicación SvelteKit con renderizado en el servidor en servidores de la UE: adapter-node, el figala.toml probado, form actions detrás del proxy, una base de datos PostgreSQL, límites y qué hacer cuando falla.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# Desplegar SvelteKit en Figala

Figala ejecuta tu aplicación SvelteKit como servidor Node en la UE, con base de datos PostgreSQL opcional, dominios propios y correo.
Esta guía se comprobó con SvelteKit 3.3 y adapter-node 6 en Node 24 el 2026-11-19.

El plan gratuito ejecuta una aplicación con su propio PostgreSQL sin tarjeta; la aplicación se suspende tras 15 minutos sin peticiones y se reactiva con
la siguiente. Pro cuesta 12 € al mes por proyecto sin IVA: sin suspensión, un dominio propio, restauración a cualquier segundo de los últimos 14 días
([precios](https://figala.dev/pricing.md)).

## Desplegar

- **Desde tu carpeta:** `npx figala deploy`. La CLI empaqueta la carpeta sin `.env*`, `.git` ni los paquetes instalados, hace el build y
  espera hasta que la aplicación está en producción. Sin una cuenta, la despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  se despliega y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que publique la aplicación en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy sveltekit --repo my-app`.

Figala hace el build con Railpack: detecta npm, pnpm, yarn o bun a partir del lockfile, la versión de Node a partir de `engines.node`,
y ejecuta `install` y `build` de `package.json`.

## Configuración

Este `figala.toml` en la raíz del repositorio es el que usa la plantilla:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación está lista; hasta entonces no se dirige tráfico a la nueva versión.
## SvelteKit en Figala

- **El adaptador:** `npm i -D @sveltejs/adapter-node`, y después pásalo al plugin en `vite.config.ts` (SvelteKit 3; en
  SvelteKit 2 va en `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  `adapter-auto` no genera un servidor para Figala, así que el build termina sin nada que iniciar.
- **Puerto y dirección:** el servidor generado lee `PORT` y escucha en `0.0.0.0` de forma predeterminada; no hay que configurar nada.
- **Form actions:** adapter-node toma la dirección de la cabecera `host` y asume `https`, lo cual es correcto detrás del proxy de
  Figala. Si ves "Cross-site POST form submissions are forbidden", define `ORIGIN` con la dirección completa de la aplicación.
- **La ruta de la comprobación de estado:** una ruta que responda 200, por ejemplo `src/routes/health/+server.ts` con
  `export const GET = () => new Response("ok");`.
- **Una base de datos:** añade `[databases.db]` con `engine = "postgres"`, define `DATABASE_URL = "${{db.DATABASE_URL}}"` en
  `[services.web.env]` y léela en el servidor. Las migraciones van en `predeploy`.
- **Un sitio estático** (adapter-static) no necesita servidor: despliégalo como [servicio estático](../figala-toml.md).

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del tipo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto. Más información: [Variables y secretos](../variables.md).
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público.
- Las variables `PUBLIC_` también se pasan al build, así que cambiar una requiere un nuevo build (el resultado lo indica).

## Cuánto tarda

La plantilla pasó a estar en producción desde una carpeta en menos de 5 minutos con un build en frío (287 segundos, 2026-11-19); los builds posteriores reutilizan la caché.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más comunes: el adaptador sigue siendo `adapter-auto`, falta el comando `start` o la ruta de la comprobación de estado no existe.
- Logs: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
- Los números a los que debe ajustarse toda aplicación (tamaño de las peticiones, memoria del build, el sandbox): [Límites](../limits.md).
