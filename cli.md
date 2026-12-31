---
description: Every command and option of the figala CLI, with the exit codes and the environment variables.
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# CLI reference

The `figala` command, version 0.4.4. It is the same for people and for AI agents: with `--json` (the default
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

File storage: list it, browse, download and upload files, delete one (asks first, permanent); create it in figala.toml.

```text
figala buckets [list | files <name> [<folder>] | get <name> <key> | put <name> <file> [<key>] | delete <name> --yes]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--out <value>` | get: the file to write (default: the key's last part) |
| `--link` | get: only a download link, open for 15 minutes |
| `--force` | get: overwrite the file |
| `--cursor <value>` | files: next_cursor of the page before |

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
figala deploy [<folder>] [--project <p>] [--service <s>] [--env <environment>] [--plan free|pro] [--no-wait] [--timeout <s>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (created when missing) |
| `--service <value>` | only this service (default: every service of figala.toml that is built from the folder) |
| `--plan <value>` | plan of a new project (default free; pool in an organization on the Business plan) |
| `--env <value>` | the environment (default production; for example pr-12) |
| `--no-wait` | return once the deployment is queued |
| `--timeout <value>` | seconds to wait (default 2400) |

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

Deploy the live version again, without a build (new variables take effect); with nothing live yet, the last attempt.

```text
figala redeploy [--service <s>] [--predeploy "<command>"] [--no-wait]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--predeploy <value>` | set the command that runs before each new version goes live, for example the migration (none: take it away) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 2400) |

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
| `--timeout <value>` | seconds to wait (default 2400) |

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
| `--timeout <value>` | seconds to wait (default 2400) |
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
| `--timeout <value>` | seconds to wait (default 2400) |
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

Databases: create, status, query, connect and shell through a tunnel, backups, restore, swap or cancel, CA, pooler, public access, share with another project, delete.

```text
figala db [list | create | status [name] | query [name] "<sql>" | connect [name] [--port n] | shell [name] [-- client args] | backups | restore [--to <time>] | restores | swap <id> | cancel <id> | ca | pool on|off | public on|off | share --with <project> | shares | unshare --with <project> | delete <name>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--no-wait` | return without waiting |
| `--timeout <value>` | seconds to wait (default 2400) |
| `--env <value>` | environment name (default production) |
| `--name <value>` | create: the name (default db); share: the name the other project uses for it (default: this project's) |
| `--engine <value>` | create: postgres (default), mariadb or valkey |
| `--version <value>` | create: the major version |
| `--extension <value>` | create: an extension (repeatable) |
| `--param <value>` | query: the value of $1, $2, … (repeatable) |
| `--limit <value>` | query: at most this many rows |
| `--write` | query: a writing statement (admin; asks first) |
| `--restore <value>` | query: run it on the copy of a ready restore, before the swap |
| `--to <value>` | restore: the point in time (RFC 3339; Pro and up) |
| `--backup <value>` | restore: the id of a base backup (figala db backups); on the free plan this or the latest state |
| `--out <value>` | ca: the file (default <name>-ca.pem) |
| `--allow <value>` | public on: an allowed CIDR (repeatable) |
| `--with <value>` | share, unshare: the project that reads it (Postgres, read only; both projects on a paid plan) |
| `--port <value>` | connect: the local port (default: a free one) |
| `--show-password` | connect: print the password (always for a person at a terminal) |

## figala git

Connect a GitHub repository and build it; after that a push deploys. Without a project it creates one.

```text
figala git connect <owner/repo> [--branch <branch>] [--predeploy "<command>"] [--database | --no-database] [--no-deploy]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--service <value>` | service name (default: the primary one) |
| `--branch <value>` | the branch (default: the repository's default) |
| `--predeploy <value>` | the command that runs before each new version goes live, for example the migration (default for a new service: what the code shows; none: no command) |
| `--database` | create a Postgres database for it (default for a new service: when the code asks for one) |
| `--no-database` | no database, whatever the code shows |
| `--no-deploy` | only connect: the next push deploys |

## figala templates

Templates: list, or deploy one (direct templates at once; repository templates as a new GitHub repository); without a project it creates one.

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

## figala agency

Figala for Agencies: register, what needs doing, settings, your own site, revenue, tasks, reports, lead forms, files, export.

```text
figala agency [overview | register <name> | settings | own-site [<project> | none] | logo <image | none> | revenue | timeline | connections | disconnect <organization> | tasks [add <client> <title> | edit <id> | delete <id>] | reports [create | edit | send] | forms [add | edit | delete] | files [upload <file> | get <id> | delete <id>] | export]
```

| Option | Description |
|---|---|
| `--email <value>` | the email address |
| `--website <value>` | the website |
| `--country <value>` | two-letter country code |
| `--legal-name <value>` | the legal name in documents |
| `--address <value>` | the postal address in documents |
| `--tax-id <value>` | tax or VAT number in documents |
| `--name <value>` | settings, forms: the name |
| `--signer <value>` | settings: who signs for the agency |
| `--signer-title <value>` | settings: the signer's position |
| `--auto-reports <value>` | settings: on or off, the monthly reports go out without approval |
| `--client <value>` | the client's name, email or id |
| `--project <value>` | project slug or id (default: the linked one) |
| `--status <value>` | tasks: open, in_progress, done or declined; reports: draft, approved or skipped |
| `--title <value>` | tasks, forms: the title |
| `--body <value>` | tasks: details |
| `--reply <value>` | tasks: the answer the client reads |
| `--due <value>` | tasks: the deadline (YYYY-MM-DD) |
| `--visible <value>` | tasks: yes or no, the client sees it in the room |
| `--request` | tasks add: the client asked for it |
| `--all` | tasks: the finished ones too |
| `--month <value>` | reports: the month (YYYY-MM; default: the last one) |
| `--note <value>` | reports edit: your sentence at the top |
| `--intro <value>` | forms: the text under the title |
| `--button <value>` | forms: the button |
| `--thanks <value>` | forms: the message after sending |
| `--field <value>` | forms: phone\|company\|website\|budget=off\|optional\|required (repeatable) |
| `--enable` | forms edit: open the form |
| `--disable` | forms edit: close the form |
| `--limit <value>` | timeline: how many |
| `--cursor <value>` | timeline: next_cursor of the page before |
| `--out <value>` | export, files get: the file to write |
| `--force` | overwrite the file |

## figala clients

Agencies: the clients, their client rooms and their projects.

```text
figala clients [list | show <client> | add <name> | edit <client> | note <client> <text> | room <client> [--new | --open | --close] | delete <client> | restore <client> | projects [<project>] | new-project <client> <name> | assign <client> <project> | set-project <project> | unassign <project>]
```

| Option | Description |
|---|---|
| `--email <value>` | the email address |
| `--website <value>` | the website |
| `--country <value>` | two-letter country code |
| `--legal-name <value>` | the legal name in documents |
| `--address <value>` | the postal address in documents |
| `--tax-id <value>` | tax or VAT number in documents |
| `--name <value>` | edit: the client's name |
| `--contact <value>` | the person |
| `--phone <value>` | phone |
| `--stage <value>` | new, talking, proposal, contract, client or lost |
| `--lost-reason <value>` | with --stage lost: why |
| `--value <value>` | expected one-time value, net (1200) |
| `--monthly <value>` | expected monthly value, net (49.90) |
| `--currency <value>` | default EUR |
| `--next-step <value>` | what comes next |
| `--next-step-on <value>` | when (YYYY-MM-DD) |
| `--query <value>` (`-q`) | list: part of the name, the contact or the email |
| `--deleted` | list: the deleted ones |
| `--new` | room: a new link, the old one stops working |
| `--open` | room: open it |
| `--close` | room: close it |
| `--client <value>` | the client's name, email or id |
| `--slug <value>` | new-project: <slug>.figala.app (default: from the name) |
| `--due <value>` | the project's deadline (YYYY-MM-DD) |
| `--phase <value>` | projects: filter; set-project: building, review or approved |
| `--in-client-organization` | new-project: in the connected client's own organization |

## figala share

Agencies: name what is live as a version for the client, put an earlier one live, answer the comments.

```text
figala share "<name of the version>" [--note <text>] | list | present <number> | comments [--all] | comment <text> [--page /about] | reply <comment id> <text> | resolve <comment id> | reopen <comment id>
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--note <value>` | what changed; the client reads it |
| `--all` | comments: the resolved ones too |
| `--page <value>` | comment: the page it is about |
| `--version <value>` | comment, reply: the version's number |

## figala launch

Agencies: the checklist before the launch, and the invitation that hands the project over to the client (asks first).

```text
figala launch [check | send [--email <address>] [--message <text>] [--link-only] | cancel] [--project <p>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--email <value>` | send: who takes it over (default: the client's address) |
| `--message <value>` | send: a short message in the email |
| `--link-only` | send: no email, only the link |

## figala documents

Agencies: proposals and contracts from templates, sent for signature (asks first), with their PDF.

```text
figala documents [list | show <document> | templates [show <template> | save <name> --file <text.md> | delete <template>] | create --client <client> (--template <name> | --file <text.md> | --pdf <file.pdf>) | edit <document> | send <document> | remind <document> | void <document> | duplicate <document> | delete <document> | pdf <document> [--out <file>]]
```

| Option | Description |
|---|---|
| `--client <value>` | the client's name, email or id |
| `--project <value>` | the client's project it is about |
| `--template <value>` | create: the template's name or id |
| `--file <value>` | the text, a Markdown file |
| `--pdf <value>` | a PDF instead of a text |
| `--kind <value>` | proposal, contract or other |
| `--status <value>` | list: draft, sent, viewed, signed, accepted, declined, expired, void or open |
| `--title <value>` | the title |
| `--item <value>` | "Website=4500", "Care plan=120/month", "Page=300 x 4" (net; repeatable, replaces the items) |
| `--currency <value>` | default EUR |
| `--valid-until <value>` | the last day to sign (YYYY-MM-DD) |
| `--ends-on <value>` | when the contract ends (YYYY-MM-DD) |
| `--message <value>` | a short message in the email |
| `--signer <value>` | "Name <address>" (repeatable; default: the client's contact) |
| `--agency-signs` | the agency signs too |
| `--client-only` | only the client signs |
| `--link-only` | send: no email, only the link |
| `--out <value>` | pdf: the file to write |
| `--force` | pdf: overwrite the file |

## figala config

The project's live settings as figala.toml, or change them from a file (secret values are never in it).

```text
figala config [show | apply [<file>] [--dry-run]] [--project <p>]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--dry-run` | apply: only say what would change |

## figala transfer

Hand the project over to another organization or person (asks first): they get an email, and after they accept it is theirs, without downtime.

```text
figala transfer <organization|email> [--note <text>] --yes | figala transfer list | figala transfer cancel <id>
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--note <value>` | a short message in the email |

## figala notifications

Who hears about what: the channels (Slack, Discord, Telegram, email) and which event goes where.

```text
figala notifications [list | connect slack|discord --stdin | connect telegram [--group] | test <id> | remove <id> | on|off <event> --channel <id|email>]
```

| Option | Description |
|---|---|
| `--channel <value>` | on, off: a channel's id, its kind if there is one of it, or email |
| `--stdin` | connect: the webhook address from stdin |
| `--group` | connect telegram: a group instead of a private chat |

## figala usage

This month's build minutes, traffic, logs and app email against the limits, and the free plan's awake hours.

```text
figala usage
```

## figala billing

What the organization pays for, when it renews or ends, an unpaid invoice, and the page to pay, change or cancel (read only).

```text
figala billing
```

## figala members

Who is in the organization with which role, and the open invitations (changing them: in the dashboard).

```text
figala members
```

## figala pause

Pause a free project (asks first): the app and its database stop, the data stays, and one of the three free places is open again.

```text
figala pause [--project <p>] --yes
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |

## figala resume

Resume a paused free project (7 days without real traffic pause it): it runs again, and the command waits until its address answers.

```text
figala resume [--project <p>] [--no-wait]
```

| Option | Description |
|---|---|
| `--project <value>` | project slug or id (default: the linked one) |
| `--no-wait` | return at once, while the app is still starting |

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
| `--timeout <value>` | seconds to wait (default 2400) |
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
