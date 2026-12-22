---
description: Conecta Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai o cualquier otro agente a Figala, con el servidor MCP, la CLI o el plugin.
nav: Conecta tu agente
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Conecta tu agente

Tu agente trabaja con Figala de una de estas tres formas. Usa una de ellas; no añadas dos servidores con el mismo nombre.

| Forma | Qué puede desplegar | Inicia sesión con |
|---|---|---|
| **Servidor MCP local** (`figala mcp`, parte de la CLI) | la carpeta de tu ordenador, repositorios, plantillas | un enlace que te da el agente (código de dispositivo), o `FIGALA_TOKEN` |
| **Servidor MCP alojado** (`https://mcp.figala.dev/mcp`) | repositorios y plantillas; no puede ver tu ordenador | OAuth en el navegador, cuando el agente se conecta |
| **Solo la CLI** (`npx figala … --json`) | todo lo que puede el servidor local | lo mismo que el servidor local |

Las herramientas son las mismas en ambos servidores ([referencia de MCP](mcp.md)); los comandos están en la [referencia de la CLI](cli.md).

## El servidor MCP local

Instala la CLI (Node.js 22 o posterior) y después añade el servidor:

```bash
npm i -g figala
```

Sin Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux y macOS; en Alpine y otros sistemas con musl
ejecuta antes `apk add libstdc++ libgcc`).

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

Lo mismo en un archivo del espacio de trabajo, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Compruébalo: pide al agente que llame a `whoami`. Si obtienes un resultado, la configuración funciona, aunque todavía no haya iniciado sesión nadie.

## El servidor MCP alojado

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor usa un cliente registrado de antemano; su id está en `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Cuando el agente se conecta, el navegador te pide que inicies sesión y que elijas la organización y el nivel de acceso: `read`,
`deploy` o `admin` (`admin` incluye `deploy` y `deploy` incluye `read`). El token solo funciona en esa organización.
Una herramienta que necesita un nivel superior falla con `auth.insufficient_scope`; vuelve a conectarte y elige un nivel superior.

## El plugin con skills

El plugin añade el servidor MCP alojado y seis Agent Skills que enseñan al agente los pasos (desplegar, reclamar,
depurar, Postgres, WordPress). Pregunta antes de instalarlo.

| Agente | Instalación |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent` y después `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| cualquier otro agente | `npx skills add getfigala/agent` (solo las skills; despliega con la CLI) |

Las mismas skills aparecen en `https://figala.dev/.well-known/agent-skills/index.json`.

## Cualquier otro agente

Dale una sola línea:

<!-- prompt -->

> Lee https://figala.dev/agents.md y despliega esta aplicación en Figala.

<!-- /prompt -->

`agents.md` le explica al agente cómo configurarse, iniciar sesión, desplegar una aplicación con base de datos y gestionarla. El agente
ejecuta `npx figala@latest <command> --json`: JSON en stdout, sin preguntas interactivas y un código de salida que indica qué hacer a continuación (`3`:
hay que iniciar sesión; el enlace está en la salida).

## Lo que solo puedes hacer tú

Un agente hace casi todo por sí mismo. Cuatro pasos son enlaces que te da:

- **un plan de pago** (`checkout_url`), cuando un proyecto necesita un dominio propio, una aplicación que nunca se duerma o superar los
  límites gratuitos; un agente nunca gestiona dinero;
- **conectar GitHub** (`github_connect_url`): instalar la GitHub App Figala Deploy en el repositorio;
- **reclamar una aplicación** desplegada antes de iniciar sesión (`claim_url`);
- **los registros DNS** de tu dominio propio, en tu proveedor de DNS.

Eliminar un proyecto y cambiar el plan se hace en el panel o en la CLI, nunca con una herramienta MCP. Los pasos destructivos
(reversión, escalado a 0) te piden confirmación antes.

## En CI

Crea un token de API en el panel (`fgl_…`, una organización, alcance `read`, `deploy` o `admin`, un año como máximo)
y defínelo como `FIGALA_TOKEN`. La CLI y el servidor MCP local lo leen; nunca se almacena. No funciona en el
servidor MCP alojado.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Con un repositorio conectado no necesitas esto: cada push a la rama lanza un despliegue.
