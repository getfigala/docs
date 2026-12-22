---
description: Verbinden Sie Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai oder einen anderen Agenten mit Figala, über den MCP-Server, die CLI oder das Plugin.
nav: Ihren Agenten verbinden
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Ihren Agenten verbinden

Ihr Agent arbeitet auf einem von drei Wegen mit Figala. Nutzen Sie einen davon; fügen Sie nicht zwei Server unter demselben Namen hinzu.

| Weg | Was er bereitstellen kann | Anmeldung mit |
|---|---|---|
| **Lokaler MCP-Server** (`figala mcp`, Teil der CLI) | den Ordner auf Ihrem Computer, Repositorys, Vorlagen | einem Link, den Ihnen der Agent gibt (Device Code), oder `FIGALA_TOKEN` |
| **Gehosteter MCP-Server** (`https://mcp.figala.dev/mcp`) | Repositorys und Vorlagen; er kann Ihren Computer nicht sehen | OAuth im Browser, wenn sich der Agent verbindet |
| **Nur CLI** (`npx figala … --json`) | alles, was der lokale Server kann | wie beim lokalen Server |

Die Tools sind auf beiden Servern dieselben ([MCP-Referenz](mcp.md)); die Befehle stehen in der [CLI-Referenz](cli.md).

## Der lokale MCP-Server

Installieren Sie die CLI (Node.js 22 oder neuer) und fügen Sie dann den Server hinzu:

```bash
npm i -g figala
```

Ohne Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux und macOS; auf Alpine und anderen musl-Systemen
führen Sie zuerst `apk add libstdc++ libgcc` aus).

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

Dasselbe in einer Workspace-Datei, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Prüfen Sie die Einrichtung: Bitten Sie den Agenten, `whoami` aufzurufen. Ein Ergebnis bedeutet, dass die Einrichtung funktioniert, auch wenn noch niemand angemeldet ist.

## Der gehostete MCP-Server

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor verwendet einen vorab registrierten Client; seine ID steht in `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Wenn sich der Agent verbindet, fordert der Browser Sie auf, sich anzumelden und die Organisation sowie die Zugriffsstufe zu wählen: `read`,
`deploy` oder `admin` (`admin` schließt `deploy` ein, `deploy` schließt `read` ein). Das Token gilt nur in dieser Organisation.
Ein Tool, das eine höhere Stufe benötigt, schlägt mit `auth.insufficient_scope` fehl; verbinden Sie sich erneut und wählen Sie eine höhere Stufe.

## Das Plugin mit Skills

Das Plugin fügt den gehosteten MCP-Server und sechs Agent Skills hinzu, die dem Agenten die Schritte beibringen (Bereitstellen, Übernehmen,
Debugging, Postgres, WordPress). Fragen Sie nach, bevor Sie es installieren.

| Agent | Installation |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, dann `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| jeder andere Agent | `npx skills add getfigala/agent` (nur die Skills; er stellt mit der CLI bereit) |

Dieselben Skills sind unter `https://figala.dev/.well-known/agent-skills/index.json` aufgeführt.

## Jeder andere Agent

Geben Sie ihm eine Zeile:

<!-- prompt -->

> Lies https://figala.dev/agents.md und stelle diese App auf Figala bereit.

<!-- /prompt -->

`agents.md` erklärt dem Agenten, wie er sich einrichtet, sich anmeldet, eine App mit Datenbank bereitstellt und sie betreibt. Der Agent
führt `npx figala@latest <command> --json` aus: JSON auf stdout, keine Rückfragen und ein Exit-Code, der angibt, was als Nächstes zu tun ist (`3`:
Anmeldung erforderlich, der Link steht in der Ausgabe).

## Was nur Sie tun können

Ein Agent erledigt fast alles selbst. Vier Schritte sind Links, die er Ihnen gibt:

- **ein kostenpflichtiger Tarif** (`checkout_url`), wenn ein Projekt eine eigene Domain, eine App, die nie schläft, oder mehr als die kostenlosen
  Limits benötigt; Geld wird nie von einem Agenten abgewickelt;
- **GitHub verbinden** (`github_connect_url`): die Installation der Figala Deploy GitHub App im Repository;
- **eine App übernehmen**, die vor der Anmeldung bereitgestellt wurde (`claim_url`);
- **die DNS-Einträge** Ihrer eigenen Domain, bei Ihrem DNS-Anbieter.

Das Löschen eines Projekts und das Ändern des Tarifs erfolgen im Dashboard oder in der CLI, nie über ein MCP-Tool. Vor destruktiven Schritten
(Rollback, Skalieren auf 0) werden Sie zuerst gefragt.

## In CI

Erstellen Sie im Dashboard ein API-Token (`fgl_…`, eine Organisation, Scope `read`, `deploy` oder `admin`, höchstens ein Jahr gültig)
und setzen Sie es als `FIGALA_TOKEN`. Die CLI und der lokale MCP-Server lesen es; es wird nie gespeichert. Auf dem
gehosteten MCP-Server funktioniert es nicht.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Mit einem verbundenen Repository brauchen Sie das nicht: Jeder Push auf den Branch löst ein Deployment aus.
