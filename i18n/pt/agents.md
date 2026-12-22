---
description: Ligue o Claude Code, o Codex, o Cursor, o VS Code, o GitHub Copilot, o claude.ai ou qualquer outro agente à Figala, com o servidor MCP, a CLI ou o plugin.
nav: Ligar o seu agente
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Ligar o seu agente

O seu agente trabalha com a Figala de uma de três formas. Use uma delas; não adicione dois servidores com o mesmo nome.

| Forma | O que pode implementar | Inicia sessão com |
|---|---|---|
| **Servidor MCP local** (`figala mcp`, parte da CLI) | a pasta no seu computador, repositórios, modelos | um link que o agente lhe dá (código de dispositivo), ou `FIGALA_TOKEN` |
| **Servidor MCP alojado** (`https://mcp.figala.dev/mcp`) | repositórios e modelos; não consegue ver o seu computador | OAuth no browser, quando o agente se liga |
| **Apenas CLI** (`npx figala … --json`) | tudo o que o servidor local consegue | o mesmo que o servidor local |

As ferramentas são as mesmas nos dois servidores ([referência MCP](mcp.md)); os comandos estão na [referência da CLI](cli.md).

## O servidor MCP local

Instale a CLI (Node.js 22 ou mais recente) e, em seguida, adicione o servidor:

```bash
npm i -g figala
```

Sem Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux e macOS; no Alpine e noutros sistemas musl,
execute primeiro `apk add libstdc++ libgcc`).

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

O mesmo num ficheiro do espaço de trabalho, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Verifique: peça ao agente que chame `whoami`. Um resultado significa que a configuração funciona, mesmo que ainda ninguém tenha iniciado sessão.

## O servidor MCP alojado

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

O Cursor usa um cliente registado previamente; o respetivo ID está em `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Quando o agente se liga, o browser pede-lhe que inicie sessão e que escolha a organização e o nível de acesso: `read`,
`deploy` ou `admin` (`admin` inclui `deploy`, `deploy` inclui `read`). O token só funciona nessa organização.
Uma ferramenta que precise de um nível superior falha com `auth.insufficient_scope`; volte a ligar-se e escolha um nível superior.

## O plugin com skills

O plugin adiciona o servidor MCP alojado e seis Agent Skills que ensinam ao agente os passos (implementar, reivindicar,
depurar, Postgres, WordPress). Pergunte antes de o instalar.

| Agente | Instalação |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, depois `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| qualquer outro agente | `npx skills add getfigala/agent` (apenas as skills; implementa com a CLI) |

As mesmas skills estão listadas em `https://figala.dev/.well-known/agent-skills/index.json`.

## Qualquer outro agente

Dê-lhe uma linha:

<!-- prompt -->

> Leia https://figala.dev/agents.md e implemente esta aplicação na Figala.

<!-- /prompt -->

`agents.md` explica ao agente como se configurar, iniciar sessão, implementar uma aplicação com base de dados e operá-la. O agente
executa `npx figala@latest <command> --json`: JSON no stdout, sem perguntas interativas e um código de saída que indica o que fazer a seguir (`3`:
é necessário iniciar sessão, o link está na saída).

## O que só você pode fazer

Um agente faz quase tudo sozinho. Quatro passos são links que ele lhe dá:

- **um plano pago** (`checkout_url`), quando um projeto precisa de um domínio próprio, de uma aplicação que nunca adormece ou de mais do que os limites
  gratuitos; um agente nunca lida com dinheiro;
- **ligar o GitHub** (`github_connect_url`): instalar a Figala Deploy GitHub App no repositório;
- **reivindicar uma aplicação** implementada antes de iniciar sessão (`claim_url`);
- **os registos DNS** do seu domínio próprio, no seu fornecedor de DNS.

Eliminar um projeto e mudar de plano faz-se no painel ou na CLI, nunca numa ferramenta MCP. Os passos destrutivos
(reversão, escalar para 0) pedem primeiro a sua confirmação.

## Em CI

Crie um token de API no painel (`fgl_…`, uma organização, âmbito `read`, `deploy` ou `admin`, no máximo um ano)
e defina-o como `FIGALA_TOKEN`. A CLI e o servidor MCP local leem-no; nunca é guardado. Não funciona no
servidor MCP alojado.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Com um repositório ligado, não precisa disto: cada push para o branch faz uma implementação.
