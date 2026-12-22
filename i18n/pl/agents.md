---
description: Podłącz Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai lub dowolnego innego agenta do Figala za pomocą serwera MCP, CLI lub wtyczki.
nav: Podłącz swojego agenta
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Podłącz swojego agenta

Twój agent współpracuje z Figala na jeden z trzech sposobów. Użyj jednego z nich; nie dodawaj dwóch serwerów pod tą samą nazwą.

| Sposób | Co może wdrożyć | Logowanie |
|---|---|---|
| **Lokalny serwer MCP** (`figala mcp`, część CLI) | folder na twoim komputerze, repozytoria, szablony | link, który poda ci agent (kod urządzenia), lub `FIGALA_TOKEN` |
| **Hostowany serwer MCP** (`https://mcp.figala.dev/mcp`) | repozytoria i szablony; nie widzi twojego komputera | OAuth w przeglądarce, gdy agent się łączy |
| **Tylko CLI** (`npx figala … --json`) | wszystko to, co lokalny serwer | tak samo jak lokalny serwer |

Narzędzia są takie same na obu serwerach ([dokumentacja MCP](mcp.md)); polecenia znajdziesz w [dokumentacji CLI](cli.md).

## Lokalny serwer MCP

Zainstaluj CLI (Node.js 22 lub nowszy), a następnie dodaj serwer:

```bash
npm i -g figala
```

Bez Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux i macOS; w Alpine i innych systemach z musl
najpierw uruchom `apk add libstdc++ libgcc`).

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

To samo w pliku przestrzeni roboczej, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Sprawdź to: poproś agenta o wywołanie `whoami`. Jeśli zwróci wynik, konfiguracja działa, nawet jeśli nikt nie jest jeszcze zalogowany.

## Hostowany serwer MCP

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor korzysta z wcześniej zarejestrowanego klienta; jego identyfikator znajdziesz w `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Gdy agent się łączy, przeglądarka prosi cię o zalogowanie się oraz o wybór organizacji i poziomu dostępu: `read`,
`deploy` lub `admin` (`admin` obejmuje `deploy`, `deploy` obejmuje `read`). Token działa tylko w tej organizacji.
Narzędzie, które wymaga wyższego poziomu, kończy się błędem `auth.insufficient_scope`; połącz się ponownie i wybierz wyższy poziom.

## Wtyczka z umiejętnościami

Wtyczka dodaje hostowany serwer MCP i sześć umiejętności (Agent Skills), które uczą agenta kolejnych kroków (wdrażanie, przejmowanie,
debugowanie, Postgres, WordPress). Zapytaj, zanim ją zainstalujesz.

| Agent | Instalacja |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, a następnie `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| dowolny inny agent | `npx skills add getfigala/agent` (tylko umiejętności; wdraża za pomocą CLI) |

Te same umiejętności są wymienione pod adresem `https://figala.dev/.well-known/agent-skills/index.json`.

## Dowolny inny agent

Podaj mu jedną linijkę:

<!-- prompt -->

> Przeczytaj https://figala.dev/agents.md i wdróż tę aplikację na Figala.

<!-- /prompt -->

`agents.md` mówi agentowi, jak się skonfigurować, zalogować, wdrożyć aplikację z bazą danych i nią zarządzać. Agent
uruchamia `npx figala@latest <command> --json`: JSON na stdout, bez pytań, a kod wyjścia mówi, co zrobić dalej (`3`:
wymagane zalogowanie, link jest w wyniku).

## Co możesz zrobić tylko ty

Agent robi prawie wszystko sam. Cztery kroki to linki, które ci poda:

- **płatny plan** (`checkout_url`), gdy projekt potrzebuje własnej domeny, aplikacji, która nigdy nie usypia, lub więcej niż
  darmowe limity; agent nigdy nie obsługuje pieniędzy;
- **podłączenie konta GitHub** (`github_connect_url`): zainstalowanie GitHub App Figala Deploy w repozytorium;
- **przejęcie aplikacji** wdrożonej przed zalogowaniem (`claim_url`);
- **rekordy DNS** twojej własnej domeny, u twojego dostawcy DNS.

Usunięcie projektu i zmiana planu są dostępne w panelu lub w CLI, nigdy w narzędziu MCP. Przed krokami destrukcyjnymi
(wycofanie, skalowanie do 0) agent najpierw pyta cię o zgodę.

## W CI

Utwórz token API w panelu (`fgl_…`, jedna organizacja, zakres `read`, `deploy` lub `admin`, ważny maksymalnie rok)
i ustaw go jako `FIGALA_TOKEN`. CLI i lokalny serwer MCP go odczytują; nigdy nie jest zapisywany. Nie działa na
hostowanym serwerze MCP.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Przy podłączonym repozytorium nie jest to potrzebne: każdy push do gałęzi uruchamia wdrożenie.
