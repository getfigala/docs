---
description: Every command and option of the figala CLI, with the exit codes and the environment variables.
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# CLI reference

The `figala` command, version 0.3.0. It is the same for people and for AI agents: with `--json` (the default
when an agent runs it) the result is JSON on stdout, messages go to stderr, and it never prompts without a person at a
terminal. `figala help --json` prints this page as JSON.

```bash
npx figala@latest <command> --json      # Node.js 22 or newer
curl -fsSL https://figala.dev/install.sh | sh
```

## Global options

| Option | Description |
|---|---|
| `--json` | JSON on stdout (the default for agents) |
| `--api <value>` | API address (default `https://api.figala.dev`, or FIGALA_API_URL) |
| `--org <value>` | organization id or slug for this call (or FIGALA_ORG) |
| `--no-input` | never prompt or open a browser |
| `--yes` (`-y`) | confirm a destructive step (an agent asks the user first) |
| `--help` (`-h`) | help for the command |
| `--version` (`-v`) | the version |

## Exit codes

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | error (the JSON error has code, next_step, retryable) |
| `2` | usage error |
| `3` | sign-in needed (next_step says how) |

A destructive step (rollback, delete, a writing query, scaling to 0) needs `--yes`. Without it an agent gets exit code
`2` with `confirmation_required`: it asks the user, then runs the command again with `--yes`.

## Environment variables

| Variable | Meaning |
|---|---|
| `FIGALA_TOKEN` | an fgl_ API token (CI), an OAuth access token, or an fsb_ sandbox token; never stored |
| `FIGALA_API_URL` | the API address |
| `FIGALA_ORG` | the organization |
| `FIGALA_OUTPUT` | text or json |
| `FIGALA_CONFIG_DIR` | where config.json and, without a keychain, credentials.json live |
| `FIGALA_NO_INPUT` | 1: never prompt |

## figala login

Sign in (device code; for an agent it prints a link for the user and exits with 3).

```text
figala login [--continue] [--with-token < token.txt] [--no-browser]
```

| Option | Description |
|---|---|
| `--continue` | wait for the approval of the sign-in started before |
| `--with-token` | read an fgl_ API token from stdin |
| `--no-browser` | do not open the browser |
| `--timeout <value>` | seconds to wait for the approval (default 900) |

## figala logout

Sign out and remove the stored credentials.

```text
figala logout
```

## figala whoami

Who is signed in, in which organization, with which scopes.

```text
figala whoami
```

## figala orgs

List the organizations, or set the default one.

```text
figala orgs [use <slug|id>]
```

## figala projects

List the organization's projects; delete one (asks first; restorable for 7 days), list and restore deleted ones, or erase one permanently.

```text
figala projects [delete <project> [--erase-now] --yes | deleted | restore <project> | erase <project> --yes]
```

| Option | Description |
|---|---|
| `--erase-now` | with delete: erase permanently at once, without the 7-day restore period |

## figala services

The project's services; delete one (asks first; restorable with its volume for 7 days), list and restore deleted ones.

```text
figala services [list | delete <name> --yes | deleted | restore <name>] [--env <environment>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--env <value>` | environment name (default: production) |

## figala buckets

File storage: list, delete (asks first, permanent); create it in figala.toml.

