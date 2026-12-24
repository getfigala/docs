---
description: Qué envían la CLI de Figala y los servidores MCP, y qué no envían. Sin telemetría, sin identificador de instalación, sin informes de fallos; las cabeceras exactas, qué sale de tu carpeta en un despliegue y cuánto tiempo se conserva.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Qué envía la CLI

La CLI de Figala no tiene telemetría. No envía eventos de uso, ni identificador de instalación, ni informes de fallos, y no comprueba si hay actualizaciones. No hay
nada que desactivar.

Se conecta a `api.figala.dev` solo cuando un comando necesita la plataforma: `figala help` y `figala --version` no abren ninguna conexión
(medido con la versión 0.3.0 el 2026-12-24). Se conecta a otros destinos en dos casos: un despliegue desde una carpeta sube el paquete a la
dirección que da la API, y `figala db connect`, `figala db shell` y `figala run` abren un túnel a tu base de datos.

## Con cada petición

- Una cabecera `User-Agent`: la versión de la CLI, el sistema operativo y la versión de Node.js, por ejemplo `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Tu token, si has iniciado sesión, y la organización en la que trabajas.

El registro de conexiones (dirección IP, ruta, hora) se conserva 30 días, por seguridad y para la resolución de problemas.

## Con un despliegue desde una carpeta

- Los archivos de la carpeta, excepto los que excluyen `.gitignore` y `.figalaignore`. `.git`, `node_modules`, `.figala` y todos los archivos `.env*`
  se quedan siempre en tu ordenador.
- Sin una cuenta ([desplegar antes de iniciar sesión](claim.md)), también la versión de la CLI y el nombre del agente que la ejecuta, si el agente lo
  indica en una variable de entorno (`claude-code`, `codex`, `cursor`); si no, `figala-cli`. Junto con tu dirección IP, estos datos sirven para aplicar el
  límite diario, y se eliminan a los 30 días.

## Los servidores MCP

- **Local** (`figala mcp`): es la CLI, así que se aplica todo lo anterior. No envía tu conversación ni tus prompts; una llamada a una herramienta
  envía solo sus propios parámetros.
- **Alojado** (`mcp.figala.dev`): recibe las llamadas a herramientas que hace tu agente, con sus parámetros, y el nombre del cliente que
  has autorizado. No puede ver tu ordenador ni la conversación.

Los cambios que hace una persona o un agente quedan en el registro de auditoría de tu organización durante un año: qué persona o token, qué, cuándo y desde qué
dirección IP.

## En tu ordenador

- `.figala/` en el proyecto: a qué proyecto pertenece la carpeta. Antes de iniciar sesión, también el token de la aplicación temporal.
- El token de inicio de sesión, en el llavero del sistema; si no hay llavero, en un archivo que solo tú puedes leer.

El código fuente de la CLI y del servidor MCP local es público: [github.com/getfigala/cli](https://github.com/getfigala/cli). La lista completa
de los datos que tratamos está en el [aviso de privacidad](https://figala.dev/legal/privacy).
