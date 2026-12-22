---
description: Koppel Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai of een andere agent aan Figala, met de MCP-server, de CLI of de plugin.
nav: Je agent koppelen
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Je agent koppelen

Je agent werkt op een van drie manieren met Figala. Gebruik er één; voeg geen twee servers met dezelfde naam toe.

| Manier | Wat het kan deployen | Inloggen met |
|---|---|---|
| **Lokale MCP-server** (`figala mcp`, onderdeel van de CLI) | de map op je computer, repository's, templates | een link die de agent je geeft (device code), of `FIGALA_TOKEN` |
| **Gehoste MCP-server** (`https://mcp.figala.dev/mcp`) | repository's en templates; hij kan je computer niet zien | OAuth in de browser, wanneer de agent verbinding maakt |
| **Alleen de CLI** (`npx figala … --json`) | alles wat de lokale server kan | hetzelfde als bij de lokale server |

De tools zijn op beide servers hetzelfde ([MCP-referentie](mcp.md)); de commando's staan in de [CLI-referentie](cli.md).

## De lokale MCP-server

Installeer de CLI (Node.js 22 of nieuwer) en voeg daarna de server toe:

```bash
npm i -g figala
```

Zonder Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux en macOS; op Alpine en andere musl-systemen
voer je eerst `apk add libstdc++ libgcc` uit).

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

Hetzelfde in een workspacebestand, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Controleer het: vraag de agent om `whoami` aan te roepen. Krijg je een resultaat, dan werkt de installatie, ook als nog niemand is ingelogd.

## De gehoste MCP-server

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor gebruikt een vooraf geregistreerde client; de id daarvan staat in `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Wanneer de agent verbinding maakt, vraagt de browser je om in te loggen en de organisatie en het toegangsniveau te kiezen: `read`,
`deploy` of `admin` (`admin` omvat `deploy`, `deploy` omvat `read`). Het token werkt alleen in die organisatie.
Een tool die een hoger niveau nodig heeft, mislukt met `auth.insufficient_scope`; koppel de agent opnieuw en kies een hoger niveau.

## De plugin met skills

De plugin voegt de gehoste MCP-server toe en zes Agent Skills die de agent de stappen leren (deployen, claimen,
debuggen, Postgres, WordPress). Vraag het eerst voordat je hem installeert.

| Agent | Installeren |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, daarna `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| elke andere agent | `npx skills add getfigala/agent` (alleen de skills; hij deployt met de CLI) |

Dezelfde skills staan op `https://figala.dev/.well-known/agent-skills/index.json`.

## Elke andere agent

Geef hem één regel:

<!-- prompt -->

> Lees https://figala.dev/agents.md en deploy deze app naar Figala.

<!-- /prompt -->

`agents.md` vertelt de agent hoe hij zichzelf instelt, inlogt, een app met een database deployt en die beheert. De agent
voert `npx figala@latest <command> --json` uit: JSON op stdout, geen prompts, en een exitcode die aangeeft wat de volgende stap is (`3`:
inloggen nodig, de link staat in de uitvoer).

## Wat alleen jij kunt doen

Een agent doet bijna alles zelf. Vier stappen zijn links die hij je geeft:

- **een betaald abonnement** (`checkout_url`), wanneer een project een eigen domein nodig heeft, een app die nooit slaapt of meer dan de gratis
  limieten; geld wordt nooit door een agent afgehandeld;
- **GitHub koppelen** (`github_connect_url`): de Figala Deploy GitHub App installeren op de repository;
- **een app claimen** die vóór het inloggen is gedeployd (`claim_url`);
- **de DNS-records** van je eigen domein, bij je DNS-provider.

Een project verwijderen en het abonnement wijzigen doe je in het dashboard of de CLI, nooit met een MCP-tool. Destructieve stappen
(rollback, schalen naar 0) vragen het je eerst.

## In CI

Maak een API-token aan in het dashboard (`fgl_…`, één organisatie, scope `read`, `deploy` of `admin`, maximaal één jaar)
en stel het in als `FIGALA_TOKEN`. De CLI en de lokale MCP-server lezen het; het wordt nooit opgeslagen. Het werkt niet op de
gehoste MCP-server.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Met een gekoppelde repository heb je dit niet nodig: elke push naar de branch deployt.
