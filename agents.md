---
description: Connect Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai or any other agent to Figala, with the MCP server, the CLI or the plugin.
updated: 2026-12-31
nav: Connect your agent
---

# Connect your agent

Your agent works with Figala in one of three ways. Use one of them; do not add two servers under the same name.

| Way | What it can deploy | Signs in with |
|---|---|---|
| **Local MCP server** (`figala mcp`, part of the CLI) | the folder on your computer, repositories, templates | a link the agent gives you (device code), or `FIGALA_TOKEN` |
| **Hosted MCP server** (`https://mcp.figala.dev/mcp`) | repositories and templates; it cannot see your computer | OAuth in the browser, when the agent connects |
| **CLI only** (`npx figala … --json`) | everything the local server can | the same as the local server |

The tools are the same on both servers ([MCP reference](mcp.md)); the commands are in the [CLI reference](cli.md).

## The local MCP server

Install the CLI (Node.js 22 or newer), then add the server:

```bash
npm i -g figala
```

Without Node.js: `curl -fsSL https://figala.dev/install.sh | sh` (Linux and macOS; on Alpine and other musl systems
run `apk add libstdc++ libgcc` first).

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

The same in a workspace file, `.vscode/mcp.json`:
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

#### Gemini CLI

```bash
gemini mcp add -s user figala figala mcp
```

<!-- /tabs -->

Any other client that starts local (stdio) servers: the command is `figala`, with the argument `mcp`.

Check it: ask the agent to call `whoami`. A result means the setup works, even if nobody is signed in yet.

## The hosted MCP server

**In Claude,** open [Figala in Claude's directory](https://claude.ai/directory/figala) and connect it. It works on the web, in
the desktop app and on the phone, and with the same Claude account the connector is in Claude Code too. On Team and
Enterprise plans an owner adds it for the organization first, then each member signs in.

**Anywhere else,** add the address of the server:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor uses a client registered in advance; its id is in `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai by hand

```text
Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

The hosted server has no dynamic client registration: a client identifies itself with a client metadata document, or with an
id registered in advance (Cursor). These clients rely on dynamic registration, so use the local server with them:

- **Gemini CLI** ([its docs](https://geminicli.com/docs/tools/mcp-server/)): `gemini mcp add -s user figala figala mcp`
- **Cline** ([its changelog, 4.1.7](https://github.com/cline/cline/blob/main/CHANGELOG.md)): the command `figala` with the argument `mcp`
- **mcp-remote** ([its README](https://github.com/geelen/mcp-remote#readme)): leave it out, and give your client `figala mcp` directly

When the agent connects, the browser asks you to sign in and to choose the organization and the access level: `read`,
`deploy` or `admin` (`admin` includes `deploy`, `deploy` includes `read`). The token works in that organization only.
A tool that needs a higher level fails with `auth.insufficient_scope`; reconnect and choose a higher level.

## The plugin with skills

The plugin adds the hosted MCP server and six Agent Skills that teach the agent the steps (deploying, debugging, Postgres,
WordPress, agency work). It runs nothing on your computer, so it deploys repositories and templates. Ask before you install it.

| Agent | Install |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, then `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| DeepSeek Harness (DSH) | `dsh plugin --profile web add github:getfigala/dsh-figala`; in DSH Desktop: **Plugins → Add plugin** |
| any other agent | `npx skills add https://figala.dev` (skills for the CLI, which also deploys a local folder) |

The [DSH plugin](https://github.com/getfigala/dsh-figala) has the skills for the CLI and the hosted server together, so it
deploys a local folder too.

The skills for the CLI are listed at `https://figala.dev/.well-known/agent-skills/index.json`.

For the work around hosting (design, a check before launch, migrations, payments, text) there is a second, free pack that
works with any host: [Craft skills for your agent](skills.md).

## Any other agent

Give it one line:

<!-- prompt -->

> Read https://figala.dev/agents.md and deploy this app to Figala.

<!-- /prompt -->

`agents.md` tells the agent how to set itself up, sign in, deploy an app with a database and operate it. The agent
runs `npx figala@latest <command> --json`: JSON on stdout, no prompts, and an exit code that says what to do next (`3`:
sign-in needed, the link is in the output).

## What only you can do

An agent does almost everything itself. Four steps are links it gives you:

- **a paid plan** (`checkout_url`), when a project needs its own domain, an app that never sleeps or more than the free
  limits; money is never handled by an agent;
- **connecting GitHub** (`github_connect_url`): installing the Figala Deploy GitHub App on the repository;
- **claiming an app** deployed before sign-in (`claim_url`);
- **the DNS records** of your own domain, at your DNS provider.

An agency's agent has more tools, for clients, documents and launches, and never writes to a client without your confirmation:
[Figala for Agencies](agencies.md#with-your-agent).

Deleting a project and changing the plan are in the dashboard or the CLI, never in an MCP tool. Destructive steps
(rollback, scaling to 0) ask you first.

## In CI

Create an API token in the dashboard (`fgl_…`, one organization, scope `read`, `deploy` or `admin`, at most one year)
and set it as `FIGALA_TOKEN`. The CLI and the local MCP server read it; it is never stored. It does not work on the
hosted MCP server. For a workflow, `deploy` on the one project is enough.

On GitHub, the [Deploy to Figala action](https://github.com/getfigala/deploy-action) uploads the folder, waits until the
new version is live, and gives its address to the next step:

```yaml .github/workflows/deploy.yml
- uses: actions/checkout@v7
- uses: getfigala/deploy-action@v1
  with:
    token: ${{ secrets.FIGALA_TOKEN }}
    project: my-app
```

Anywhere else, run the CLI:

```bash
FIGALA_TOKEN=… npx figala@latest deploy --project my-app --json
```

With a connected repository you do not need this: every push to the branch deploys.
