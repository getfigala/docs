---
description: Conectați Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai sau orice alt agent la Figala, prin serverul MCP, CLI sau plugin.
nav: Conectați agentul
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Conectați agentul

Agentul dumneavoastră lucrează cu Figala în unul dintre trei moduri. Folosiți unul dintre ele; nu adăugați două servere cu același nume.

| Mod | Ce poate implementa | Se autentifică prin |
|---|---|---|
| **Server MCP local** (`figala mcp`, parte din CLI) | folderul de pe computerul dumneavoastră, depozite, șabloane | un link pe care vi-l dă agentul (cod de dispozitiv) sau `FIGALA_TOKEN` |
| **Server MCP găzduit** (`https://mcp.figala.dev/mcp`) | depozite și șabloane; nu vă poate vedea computerul | OAuth în browser, când agentul se conectează |
| **Doar CLI** (`npx figala … --json`) | tot ce poate și serverul local | la fel ca serverul local |

Instrumentele sunt aceleași pe ambele servere ([referința MCP](mcp.md)); comenzile se află în [referința CLI](cli.md).

## Serverul MCP local

Instalați CLI (Node.js 22 sau mai nou), apoi adăugați serverul:

```bash
npm i -g figala
```

Fără Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux și macOS; pe Alpine și pe alte sisteme musl
rulați mai întâi `apk add libstdc++ libgcc`).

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

Același lucru într-un fișier de spațiu de lucru, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Verificați: cereți agentului să apeleze `whoami`. Un rezultat înseamnă că configurarea funcționează, chiar dacă încă nu s-a autentificat nimeni.

## Serverul MCP găzduit

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor folosește un client înregistrat în prealabil; id-ul său se află în `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Când agentul se conectează, browserul vă cere să vă autentificați și să alegeți organizația și nivelul de acces: `read`,
`deploy` sau `admin` (`admin` include `deploy`, `deploy` include `read`). Tokenul funcționează numai în acea organizație.
Un instrument care are nevoie de un nivel mai înalt eșuează cu `auth.insufficient_scope`; conectați-vă din nou și alegeți un nivel mai înalt.

## Pluginul cu skilluri

Pluginul adaugă serverul MCP găzduit și șase Agent Skills care îi arată agentului pașii (implementarea, revendicarea,
depanarea, Postgres, WordPress). Întrebați înainte de a-l instala.

| Agent | Instalare |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, apoi `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| orice alt agent | `npx skills add getfigala/agent` (doar skillurile; implementează cu CLI) |

Aceleași skilluri sunt listate la `https://figala.dev/.well-known/agent-skills/index.json`.

## Orice alt agent

Dați-i un singur rând:

<!-- prompt -->

> Citește https://figala.dev/agents.md și implementează această aplicație pe Figala.

<!-- /prompt -->

`agents.md` îi spune agentului cum să se configureze, să se autentifice, să implementeze o aplicație cu bază de date și să o opereze. Agentul
rulează `npx figala@latest <command> --json`: JSON pe stdout, fără întrebări interactive și un cod de ieșire care spune ce urmează (`3`:
este necesară autentificarea, linkul se află în rezultat).

## Ce puteți face doar dumneavoastră

Un agent face aproape totul singur. Patru pași sunt linkuri pe care vi le dă:

- **un plan plătit** (`checkout_url`), când un proiect are nevoie de un domeniu propriu, de o aplicație care nu intră niciodată în repaus sau de mai mult decât
  limitele gratuite; banii nu sunt gestionați niciodată de un agent;
- **conectarea GitHub** (`github_connect_url`): instalarea aplicației GitHub Figala Deploy pe depozit;
- **revendicarea unei aplicații** implementate înainte de autentificare (`claim_url`);
- **înregistrările DNS** ale propriului domeniu, la furnizorul dumneavoastră de DNS.

Ștergerea unui proiect și schimbarea planului se fac din dashboard sau din CLI, niciodată printr-un instrument MCP. Pașii distructivi
(rollback, scalarea la 0) vă cer mai întâi confirmarea.

## În CI

Creați un token API în dashboard (`fgl_…`, o singură organizație, scope `read`, `deploy` sau `admin`, cel mult un an)
și setați-l ca `FIGALA_TOKEN`. CLI și serverul MCP local îl citesc; nu este stocat niciodată. Nu funcționează pe
serverul MCP găzduit.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Cu un depozit conectat nu aveți nevoie de acest lucru: fiecare push pe branch declanșează o implementare.
