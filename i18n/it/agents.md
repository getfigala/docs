---
description: Collega Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai o qualsiasi altro agente a Figala, con il server MCP, la CLI o il plugin.
nav: Collega il tuo agente
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Collega il tuo agente

Il tuo agente lavora con Figala in uno di tre modi. Usane uno solo; non aggiungere due server con lo stesso nome.

| Modo | Cosa può distribuire | Accede con |
|---|---|---|
| **Server MCP locale** (`figala mcp`, parte della CLI) | la cartella sul tuo computer, repository, template | un link che ti fornisce l'agente (device code), oppure `FIGALA_TOKEN` |
| **Server MCP ospitato** (`https://mcp.figala.dev/mcp`) | repository e template; non può vedere il tuo computer | OAuth nel browser, quando l'agente si collega |
| **Solo CLI** (`npx figala … --json`) | tutto ciò che può il server locale | come il server locale |

Gli strumenti sono gli stessi su entrambi i server ([riferimento MCP](mcp.md)); i comandi sono nel [riferimento della CLI](cli.md).

## Il server MCP locale

Installa la CLI (Node.js 22 o successivo), poi aggiungi il server:

```bash
npm i -g figala
```

Senza Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux e macOS; su Alpine e altri sistemi musl
esegui prima `apk add libstdc++ libgcc`).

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

Lo stesso in un file del workspace, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Verifica: chiedi all'agente di chiamare `whoami`. Se ottieni un risultato, la configurazione funziona, anche se nessuno ha ancora effettuato l'accesso.

## Il server MCP ospitato

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor usa un client registrato in anticipo; il suo id si trova in `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Quando l'agente si collega, il browser ti chiede di accedere e di scegliere l'organizzazione e il livello di accesso: `read`,
`deploy` o `admin` (`admin` include `deploy`, `deploy` include `read`). Il token funziona solo in quell'organizzazione.
Uno strumento che richiede un livello più alto fallisce con `auth.insufficient_scope`; ricollegati e scegli un livello più alto.

## Il plugin con le skill

Il plugin aggiunge il server MCP ospitato e sei Agent Skills che insegnano all'agente i passaggi (deploy, rivendicazione,
debug, Postgres, WordPress). Chiedi prima di installarlo.

| Agente | Installazione |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, poi `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| qualsiasi altro agente | `npx skills add getfigala/agent` (solo le skill; distribuisce con la CLI) |

Le stesse skill sono elencate in `https://figala.dev/.well-known/agent-skills/index.json`.

## Qualsiasi altro agente

Dagli una sola riga:

<!-- prompt -->

> Leggi https://figala.dev/agents.md e distribuisci questa app su Figala.

<!-- /prompt -->

`agents.md` spiega all'agente come configurarsi, accedere, distribuire un'app con un database e gestirla. L'agente
esegue `npx figala@latest <command> --json`: JSON su stdout, nessuna richiesta interattiva e un codice di uscita che indica cosa fare dopo (`3`:
serve l'accesso, il link è nell'output).

## Cosa puoi fare solo tu

Un agente fa quasi tutto da solo. Quattro passaggi sono link che ti fornisce:

- **un piano a pagamento** (`checkout_url`), quando un progetto ha bisogno di un proprio dominio, di un'app che non va mai in sospensione o di superare i
  limiti gratuiti; il denaro non è mai gestito da un agente;
- **collegare GitHub** (`github_connect_url`): installare la GitHub App Figala Deploy sul repository;
- **rivendicare un'app** distribuita prima dell'accesso (`claim_url`);
- **i record DNS** del tuo dominio, presso il tuo provider DNS.

L'eliminazione di un progetto e il cambio di piano si trovano nella dashboard o nella CLI, mai in uno strumento MCP. I passaggi distruttivi
(rollback, scalare a 0) chiedono prima la tua conferma.

## In CI

Crea un token API nella dashboard (`fgl_…`, una sola organizzazione, scope `read`, `deploy` o `admin`, durata massima un anno)
e impostalo come `FIGALA_TOKEN`. La CLI e il server MCP locale lo leggono; non viene mai salvato. Non funziona sul
server MCP ospitato.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Con un repository collegato non ti serve: ogni push sul branch avvia un deployment.
