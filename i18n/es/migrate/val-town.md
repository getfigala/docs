---
description: Traslada un val de Val Town a Figala antes del 10 de enero de 2027: obtén el código, sirve el manejador HTTP con Deno o Node, sustituye std/sqlite, std/blob y std/email, y convierte los vals cron en servicios cron.
nav: Desde Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Migrar desde Val Town

Val Town deja de ejecutar vals el 10 de enero de 2027; el código es de solo lectura desde el 10 de diciembre de 2026
([anuncio](https://blog.val.town/winding-down), 10 de noviembre de 2026). Un val se traslada a Figala como una pequeña aplicación de Deno o Node.
El manejador se queda como está; solo es nueva la línea que lo sirve.

## 1. Obtén el código

Clona cada val con la CLI `vt` de Val Town (`deno install -grAf jsr:@valtown/vt` y después `vt clone <val>`),
o usa su sincronización con GitHub. Las importaciones desde `https://esm.town/v/…` se cargan desde Val Town y dejan de funcionar con él: copia esos archivos
en el proyecto.

## 2. Sirve el manejador HTTP

El archivo HTTP de un val exporta una función de `Request` a `Response` (una aplicación de Hono exporta
`app.fetch`). Añade `main.ts` a su lado y un `deno.json` con una tarea de inicio:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Las importaciones `npm:` y `jsr:` funcionan igual que en Val Town. Despliega la carpeta con `figala deploy` (o con la subida desde el panel); el
build reconoce el `deno.json`. El propio Val Town recomienda Node a largo plazo: el equipo de Deno mantiene el runtime hasta octubre de 2027 y después
deja de desarrollarlo, mientras que Deno sigue siendo de código abierto ([anuncio](https://deno.com/blog/cloudflare)). El mismo manejador se ejecuta en Node con
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Sustituye la biblioteca estándar de Val Town

| En Val Town | En Figala |
|---|---|
| `std/sqlite` (libSQL) | una [base de datos Postgres](../databases.md), con el esquema reescrito para Postgres (un volcado de SQLite no se carga en Postgres tal cual); o el paquete `@libsql/client` con un archivo SQLite en un [volumen](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [almacenamiento de archivos](../storage.md) con cualquier cliente S3 |
| `std/email` (envío) | [correo de la aplicación](../email.md) por SMTP; la recepción de correo en una dirección (`@valtown.email`) no tiene equivalente en Figala |
| Vals cron | un servicio `cron` en [`figala.toml`](../figala-toml.md): la programación está en UTC, como en Val Town; llama al manejador desde el comando y guarda tú mismo `lastRunAt` si el val lo usaba |
| Variables de entorno | [variables](../variables.md) (`figala env set KEY=value`); `Deno.env.get` las lee |

## 4. Traslada la dirección

Una dirección `*.val.run` ya no se puede apuntar a otro sitio (las redirecciones de Val Town se podían configurar hasta el
10 de diciembre de 2026). Los webhooks y enlaces que la usan necesitan la dirección nueva; un dominio propio se traslada como
se describe en [Dominios propios](../domains.md). En el plan gratuito, la aplicación se suspende tras 15 minutos sin solicitudes y se reactiva con
la siguiente.

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en la carpeta del val clonado:

<!-- prompt -->

> Traslada este val de Val Town a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/val-town.md. Conserva el
> manejador, añade el archivo que lo sirve y figala.toml, despliega y dime qué direcciones tienen que cambiar.

<!-- /prompt -->

## Fuentes

Consultadas el 24 de diciembre de 2026:

- [Val Town cesa su actividad](https://blog.val.town/winding-down) (10 de noviembre de 2026), con las fechas
- [SQLite en la biblioteca estándar de Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [Deno se une a Cloudflare](https://deno.com/blog/cloudflare) (9 de octubre de 2026), sobre el futuro del runtime
