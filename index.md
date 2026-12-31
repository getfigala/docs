---
description: Deploy your first app on Figala with your AI agent or one command, before you even have an account, then claim it.
updated: 2026-12-29
nav: Deploy your first app
---

# Deploy your first app

<!-- box: fit -->

### What Figala is for

Complete apps: web services, background workers, cron jobs, Postgres with point-in-time restore, file storage and app
email in one project, for a fixed monthly price, with the data in the EU (Nuremberg). Your AI agent can do all of it.

### What it is not for

GPU work and running AI models, edge functions, mailboxes and newsletters. A request can take at most 125 seconds and
an upload at most 100 MB.

<!-- /box -->

This page takes you to your first live app. There are two ways: your agent deploys it, or you run one command. Both
start without an account; at the end you get a link that puts the project into your account.

## 1. Connect your agent

The local MCP server is part of the `figala` command, so install it first (Node.js 22 or newer):

```bash
npm i -g figala
```

Then add it to your agent:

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

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

In Claude, open [Figala in the connector directory](https://claude.ai/directory/figala) and connect it. In ChatGPT, add a
connector with this address. The hosted server signs in with OAuth in the browser. It cannot see your computer, so it
deploys repositories and templates.

<!-- /tabs -->

Other agents and the plugins with skills: [Connect your agent](agents.md).

## 2. Ask it to deploy

Open the app's folder in your agent and write:

<!-- prompt -->

> Put this app on Figala.

<!-- /prompt -->

The agent reads the folder, writes a `figala.toml` if the app needs one, and deploys. If the app needs a database, it
creates one and gives the app its address as a variable. The build starts at once, without an account.

## 3. Claim the project

At the end the agent gives you a claim link. Open it, sign in with GitHub, Google or email, and the project is yours.

1. **Open the link.** It shows what was deployed: the services, the database, the address.
2. **Sign in or sign up.** The project moves to your personal organization as a free project, at `<name>.figala.app`.
   No card is needed; your own domain and an app that never sleeps come with Pro.
3. **Done.** Run `figala git connect owner/name` in the folder, and every push to GitHub deploys.

An app deployed before sign-in waits one hour for you; a claim link works for 15 minutes, and `figala claim` gives a new
one. More: [Deploy before sign-in](claim.md).

## 4. The same without an agent

From the app's folder, without installing anything:

```bash
npx figala@latest deploy
```

The CLI packs the folder (without `.git`, `node_modules`, `.env*` and what `.gitignore` excludes), builds it, waits
until it is live and prints the address. Every command has `--json` output; under an agent or in CI it never asks a
question. If sign-in is needed it exits with code 3 and the link is in the output.

## Limits for the first day

| What | Limit | What to do |
|---|---|---|
| Request body | 100 MB | Upload large files straight to file storage with a presigned URL. |
| Response time | 125 s | The response must start by then; longer work belongs in a job or a worker. |
| Live connection | 30 s | SSE and WebSocket send a heartbeat at least this often. |
| Cookies under `figala.app` | not isolated | Never set a cookie on the parent domain; use your own domain for a sensitive app. |
| Secrets | not in the file | Keys and passwords are variables (`figala env set`), never in `figala.toml`. |

All the limits, honestly: [Limits](limits.md).

## Where next

<!-- next -->

- [Frameworks](frameworks/README.md): Next.js, Nuxt, React Router, Nitro and Astro, with the tested configuration.
- [figala.toml](figala-toml.md): services, databases and variables in one file.
- [Custom domains](domains.md): the records to set, per DNS provider, with the apex domain.

<!-- /next -->
