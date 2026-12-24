---
description: Despliega tu primera aplicación en Figala con tu agente o con un solo comando, incluso antes de tener una cuenta, y después reclámala.
nav: Despliega tu primera aplicación
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Despliega tu primera aplicación

<!-- box: fit -->

### Para qué sirve Figala

Aplicaciones completas: servicios web, workers en segundo plano, tareas cron, Postgres con restauración a un momento concreto, almacenamiento de archivos y correo
de la aplicación en un mismo proyecto, por un precio mensual fijo y con los datos en la UE (Núremberg). Tu agente puede hacerlo todo.

### Para qué no sirve

Trabajo con GPU y ejecución de modelos de IA, funciones en el edge, buzones de correo y newsletters. Una petición puede durar como máximo 125 segundos y
una subida puede ocupar como máximo 100 MB.

<!-- /box -->

Esta página te lleva hasta tu primera aplicación en producción. Hay dos caminos: la despliega tu agente o ejecutas un solo comando. Los dos
empiezan sin cuenta; al final recibes un enlace que pasa el proyecto a tu cuenta.

## 1. Conecta tu agente

El servidor MCP local forma parte del comando `figala`, así que instálalo primero (Node.js 22 o posterior):

```bash
npm i -g figala
```

Después añádelo a tu agente:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

El servidor alojado inicia sesión con OAuth en el navegador. No puede ver tu ordenador, así que despliega repositorios y
plantillas.

<!-- /tabs -->

Otros agentes y los plugins con skills: [Conecta tu agente](agents.md).

## 2. Pídele que despliegue

Abre la carpeta de la aplicación en tu agente y escribe:

<!-- prompt -->

> Sube esta aplicación a Figala.

<!-- /prompt -->

El agente lee la carpeta, escribe un `figala.toml` si la aplicación lo necesita y despliega. Si la aplicación necesita una base de datos,
la crea y le pasa a la aplicación su dirección como variable. El build empieza de inmediato, sin cuenta.

## 3. Reclama el proyecto

Al final, el agente te da un enlace para reclamar. Ábrelo, inicia sesión con GitHub, Google o correo electrónico, y el proyecto es tuyo.

1. **Abre el enlace.** Muestra lo que se ha desplegado: los servicios, la base de datos, la dirección.
2. **Inicia sesión o regístrate.** El proyecto pasa a tu organización personal como proyecto gratuito, en `<name>.figala.app`.
   No hace falta tarjeta; el dominio propio y una aplicación que nunca se duerme vienen con Pro.
3. **Listo.** Conecta GitHub y cada push se despliega.

Una aplicación desplegada antes de iniciar sesión te espera una hora; un enlace para reclamar funciona durante 15 minutos, y `figala claim` te da uno
nuevo. Más información: [Desplegar antes de iniciar sesión](claim.md).

## 4. Lo mismo sin agente

Desde la carpeta de la aplicación, sin instalar nada:

```bash
npx figala deploy
```

La CLI empaqueta la carpeta (sin `.git`, `node_modules`, `.env*` ni lo que excluye `.gitignore`), hace el build, espera
a que esté en producción e imprime la dirección. Todos los comandos tienen salida `--json`; cuando la ejecuta un agente o en CI, nunca hace
preguntas. Si hace falta iniciar sesión, termina con el código 3 y el enlace aparece en la salida.

## Límites para el primer día

| Qué | Límite | Qué hacer |
|---|---|---|
| Cuerpo de la petición | 100 MB | Sube los archivos grandes directamente al almacenamiento de archivos con una URL prefirmada. |
| Tiempo de respuesta | 125 s | La respuesta tiene que empezar antes de ese plazo; el trabajo más largo va en una tarea o en un worker. |
| Conexión en vivo | 30 s | SSE y WebSocket envían un heartbeat al menos con esa frecuencia. |
| Cookies bajo `figala.app` | no aisladas | Nunca pongas una cookie en el dominio padre; usa tu dominio propio para una aplicación sensible. |
| Secretos | no en el archivo | Las claves y las contraseñas son variables (`figala env set`), nunca van en `figala.toml`. |

Todos los límites, sin rodeos: [Límites](limits.md).

## Por dónde seguir

<!-- next -->

- [Frameworks](frameworks/README.md): Next.js, Nuxt, React Router, Nitro y Astro, con la configuración probada.
- [figala.toml](figala-toml.md): servicios, bases de datos y variables en un solo archivo.
- [Dominios propios](domains.md): los registros que tienes que configurar, por proveedor de DNS, con el dominio raíz (apex).

<!-- /next -->