```text
figala buckets [list | delete <name> --yes]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |

## figala init

Write figala.toml from the folder's Docker Compose file, or from what the folder looks like (no API call).

```text
figala init [--name <name>] [--from <compose file>] [--force]
```

| Option | Description |
|---|---|
| `--name <value>` | project name (default: from package.json or the folder) |
| `--from <value>` | the Compose file to convert (default: compose.yaml or docker-compose.yml in the folder) |
| `--force` | overwrite figala.toml |

## figala link

Link this folder to a project.

```text
figala link [<project slug or id>]
```

## figala status

The project's services and their deployments (before sign-in: the sandbox).

```text
figala status [--project <p>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |

## figala deploy

Upload the folder, build and deploy it; waits until it is live (works without an account).

```text
figala deploy [<folder>] [--project <p>] [--service <s>] [--env <environment>] [--plan free|pro|business] [--no-wait] [--timeout <s>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (created when missing) |
| `--service <value>` | service name (default: the primary one) |
| `--plan <value>` | plan of a new project (default free; pool in a Studio or Agency organization) |
| `--env <value>` | the environment (default production; for example pr-12) |
| `--no-wait` | return once the deployment is queued |
| `--timeout <value>` | seconds to wait (default 900) |

## figala claim

The link for the user to claim a deployment made before sign-in.

```text
figala claim [--status | --wait] [--timeout <s>]
```

| Option | Description |
|---|---|
| `--status` | only the state (active, claimed, expired) |
| `--wait` | wait until the user claimed it |
| `--timeout <value>` | seconds to wait with --wait (default 900) |
| `--no-browser` | do not open the browser |

## figala logs

The service's log, or the build log with --build.

```text
figala logs [--service <s>] [--since 1h] [-q <text>] [--level <l>] [--limit <n>] [-f] | figala logs --build [<build id>] [-f]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id |
| `--service <value>` | service name (default: the primary one) |
| `--since <value>` | 30s, 15m, 2h, 7d or a date |
| `--query <value>` (`-q`) | lines containing this text |
| `--level <value>` | one level (error, warn, info, …) |
| `--limit <value>` | at most this many lines |
| `--follow` (`-f`) | follow; with --json one JSON object per line |
| `--build` | the build log (of the given build, or of the last deployment) |

## figala open

Open the app in the browser (agents and --print: only print the address).

```text
figala open [--project <p>] [--print]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id |
| `--print` | only print the address |

## figala env

Variables: list, set (secrets from stdin), unset, pull, push.

```text
figala env [list | set KEY=VALUE … | set KEY --stdin | unset KEY … | pull [file] | push [file]] [--plain | --secret] [--build] [--scope service|environment|project|org]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--scope <value>` | service (default), environment, project or org |
| `--env <value>` | environment name for --scope environment (default production) |
| `--secret` | secret (the default, except NEXT_PUBLIC_, VITE_ and other public prefixes): the value never comes back |
| `--plain` | not secret: the value can be read back and pulled |
| `--build` | also available at build time |
| `--stdin` | set: read the value from stdin |
| `--force` | pull: overwrite the file |

## figala deployments

The service's deployments, newest first.

```text
figala deployments [--service <s>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |

## figala redeploy

Deploy the live version again, without a build (new variables take effect).

```text
figala redeploy [--service <s>] [--no-wait]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 900) |

## figala rollback

Back to an earlier live deployment (default: the one before); asks first.

```text
figala rollback [<deployment id>] [--yes] [--no-wait]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 900) |

## figala restart

Restart with the same version, rolling.

```text
figala restart [--service <s>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |

## figala scale

Number of instances 0-10 (0 stops the service; asks first).

```text
figala scale <n> [--service <s>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |

## figala wp

WP-CLI on a Figala Sites (WordPress) service, in a one-off job.

```text
figala wp [--service <s>] [--timeout <s>] [--yes] -- <WP-CLI arguments>
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 900) |
| `--yes` | confirm installing a plugin from a URL or ZIP |

## figala job

One-off jobs with the live version's image and variables.

```text
figala job run [--timeout <s>] [--no-wait] -- <command…> | figala job list | figala job logs <id> [-f] | figala job status <id>
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 900) |
| `--follow` (`-f`) | logs: follow until the job ends |

## figala domains

Custom domains: add (prints the records to set), status, verify, mode, remove.

```text
figala domains [list | add <hostname> | status <h> | verify <h> | mode <h> redirect|serve | remove <h>] [--apex-mode m] [--migration]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--apex-mode <value>` | apex domain: cloudflare, redirect or serve |
| `--migration` | the domain still lives elsewhere: certificate before the switch |

## figala db

Databases: create, status, query, connect and shell through a tunnel, backups, restore and swap, CA, pooler, public access, delete.

```text
figala db [list | create | status [name] | query [name] "<sql>" | connect [name] [--port n] | shell [name] [-- client args] | backups | restore [--to <time>] | restores | swap <id> | ca | pool on|off | public on|off | delete <name>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 900) |
| `--env <value>` | environment name (default production) |
| `--name <value>` | create: the name (default db) |
| `--engine <value>` | create: postgres (default), mariadb or valkey |
| `--version <value>` | create: the major version |
| `--extension <value>` | create: an extension (repeatable) |
| `--param <value>` | query: the value of $1, $2, … (repeatable) |
| `--limit <value>` | query: at most this many rows |
| `--write` | query: a writing statement (admin; asks first) |
| `--to <value>` | restore: the point in time (RFC 3339; Pro and up) |
| `--backup <value>` | restore: the id of a base backup (figala db backups); on the free plan this or the latest state |
| `--out <value>` | ca: the file (default <name>-ca.pem) |
| `--allow <value>` | public on: an allowed CIDR (repeatable) |
| `--port <value>` | connect: the local port (default: a free one) |
| `--show-password` | connect: print the password (always for a person at a terminal) |

## figala git

Connect the service to a GitHub repository: a push deploys.

```text
figala git connect <owner/repo> [--branch <branch>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--branch <value>` | the branch (default: the repository's default) |

## figala templates

Templates: list, or deploy one (direct templates at once; repository templates as a new GitHub repository).

```text
figala templates [list | deploy <id> [--repo <name> [--owner <account>] [--public]]]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--repo <value>` | deploy, repository templates: the new repository's name |
| `--owner <value>` | deploy: the GitHub account |
| `--public` | deploy: a public repository (default private) |
| `--service-name <value>` | deploy: the service name (default web) |

## figala protection

Who can open the app: private to the organization (on) or public (off).

```text
figala protection [status | on | off] [--env <name>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--env <value>` | environment name (default: production) |

## figala previews

Pull request previews: list, approve a fork's, sleep, wake, protect.

```text
figala previews [list | approve <pr> | sleep <pr> | wake <pr> | protect [<pr>] none|password|figala_login [--stdin]]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--stdin` | protect password: read the password from stdin |

## figala resume

Resume a paused free project (7 days without real traffic pause it): it runs again and wakes now.

```text
figala resume [--project <p>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |

## figala rename

Change a free project's address (<name>.figala.app): the old one redirects for 30 days; once every 30 days.

```text
figala rename <name> [--project <p>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |

## figala check-name

Whether a name is free for a project and its address (<name>.figala.app).

```text
figala check-name <name>
```

## figala export

Export the whole project (EU Data Act): databases, volumes, files, variables.

```text
figala export [--download <dir>] [--no-wait] | figala export status <id> [--download <dir>] | figala export list
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 900) |
| `--download <value>` | save the parts into this folder |

## figala mcp

The local MCP server on stdio, for Claude Code, Codex, Cursor and VS Code (the tools of figala.dev/docs/mcp).

```text
figala mcp   (in the client's settings: command figala, args ["mcp"])
```

## figala run

Run a local command with the service's variables; the databases through local tunnels.

```text
figala run [--service <s>] [--no-tunnel] -- <command…>
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--no-tunnel` | keep the database addresses as they are (no tunnels) |

## figala mail

App email: status, enable, sending domains, SMTP credentials, log, stats, suppressions.

```text
figala mail [status | enable | disable | domains [add|status|remove <name>] | smtp [create|revoke <id>] | log | stats | suppressions [remove <address>]]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--recipient <value>` | log: one recipient |
| `--status <value>` | log: one status |
| `--limit <value>` | log, suppressions: at most this many |
| `--days <value>` | stats: this many days |
