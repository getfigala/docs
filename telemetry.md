---
description: What the Figala CLI and the MCP servers send, and what they do not. No telemetry, no installation id, no crash reports; the exact headers, what leaves your folder on a deployment, and how long it is kept.
updated: 2026-12-24
---

# What the CLI sends

The Figala CLI has no telemetry. It sends no usage events, no installation id, no crash reports, and it does not check for updates. There is
nothing to switch off.

It connects to `api.figala.dev`, only when a command needs the platform: `figala help` and `figala --version` open no connection
(measured with version 0.3.0 on 2026-12-24). It connects elsewhere in two cases: a deployment from a folder uploads the package to the
address the API gives, and `figala db connect`, `figala db shell` and `figala run` open a tunnel to your database.

## With every request

- A `User-Agent` header: the CLI's version, the operating system and the version of Node.js, for example `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Your token, if you are signed in, and the organization you work in.

The connection log (IP address, path, time) is kept for 30 days, for security and troubleshooting.

## With a deployment from a folder

- The files of the folder, except what `.gitignore` and `.figalaignore` leave out. `.git`, `node_modules`, `.figala` and every `.env*` file
  always stay on your computer.
- Without an account ([deploy before sign-in](claim.md)), also the version of the CLI and the name of the agent that runs it, if the agent says
  so in an environment variable (`claude-code`, `codex`, `cursor`), otherwise `figala-cli`. Together with your IP address they enforce the
  daily limit, and they are deleted after 30 days.

## The MCP servers

- **Local** (`figala mcp`): it is the CLI, so everything above holds. It does not send your conversation or your prompts; a tool call
  sends only its own parameters.
- **Hosted** (`mcp.figala.dev`): it gets the tool calls that your agent makes, with their parameters, and the name of the client you
  allowed. It cannot see your computer or the conversation.

Changes made by a person or by an agent are in your organization's audit log for a year: which person or token, what, when, and from which
IP address.

## On your computer

- `.figala/` in the project: which project the folder belongs to. Before sign-in also the token of the temporary app.
- The sign-in token in the system's keychain; without a keychain in a file that only you can read.

The source of the CLI and of the local MCP server is public: [github.com/getfigala/cli](https://github.com/getfigala/cli). The full list
of the data we handle is in the [privacy notice](https://figala.dev/legal/privacy).
