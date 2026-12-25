---
description: The tools of the Figala MCP server, local (figala mcp) and hosted (https://mcp.figala.dev/mcp), with their parameters and scopes.
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# MCP reference

The Figala MCP server has two forms with the same tools. The **local** one is part of the CLI (`figala mcp`, stdio) and
can deploy the folder you are in; the **hosted** one is `https://mcp.figala.dev/mcp` (Streamable HTTP, OAuth in the
browser) and deploys repositories and templates. How to add either to your agent: [Connect your agent](agents.md).

The server's instructions to the model:

> Figala is a European app platform: these tools deploy apps with databases, domains and email, read logs and roll back. Start with whoami (locally: if nobody is signed in, deploy still works for a folder before sign-in, or login gives the user a link). Deployments are asynchronous: deploy returns deployment_id, then call deployment_status with wait_seconds 50 until it is live or failed; on failure call explain_failure and fix the code. Results never contain secrets. Money (plans, payment) and deleting are not tools: the result gives the user a link to the panel, deletion is in the CLI or the panel. Errors carry next_step: follow it before asking the user.

## Scopes and confirmations

- **Scopes** (hosted server): `read` lists and reads, `deploy` changes services, variables and databases, `admin` creates
  projects and restores data. `admin` includes `deploy`, `deploy` includes `read`; the user chooses the level when
  connecting.
- **A person confirms** the destructive tools (rollback, scaling to 0, putting a preview to sleep) and approving a fork's
  preview. Paying, changing the plan and deleting are not tools: the result gives the user a link to the dashboard.
- **Results never contain secrets**: variable values that are secret come back as `null`.

| Tool | What it does | Scope | Where |
|---|---|---|---|
| [`whoami`](#whoami) | Who am I | `read` | both |
| [`login`](#login) | Sign in | `read` | local |
| [`list_projects`](#list_projects) | List projects | `read` | both |
| [`project_status`](#project_status) | Project status | `read` | both |
| [`create_project`](#create_project) | Create a project | `admin` | both |
| [`validate_config`](#validate_config) | Validate figala.toml, or make one from Docker Compose | `read` | both |
| [`deploy`](#deploy) | Deploy | `deploy` | both |
| [`list_deployments`](#list_deployments) | List deployments | `read` | both |
| [`deployment_status`](#deployment_status) | Deployment status | `read` | both |
| [`logs`](#logs) | Read logs | `read` | both |
| [`explain_failure`](#explain_failure) | Explain a failure | `read` | both |
| [`add_service`](#add_service) | Add a service | `deploy` | both |
| [`restart_service`](#restart_service) | Restart a service | `deploy` | both |
| [`scale_service`](#scale_service) | Scale a service | `deploy` | both |
| [`sleep_environment`](#sleep_environment) | Put an environment to sleep | `deploy` | both |
| [`wake_environment`](#wake_environment) | Wake an environment | `deploy` | both |
| [`set_env`](#set_env) | Set variables | `deploy` | both |
| [`get_env`](#get_env) | Read variables | `read` | both |
| [`add_database`](#add_database) | Add a database | `deploy` | both |
| [`database_status`](#database_status) | Database status | `read` | both |
| [`restore_database`](#restore_database) | Restore a database | `admin` | both |
| [`query_database`](#query_database) | Query a database | `deploy` | both |
| [`add_bucket`](#add_bucket) | Add file storage | `deploy` | both |
| [`run_job`](#run_job) | Run a one-off job | `deploy` | both |
| [`wordpress`](#wordpress) | Run WP-CLI on a WordPress site | `deploy` | both |
| [`add_domain`](#add_domain) | Add a custom domain | `deploy` | both |
| [`domain_status`](#domain_status) | Domain status | `read` | both |
| [`connect_git`](#connect_git) | Connect a GitHub repository | `deploy` | both |
| [`list_previews`](#list_previews) | List previews | `read` | both |
| [`set_protection`](#set_protection) | Make an app private or public | `deploy` | both |
| [`approve_preview`](#approve_preview) | Approve a fork's preview | `deploy` | both |
| [`rollback`](#rollback) | Roll back | `deploy` | both |
| [`list_templates`](#list_templates) | List templates | `read` | both |
| [`export_project`](#export_project) | Export a project | `admin` | both |
| [`mail_setup`](#mail_setup) | Set up app email | `deploy` | both |
| [`create_smtp_credential`](#create_smtp_credential) | Create an SMTP credential | `admin` | both |
| [`mail_log`](#mail_log) | App email log | `read` | both |
| [`mail_suppressions`](#mail_suppressions) | Suppressed addresses | `read` | both |
| [`mail_dns_status`](#mail_dns_status) | Sending domain records | `read` | both |

## whoami

The signed-in account, the organization and the scopes. Call it first: if nobody is signed in, the local server says so and login gives the user a link.

Scope `read` · local and hosted · read-only, idempotent

## login

Sign in this computer's Figala CLI with a device code. The first call returns a link and a code: show the link to the user and ask them to approve. Call login again after they did; it waits up to 30 seconds for the approval and then says signed_in or still pending.

Scope `read` · local server only · idempotent

## list_projects

The organization's projects with their address, plan and status.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field and the ids. Default: `"concise"`. |

## project_status

One project: its environments and services with their addresses, the live deployment and the last deployment (with the failure code if it failed).

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field and the ids. Default: `"concise"`. |

## create_project

A new project with its production environment; the address is <slug>.figala.app. The default plan is free: no card, deploy right away. A paid plan needs a live subscription: without one the project is created on the free plan and the result has payment_required and checkout_url (the checkout moves this project to the requested plan): give that link to the user, money is never handled here.

Scope `admin` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `name` (required) | string | Display name |
| `slug` | string | 3-24 characters [a-z0-9-], starts with a letter, no --; default: derived from the name |
| `plan` | `free` \| `pro` \| `business` \| `pool` | Default: free (forever free, on <name>.figala.app), or pool in a Studio or Agency organization |

## validate_config

Check a figala.toml without deploying: every error at once, with the key path, line and column. Pass the text, or locally the folder that holds figala.toml. With compose (the text of a docker-compose.yml) it returns the matching figala.toml: containers as services, Postgres, MariaDB or Redis as the managed database, addresses and passwords as references, plus notes and the variables to set after the first deploy (set_after). Nothing is created.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `config` | string | The figala.toml text |
| `compose` | string | Instead of config: the text of a Docker Compose file to convert to figala.toml |
| `project` | string | With compose: the project name to write into figala.toml |
| `folder` | string | Local server only: the folder with figala.toml, relative to the working folder (default .) |

## deploy

Start a deployment and return at once with deployment_id; then poll deployment_status until live or failed (on failure, explain_failure). Sources: folder (local server only: the folder is packed without .env*, .git, node_modules and what .gitignore excludes), repo (the connected GitHub branch, built now; connect_git first), or template (from list_templates: a direct template deploys at once; a repository template creates a new GitHub repository). Locally without sign-in the folder deploys before sign-in: only the user can see it, and the result has claim_url for them.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `folder` | string | Local server only: the folder to deploy, relative to the working folder (default .) |
| `repo` | boolean | true: build the head of the service's connected GitHub branch |
| `ref` | string | With repo: another branch |
| `template` | string | A template id from list_templates: a direct template deploys into the project at once (no repository); a repository template creates a GitHub repository named repo_name |
| `repo_name` | string | With a repository template: the new repository's name |
| `redeploy` | boolean | true: deploy the live version again without a build, so changed variables take effect |
| `environment` | string | The environment of the service (default production; for example pr-12) |

## list_deployments

The service's deployments, newest first, with status, trigger and failure code; live marks the one serving now.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `limit` | integer | At most this many. Default: `10`. |

## deployment_status

One deployment: queued, building, migrating, starting, live, failed, cancelled, superseded or rolled_back; with failure.code when it failed, and with response_format detailed its transitions. While it is underway, pass wait_seconds 50: the call waits for the outcome, so there is no need to poll quickly.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `deployment_id` (required) | string | The id deploy or list_deployments returned |
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field and the ids. Default: `"concise"`. |
| `wait_seconds` | integer | Wait up to this long while the deployment is queued, building, migrating or starting (default 0) |

## logs

The service's runtime log (oldest line first), or with deployment_id the build log of that deployment. Narrow with since, query and level; for older lines pass next_cursor as cursor.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `deployment_id` | string | The build log of this deployment instead of the runtime log |
| `since` | string | 30s, 15m, 2h, 7d or an RFC 3339 time (default 1h) |
| `query` | string | Lines containing this text (case-insensitive) |
| `level` | string | One level, for example error |
| `limit` | integer | Default: `100`. |
| `cursor` | string | next_cursor of the previous call (older lines) |

## explain_failure

Why a deployment failed and how to fix it: the failure code, the cause found in the build or runtime log, up to five evidence lines, and the fix steps.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `deployment_id` (required) | string |  |

## add_service

A new service in the project: web, worker, cron (with schedule and start_command), static, or image (a ready image from a public registry, deployed at once).

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `name` (required) | string | 1-20 characters [a-z0-9-], starts with a letter |
| `type` | `web` \| `worker` \| `cron` \| `static` \| `image` | Default: `"web"`. |
| `start_command` | string | The start command (cron: the command it runs) |
| `cron_schedule` | string | For cron: 5-field schedule in UTC, for example 0 3 * * * |
| `image` | string | For image: the image reference, for example nginx:1.29 |
| `port` | integer |  |

## restart_service

Restart the service with the same version, rolling: the old instances stop after the new ones are ready.

Scope `deploy` · local and hosted · idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |

## scale_service

Set the number of instances (0-10) without a new deployment. 0 stops the service. The plan's limit applies.

Scope `deploy` · local and hosted · destructive, idempotent, a person confirms every call

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `replicas` (required) | integer |  |

## sleep_environment

Put a preview, or the production environment of a free project, to sleep: its apps go to 0 instances and its database hibernates; the first real request wakes it. A free app also sleeps by itself after 15 minutes without real traffic. Production on a paid plan is always awake.

Scope `deploy` · local and hosted · destructive, idempotent, a person confirms every call

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` (required) | string | The preview (for example pr-12) or production |

## wake_environment

Wake a sleeping preview or free production environment, as its first request would. A paused free project (7 days without real traffic) is resumed by this too. A free app cannot stay awake: always_awake true gets the checkout link of the Pro plan (402); so does waking after the account's 750 awake hours of the month are used up.

Scope `deploy` · local and hosted · idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` (required) | string | The preview (for example pr-12) or production |
| `always_awake` | boolean | keep it always awake: the Pro plan (on a free project the answer is the checkout link) |

## set_env

Set variables (merged; the others stay). A new variable is secret unless plain is true or it has a public prefix (NEXT_PUBLIC_, VITE_, …); values never come back. References: ${{db.DATABASE_URL}}, ${{<service>.PUBLIC_URL}}. The result says whether a redeploy or a rebuild is needed. Deleting a variable is not here (CLI or panel).

Scope `deploy` · local and hosted · idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `scope` | `service` \| `environment` \| `project` | Default: `"service"`. |
| `variables` (required) | object | KEY → value |
| `plain` | boolean | Not secret: the value can be read back |
| `build` | boolean | Also available at build time |

## get_env

The variables of a scope: the keys, the flags, and the values of the non-secret ones (a secret value never comes back).

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `scope` | `service` \| `environment` \| `project` | Default: `"service"`. |

## add_database

A new database in the environment, with the plan's size and daily backups: Postgres (default), or MariaDB or Valkey on Pro. The environment gets DATABASE_URL (Valkey: REDIS_URL) as a reference; redeploy the app. Returns at once; database_status shows when it is ready.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `name` | string | Default db; the reference is ${{<name>.DATABASE_URL}} |
| `engine` | `postgres` \| `mariadb` \| `valkey` | Default: `"postgres"`. |
| `version` | integer | postgres 17 or 18 (default 18), mariadb 12, valkey 9 |
| `extensions` | array of string | Postgres: pgvector, pg_trgm, citext, postgis and others |

## database_status

A database: status, engine, size, the reference variable, the pooler and the backups (the earliest restorable time). Never the password. While it is being created, pass wait_seconds 50: the call waits until it is ready.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `database` | string | Name or id (default: the only one) |
| `wait_seconds` | integer | Wait up to this long while the database is being created (default 0) |

## restore_database

Restore into a NEW cluster; the database keeps running until the user swaps in the panel or the CLI (figala db swap). Postgres on Pro and up: any minute since the first backup. On the free plan: the latest state or one of the daily backups of the last 3 days (backup_id from database_status); a point in time there gets 402 with the checkout link.

Scope `admin` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `database` | string |  |
| `target_time` | string | RFC 3339 time (default: the latest state) |
| `backup_id` | string | instead of target_time: the state at the end of this base backup (database_status lists the recent ones) |

## query_database

Run one read-only SQL statement on a Postgres database with parameters ($1, $2…): a read-only role in a read-only transaction, at most limit rows, 15 seconds. Writing is not possible here (the CLI's db query --write).

Scope `deploy` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `database` | string |  |
| `sql` (required) | string |  |
| `params` | array of string,number,boolean,null |  |
| `limit` | integer | Default: `50`. |

## add_bucket

A file storage bucket (S3-compatible, in the EU) for the project; the production environment gets the S3_* variables (names only here, never the key).

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `name` (required) | string |  |
| `public` | boolean | Public read (default private) |

## run_job

Run a command once with the image and variables of the service's live version (a seed, a migration): it waits up to wait_seconds and returns the log lines (secrets masked) and the exit code; if it is still running, call again with job_id.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `command` | string | The command (/bin/sh -c) |
| `job_id` | string | Keep waiting for this job instead of starting one |
| `timeout_seconds` | integer | The job's own limit (default 900) |
| `wait_seconds` | integer | How long this call waits (clients give up on a call after 60 seconds) Default: `45`. |

## wordpress

Run a WP-CLI command (developer.wordpress.org/cli/commands) in a Figala Sites (WordPress) service's container, with its database and files: content (post, term, menu, comment, media), plugins and themes, options, users, search-replace, export, cache, cron, core updates. args are the words after `wp`, for example ["post","list","--post_type=page","--format=json"]. Plugins' own commands work too (wp redis, wp wc, …). Not available: eval, shell, db, config, cli, package and password hashes (the site's secrets stay inside). It runs as a one-off job (usually 10-40 s) and returns the output with secrets masked; if it is still running, call again with job_id. A plugin from wordpress.org is checked first: a closed one is refused, a long unmaintained one is flagged. Installing a plugin from a URL or ZIP needs the user's confirmation. Before every change the site is backed up automatically (the database and the plugins and themes, the newest 10 kept): ["figala","backups"] lists them, ["figala","restore","--last"] or ["figala","restore","<id>"] undoes (it saves the current state first; it needs the user's confirmation, because changes since the backup, comments and orders too, are replaced). After a content change the edge cache of the site is purged by the site itself.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `args` | array of string | The WP-CLI arguments after `wp` (a page's content fits in one: at most 32 000 characters each) |
| `job_id` | string | Keep waiting for an earlier call that was still running |
| `timeout_seconds` | integer | The job's time limit. Default: `300`. |
| `wait_seconds` | integer | How long this call waits for the output (clients give up on a call after 60 seconds) Default: `45`. |

## add_domain

Attach a custom domain to a service: returns the DNS records the user sets at their DNS provider (the _figala TXT and a CNAME; for an apex domain the way that fits the provider), dns_url (the provider's DNS page) and, where the provider supports it, one_click_url: the user signs in there and approves the records. Then domain_status with check true. A <name>.figala.app hostname instead renames the free project's address (the old one redirects for 30 days; once every 30 days).

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `hostname` (required) | string |  |
| `apex_mode` | `cloudflare` \| `redirect` \| `serve` | Only for an apex domain |
| `migration` | boolean | The domain still serves elsewhere: certificate first, then the switch |

## domain_status

A domain's status with the reason and the records still to set; check true runs the DNS check now and waits up to 20 seconds for it.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `hostname` (required) | string | The hostname or the domain id |
| `check` | boolean |  |

## connect_git

Connect a service to a GitHub repository: a push to the branch deploys. If the Figala Deploy app cannot see the repository, the result has github_connect_url: the user installs the app there, then call again.

Scope `deploy` · local and hosted · idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `repo` (required) | string | owner/name |
| `branch` | string |  |

## list_previews

The project's pull request previews: status (awaiting_approval for a fork), sleeping, protection, title.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |

## set_protection

Who can open an environment's addresses: private (figala_login: only members of the project's organization, after Figala sign-in) or public (none). Templates whose first visitor becomes the admin (WordPress, Ghost, n8n, …) start private: when the user has finished the app's setup in the browser, make it public. A private production also works for an internal tool. Password protection for previews is in the CLI or the panel.

Scope `deploy` · local and hosted · idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `environment` | string | Environment name: production (default) or a preview such as pr-12 |
| `protection` (required) | `figala_login` \| `none` | figala_login: private to the organization; none: public |

## approve_preview

Approve the preview of a pull request from a fork: then its code builds and runs (without secrets). A person decides; it needs a signed-in user, not an API token.

Scope `deploy` · local and hosted · a person confirms every call

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `preview` (required) | string | The pull request number or the preview name, for example 12 or pr-12 |

## rollback

Roll the service back to an earlier live deployment (default: the one before the live one): image, settings and variables together, without a rebuild. The database does not roll back.

Scope `deploy` · local and hosted · destructive, idempotent, a person confirms every call

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `deployment_id` | string | The earlier deployment (list_deployments) |

## list_templates

The templates deploy can start from (template: <id>).

Scope `read` · local and hosted · read-only, idempotent

## export_project

Export the whole project (EU Data Act, free): database dumps, volumes, file list, variables with secrets, figala.toml. Returns export_id; call again with export_id for the status and, when ready, one-hour download links.

Scope `admin` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `export_id` | string | An earlier export: its status and parts instead of a new export |

## mail_setup

Turn app email on or off for the project (each service gets SMTP_URL), and optionally add a sending domain: the result has the domain's three CNAMEs for the user's DNS. Until a domain is active, mail goes from <name>@apps.figala.app to anyone (50 a day, 200 a month). Returns the status and the monthly limit.

Scope `deploy` · local and hosted · idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `enabled` | boolean |  |
| `domain` | string | The sending domain's root, for example shop.example |

## create_smtp_credential

A manual SMTP credential for a service. The password is not returned: services get ${{mail.SMTP_URL}} automatically; for outside use the user sees it once in the panel or the CLI (figala mail smtp create).

Scope `admin` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |

## mail_log

The sending log of the last 30 days, newest first: recipient, Message-ID, status (without subject and content).

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `recipient` | string |  |
| `status` | string |  |
| `limit` | integer | Default: `50`. |

## mail_suppressions

Addresses the gate refuses (bounced, complained). Removing one is not here (CLI or panel).

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `limit` | integer | Default: `50`. |

## mail_dns_status

A sending domain's state and its records (three CNAMEs and DMARC), each with what DNS shows now; while it is not active, dns_url and one_click_url for the user where available.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `domain` (required) | string | The sending domain's root |
