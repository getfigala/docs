---
description: Kösd be a Claude Code-ot, a Codexet, a Cursort, a VS Code-ot, a GitHub Copilotot, a claude.ai-t vagy bármely más ügynököt a Figalához, az MCP-szerverrel, a CLI-vel vagy a pluginnal.
nav: Ügynök bekötése
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Az ügynököd bekötése

Az ügynököd háromféleképpen dolgozhat a Figalával. Ezek közül egyet használj; ne adj hozzá két szervert ugyanazon a néven.

| Mód | Mit tud telepíteni | Belépés |
|---|---|---|
| **Helyi MCP-szerver** (`figala mcp`, a CLI része) | a gépeden lévő mappát, repókat, sablonokat | egy link, amelyet az ügynök ad neked (eszközkód), vagy a `FIGALA_TOKEN` |
| **Hosztolt MCP-szerver** (`https://mcp.figala.dev/mcp`) | repókat és sablonokat; a gépedet nem látja | OAuth a böngészőben, amikor az ügynök csatlakozik |
| **Csak CLI** (`npx figala … --json`) | mindent, amit a helyi szerver | ugyanúgy, mint a helyi szervernél |

Az eszközök mindkét szerveren ugyanazok ([MCP-referencia](mcp.md)); a parancsokat a [CLI-referencia](cli.md) tartalmazza.

## A helyi MCP-szerver

Tedd fel a CLI-t (Node.js 22 vagy újabb), majd add hozzá a szervert:

```bash
npm i -g figala
```

Node.js nélkül: `curl -fsSL https://figala.dev/install.sh | sh` (Linux és macOS; Alpine-on és más musl-alapú rendszereken
előbb futtasd ezt: `apk add libstdc++ libgcc`).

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

Ugyanez a munkaterület fájljában, a `.vscode/mcp.json` fájlban:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Ellenőrizd: kérd meg az ügynököt, hogy hívja meg a `whoami` eszközt. Ha kapsz eredményt, a beállítás működik, akkor is, ha még senki sincs belépve.

## A hosztolt MCP-szerver

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

A Cursor előre regisztrált klienst használ; ennek azonosítója a `https://figala.dev/agents.md` oldalon található.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Amikor az ügynök csatlakozik, a böngésző megkér, hogy lépj be, és válaszd ki a szervezetet és a hozzáférési szintet: `read`,
`deploy` vagy `admin` (az `admin` magában foglalja a `deploy` szintet, a `deploy` pedig a `read` szintet). A token csak abban a szervezetben működik.
Ha egy eszköznek magasabb szint kell, `auth.insufficient_scope` hibával áll le; ilyenkor csatlakozz újra, és válassz magasabb szintet.

## A plugin skillekkel

A plugin hozzáadja a hosztolt MCP-szervert és hat skillt (Agent Skills), amelyek megtanítják az ügynöknek a lépéseket (telepítés, átvétel,
hibakeresés, Postgres, WordPress). Feltelepítés előtt kérdezz rá.

| Ügynök | Feltelepítés |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, majd `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| bármely más ügynök | `npx skills add getfigala/agent` (csak a skillek; a telepítés a CLI-vel történik) |

Ugyanezeket a skilleket a `https://figala.dev/.well-known/agent-skills/index.json` cím is felsorolja.

## Bármely más ügynök

Adj neki egyetlen sort:

<!-- prompt -->

> Olvasd el a https://figala.dev/agents.md oldalt, és telepítsd ezt az appot a Figalára.

<!-- /prompt -->

Az `agents.md` leírja az ügynöknek, hogyan állítsa be magát, hogyan lépjen be, hogyan telepítsen egy appot adatbázissal, és hogyan üzemeltesse. Az ügynök
az `npx figala@latest <command> --json` parancsot futtatja: JSON a stdouton, nincsenek interaktív kérdések, és egy kilépési kód, amely megmondja, mi a következő lépés (`3`:
belépés szükséges, a link a kimenetben van).

## Amit csak te tehetsz meg

Az ügynök szinte mindent maga elvégez. Négy lépéshez linket ad neked:

- **fizetős csomag** (`checkout_url`), ha egy projektnek saját domain, soha el nem alvó app vagy az ingyenes
  korlátoknál több kell; pénzzel ügynök soha nem foglalkozik;
- **a GitHub bekötése** (`github_connect_url`): a Figala Deploy GitHub App feltelepítése a repóra;
- **egy app átvétele**, amelyet belépés előtt telepítettek (`claim_url`);
- **a DNS-rekordok** a saját domainedhez, a DNS-szolgáltatódnál.

Projektet törölni és csomagot váltani a vezérlőpulton vagy a CLI-ben lehet, MCP-eszközzel soha. Romboló lépéseknél
(visszaállítás, 0-ra skálázás) előbb megkérdeznek.

## CI-ban

Hozz létre egy API-tokent a vezérlőpulton (`fgl_…`, egy szervezet, `read`, `deploy` vagy `admin` hatókör, legfeljebb egy évre),
és állítsd be `FIGALA_TOKEN` néven. A CLI és a helyi MCP-szerver kiolvassa; sehol sem tárolódik. A
hosztolt MCP-szerveren nem működik.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Bekötött repóval erre nincs szükség: az ágra érkező minden push telepítést indít.
