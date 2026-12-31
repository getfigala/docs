---
description: The tools of the Figala MCP server, local (figala mcp) and hosted (https://mcp.figala.dev/mcp), with their parameters and scopes.
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# MCP reference

The Figala MCP server has two forms with the same tools. The **local** one is part of the CLI (`figala mcp`, stdio) and
can deploy the folder you are in; the **hosted** one is `https://mcp.figala.dev/mcp` (Streamable HTTP, OAuth in the
browser) and deploys repositories and templates. How to add either to your agent: [Connect your agent](agents.md).

The server's instructions to the model:

> Figala is a European app platform: these tools deploy apps with databases, domains and email, read logs and roll back. Start with whoami (locally: if nobody is signed in, deploy still works for a folder before sign-in, or login gives the user a link). Deployments are asynchronous: deploy returns deployment_id, then call deployment_status with wait_seconds 50 until it is live or failed; on failure call explain_failure and fix the code. Results never contain secrets. Paying, changing a plan and deleting a project, service or database are not tools: the result gives the user a link to the panel, deletion is in the CLI or the panel. A new project on the Pro plan needs the user's agreement (confirm). Errors carry next_step: follow it before asking the user.

## Scopes and confirmations

- **Scopes** (hosted server): `read` lists and reads, `deploy` changes services, variables and databases, `admin` creates
  projects and restores data. `admin` includes `deploy`, `deploy` includes `read`; the user chooses the level when
  connecting.
- **A person confirms** the destructive tools (rollback, scaling to 0, putting a preview to sleep) and approving a fork's
  preview. Paying, changing the plan and deleting a project, service or database are not tools: the result gives the user a
  link to the dashboard. `create_project` with the Pro plan asks first: with a live subscription the project goes on the next
  invoice.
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
| [`manage_project`](#manage_project) | Manage a project | `deploy` | both |

## whoami

The signed-in account, the organization and the scopes. Call it first: if nobody is signed in, the local server says so and login gives the user a link. With include it also answers what this month has used up (build minutes, traffic, logs, email, awake hours, against the limits) and what the organization pays for, when that renews or ends, and where to cancel.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `include` | array of `usage` \| `billing` | usage: this month against the plan's limits; billing: the subscription, read only (owner, admin or billing role) |

## login

Sign in this computer's Figala CLI with a device code. The first call returns a link and a code: show the link to the user and ask them to approve. Call login again after they did; it waits up to 30 seconds for the approval and then says signed_in or still pending.

Scope `read` · local server only · idempotent

## list_projects

The organization's projects with their address, plan and status; hint is there when a live app answers with an error on its address.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field and the ids. Default: `"concise"`. |

## project_status

One project: its environments and services with their addresses, the live deployment and the last deployment (with the failure code if it failed); stopped says why nothing runs when the whole project is paused or stopped. A live service whose address answers with an error has hint (what fails and the fix); last_restart says when and why the process stopped by itself (out of memory, an exit code) and how often in 24 hours; last_run is the last scheduled run of a cron service; security lists what the build scan found in the code.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field and the ids. Default: `"concise"`. |

## create_project

A new project with its production environment; the address is <slug>.figala.app. The default plan is free: no card, deploy right away. A paid plan needs a live subscription: without one the project is created on the free plan and the result has payment_required and checkout_url (the checkout moves this project to the requested plan): give that link to the user, no payment is taken here. With a live subscription a new Pro project goes on the next invoice, prorated: call it first without confirm, tell the user, then call again with confirm: true.

Scope `admin` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `name` (required) | string | Display name |
| `slug` | string | 3-24 characters [a-z0-9-], starts with a letter, no --; default: derived from the name |
| `plan` | `free` \| `pro` \| `pool` | Default: free (forever free, on <name>.figala.app), or pool in an organization on the Business plan (its projects share one pool) |
| `confirm` | boolean | plan pro: true after the user agreed to the paid plan |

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

Start a deployment and return at once with deployment_id; then poll deployment_status until live or failed (on failure, explain_failure). Sources: folder (local server only: the folder is packed without .env*, .git, node_modules and what .gitignore excludes; without service, every service that its figala.toml builds goes with it, listed in also), repo (the connected GitHub branch, built now; connect_git first), or template (from list_templates: a direct template deploys at once; a repository template creates a new GitHub repository). Locally without sign-in the folder deploys before sign-in: only the user can see it, and the result has claim_url for them.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `folder` | string | Local server only: the folder to deploy, relative to the working folder (default .) |
| `repo` | boolean | true: build the head of the service's connected GitHub branch |
| `ref` | string | With repo: another branch |
| `template` | string | A template id from list_templates: into an existing project (create_project makes one). A direct template deploys at once (no repository); a repository template creates a GitHub repository named repo_name |
| `repo_name` | string | With a repository template: the new repository's name |
| `redeploy` | boolean | true: deploy the live version again without a build, so changed variables take effect; with nothing live yet, the last attempt |
| `predeploy` | string | With redeploy or repo: set the command that runs before each new version goes live, for example the migration that makes the tables (none: take it away). For a folder it goes into figala.toml |
| `environment` | string | The environment of the service (default production; for example pr-12) |

## list_deployments

The service's deployments, newest first, with status, trigger and failure code; live marks the one serving now, with hint when its address answers with an error.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `limit` | integer | At most this many. Default: `10`. |

## deployment_status

One deployment: queued, building, migrating, starting, live, failed, cancelled, superseded or rolled_back; with failure.code when it failed, and with response_format detailed its transitions. While it is underway, pass wait_seconds 50: the call waits for the outcome, so there is no need to poll quickly. When the log shows that the app cannot be reached (it listens on localhost or on another port), hint says so within a minute: fix it and deploy again. When a new live app answers an error on its own address, first_answer has the status and what to fix.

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

Why a deployment failed, or why a live one answers with an error (it has a hint), and how to fix it: the code, the cause found in the build or runtime log, up to five evidence lines, and the fix steps.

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

Wake a sleeping preview or free production environment, as its first request would. A paused free project (7 days without real traffic) is resumed by this too. A free app cannot stay awake: always_awake true gets the checkout link of the Pro plan (402); so does waking after the account's 750 awake hours of the month are used up. The app needs some seconds to start; answers says whether its address already responds.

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
| `restore_id` | string | Look at the copy of a ready restore before the swap (the id from restore_database) |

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

Connect a GitHub repository: from then on a push to the branch deploys. In a project without a service it creates the service with the Postgres database and the migration command the code asks for, and starts the first build (deployment_id): no add_service before it. A service that never ran gets the same (then deploy with repo true); one that ran keeps its settings, and missing says what its code asks for and it does not have. If the Figala Deploy app cannot see the repository, the result has github_connect_url: the user installs the app there, then call again.

Scope `deploy` · local and hosted · idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `service` | string | Service name in the project, for example web (default: the primary service) |
| `repo` (required) | string | owner/name |
| `branch` | string |  |
| `predeploy` | string | The command that runs before each new version goes live, for example the migration (default for a new service: what the code shows; none: no command) |
| `database` | boolean | true: create a Postgres database, false: none (default for a new service: when the code asks for one) |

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

## manage_project

What has no tool of its own. Settings: read_config (the live figala.toml, no secret values), apply_config (toml; dry_run true only says what would change). Free project: pause (the app and database stop, the data stays), resume, rename (address; the old one redirects for 30 days). Handover: transfer (an organization's slug or an email gets an offer by email; after they accept, the project is theirs), transfers, cancel_transfer. Shared database: share_database (another project of the organization reads this project's Postgres, read only, both on a paid plan), shared_databases (who reads it, and what this project reads), unshare_database. File storage: files (one folder), file_link (download or upload address, 15 minutes). Notifications of the organization: notifications (channels, events), set_notification, connect_channel (telegram: a link for the user; Slack and Discord addresses are secret, so with the CLI or the panel), test_channel, remove_channel. members lists the people; changing them is for a signed-in person in the panel.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `read_config` \| `apply_config` \| `pause` \| `resume` \| `rename` \| `transfer` \| `transfers` \| `cancel_transfer` \| `share_database` \| `shared_databases` \| `unshare_database` \| `files` \| `file_link` \| `notifications` \| `set_notification` \| `connect_channel` \| `test_channel` \| `remove_channel` \| `members` |  |
| `project` | string | Project slug or id (list_projects shows them). Locally it defaults to the project linked to the folder (figala.toml or .figala). |
| `toml` | string | apply_config: the whole figala.toml |
| `dry_run` | boolean | apply_config: only say what would change |
| `address` | string | rename: the new name; gives <name>.figala.app |
| `to` | string | transfer: the receiver's organization slug or email |
| `note` | string | transfer: a short message in the email, without links |
| `transfer_id` | string | cancel_transfer: the id from transfers |
| `reader` | string | share_database, unshare_database: the project that reads it (slug or id) |
| `share_name` | string | share_database: the name it gets there (default: this project's) |
| `bucket` | string | files, file_link: the storage's name (default: the only one) |
| `folder` | string | files: the folder; default the root |
| `key` | string | file_link: the file's path |
| `upload` | boolean | file_link: an address to PUT the file to |
| `cursor` | string | files: next_cursor of the page before |
| `event` | string | set_notification: an event, for example deployment.failed |
| `channel` | string | email, a channel's id, or its kind if there is one of it |
| `enabled` | boolean | set_notification: true sends it there |
| `group` | boolean | connect_channel: a Telegram group instead of a private chat |

## Tools for agencies

An organization registered with [Figala for Agencies](agencies.md) also sees the tools below; everybody else keeps the short list.
The project tools above work on its clients' projects too. A tool that writes to a client by email shows the recipient and the content
first, and sends only with `confirm: true`.

The instructions the model gets in addition:

> This organization is an agency (Figala for Agencies): it builds for clients. agency_overview says what needs doing. The usual path: manage_client create, manage_client_project create, deploy into that project, share_version (give the user room_url for the client), fix the comments and resolve them, manage_document and send_document for the proposal and the contract, launch_project when the client approved. list_projects also lists the projects in connected client organizations (organization and client fields), and every project tool works on them. Emails to a client go out only with confirm: true: call without it first, show the user what goes to whom, and send what they agreed to. Text written for the client is read by the client: no internal remarks.

| Tool | What it does | Scope | Where |
|---|---|---|---|
| [`agency_overview`](#agency_overview) | Agency workspace | `read` | both |
| [`list_clients`](#list_clients) | Clients | `read` | both |
| [`list_client_projects`](#list_client_projects) | Client projects | `read` | both |
| [`list_documents`](#list_documents) | Documents | `read` | both |
| [`manage_client`](#manage_client) | Create or change a client | `deploy` | both |
| [`manage_client_project`](#manage_client_project) | Create or assign a client project | `deploy` | both |
| [`share_version`](#share_version) | Share or present a version | `deploy` | both |
| [`manage_comment`](#manage_comment) | Reply to or resolve a comment | `deploy` | both |
| [`manage_task`](#manage_task) | Tasks and client requests | `deploy` | both |
| [`manage_document`](#manage_document) | Write a document or a template | `deploy` | both |
| [`send_document`](#send_document) | Send a document for signature | `deploy` | both |
| [`launch_project`](#launch_project) | Hand a project over to the client | `admin` | both |
| [`manage_report`](#manage_report) | Monthly client reports | `deploy` | both |
| [`manage_form`](#manage_form) | Lead forms | `deploy` | both |
| [`manage_agency`](#manage_agency) | Agency settings | `admin` | both |

### agency_overview

The agency's workspace. overview (default): what needs doing, the board of clients by stage, the projects by phase, the monthly share. Other views: settings (profile, own site, limits), revenue (admin scope: the share per client and quarter), timeline (what happened), connections (client organizations the agency can work in), tasks (tasks and the clients' requests), reports, forms, files. Start here when the user asks what is going on.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `view` | `overview` \| `settings` \| `revenue` \| `timeline` \| `connections` \| `tasks` \| `reports` \| `forms` \| `files` | Default: `"overview"`. |
| `client` | string | Client: its name, email or id, or the slug of its organization |
| `project` | string | The client's project: its slug, name or id. Locally it defaults to the project linked to the folder. |
| `status` | `active` \| `open` \| `in_progress` \| `done` \| `declined` | tasks: the status; active (default) is open and in progress |
| `cursor` | string | timeline: next_cursor of the page before |
| `limit` | integer | timeline: how many. Default: `30`. |
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field. Default: `"concise"`. |

### list_clients

The agency's clients with stage, value, next step, projects and open items; or one client in full (pass client): contact data, the link of the client room, projects, documents, tasks, files, launches and the latest events.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `client` | string | One client in full: its name, email or id |
| `stage` | `new` \| `talking` \| `proposal` \| `contract` \| `client` \| `lost` |  |
| `query` | string | Part of the name, the contact or the email |
| `deleted` | boolean | true: the deleted ones, restorable for 30 days |
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field. Default: `"concise"`. |

### list_client_projects

The clients' projects with address, phase, latest version, open comments and last deployment; or one project in full (pass project): its versions, the client's comments, the launch checklist, tasks, documents and reports. Read a comment's body, page and pin here before you fix it.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `project` | string | One project in full: its slug, name or id |
| `client` | string | Client: its name, email or id, or the slug of its organization |
| `phase` | `building` \| `review` \| `approved` \| `launching` \| `live` |  |
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field. Default: `"concise"`. |

### list_documents

Proposals, contracts and other documents with their status and signers; or one document in full (pass document): the text, the items, what is still missing before it can go out, the link and the signing record. templates: true lists the templates (detailed: with their text) and the variables a text may use.

Scope `read` · local and hosted · read-only, idempotent

| Parameter | Type | Description |
|---|---|---|
| `document` | string | One document in full: its number, title or id |
| `client` | string | Client: its name, email or id, or the slug of its organization |
| `project` | string | Only this project's documents |
| `kind` | `proposal` \| `contract` \| `other` |  |
| `status` | `draft` \| `sent` \| `viewed` \| `signed` \| `accepted` \| `declined` \| `expired` \| `void` \| `open` | open: waiting for a signature |
| `templates` | boolean | true: the templates instead of the documents |
| `response_format` | `concise` \| `detailed` | concise: the essentials; detailed: every field. Default: `"concise"`. |

### manage_client

create a client (name is enough), update its data, stage, value or next step, add an internal note, make a new link for its client room (the old one stops working at once), delete it (restorable for 30 days) or restore it. Nothing here writes to the client.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `create` \| `update` \| `note` \| `new_room_link` \| `delete` \| `restore` |  |
| `client` | string | Every action but create: its name, email or id |
| `name` | string | create, update: company or person |
| `contact_name` | string or null | The person |
| `email` | string or null | Documents, invitations and reports go here |
| `phone` | string or null | Phone |
| `website` | string or null | Website |
| `legal_name` | string or null | The legal name in documents |
| `address` | string or null | The postal address in documents |
| `country` | string or null | Two-letter country code |
| `tax_id` | string or null | Tax or VAT number in documents |
| `stage` | `new` \| `talking` \| `proposal` \| `contract` \| `client` \| `lost` |  |
| `lost_reason` | string or null | With stage lost: why |
| `currency` | string | ISO 4217, default EUR |
| `value_once_cents` | integer or null | Expected one-time value, in cents (net) |
| `value_monthly_cents` | integer or null | Expected monthly value, in cents (net) |
| `next_step` | string or null | What comes next |
| `next_step_on` | string or null | When (YYYY-MM-DD; null clears it) |
| `room_enabled` | boolean | false closes the client room; the link stays the same |
| `note` | string | With note: the text; the client never sees it |

### manage_client_project

create a new project for a client (then deploy into it with its slug), assign an existing project to a client, update its phase or deadline, or unassign it (the project itself stays). Before the launch a project lives in the agency's organization. in_client_organization: true creates it in the organization of a connected client: on the free plan, or in the shared allowance of a Business organization (admin scope).

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `create` \| `assign` \| `update` \| `unassign` |  |
| `client` | string | create, assign: the client's name, email or id |
| `project` | string | The client's project: its slug, name or id. Locally it defaults to the project linked to the folder. |
| `name` | string | create: the display name |
| `slug` | string | create: 3-24 characters [a-z0-9-], the address is <slug>.figala.app; default: from the name |
| `phase` | `building` \| `review` \| `approved` | update: launching and live come from the launch itself |
| `due_on` | string or null | The deadline (YYYY-MM-DD; null clears it) |
| `in_client_organization` | boolean |  |

### share_version

share: name what is live now as a version; the client sees it in the client room, can comment on it, approve it or ask for changes. The result has room_url for the user to pass on; no email goes out. present: put an earlier version live again, without a build (migration_between: true means the database has changed since and does not go back).

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` | `share` \| `present` | Default: `"share"`. |
| `project` | string | The client's project: its slug, name or id. Locally it defaults to the project linked to the folder. |
| `name` | string | share: the name the client sees, for example Homepage, second round |
| `note` | string or null | share: what changed; the client reads it |
| `version` | string | present: the version's number or id |

### manage_comment

add a comment or a reply (reply_to) on a client's project: the client reads it in the room, so write it for the client; resolve a comment once the change is live, or reopen it. The comments and their ids are in list_client_projects with project.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `add` \| `resolve` \| `reopen` |  |
| `comment` | string | resolve, reopen: the comment's id |
| `project` | string | The client's project: its slug, name or id. Locally it defaults to the project linked to the folder. |
| `body` | string | add: the text |
| `reply_to` | string | add: the id of the comment it answers |
| `page_path` | string | add: the page it is about, starting with / |
| `version` | string | add: the version's number or id |

### manage_task

create, update or delete a task, or answer a client's request (update with status and reply: the client reads both). agency_overview with view tasks lists them with their ids.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `create` \| `update` \| `delete` |  |
| `task` | string | update, delete: the task's id |
| `client` | string | create: the client's name, email or id |
| `project` | string | The project it belongs to |
| `title` | string |  |
| `body` | string or null | Details |
| `kind` | `task` \| `request` | create: request if the client asked for it by phone or email |
| `status` | `open` \| `in_progress` \| `done` \| `declined` |  |
| `reply` | string or null | The answer the client reads |
| `client_visible` | boolean | The client sees the task in the room; a request is always visible |
| `due_on` | string or null | The deadline (YYYY-MM-DD; null clears it) |

### manage_document

create a draft from a template (list_documents with templates: true) or from your own Markdown, update a draft, duplicate a document, delete a draft; save_template, update_template and delete_template for the agency's own templates. The text is Markdown with variables such as {{client.legal_name}}, {{agency.name}} and {{price.monthly}}. The result's preview says what is missing. Nothing is sent: that is send_document. After sending, a document's text cannot change.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `create` \| `update` \| `duplicate` \| `delete` \| `save_template` \| `update_template` \| `delete_template` |  |
| `document` | string | update, duplicate, delete: its number, title or id |
| `client` | string | create: the client's name, email or id |
| `template` | string | create: the template to start from; update_template, delete_template: the template. Its name or id |
| `kind` | `proposal` \| `contract` \| `other` | Default: the template's kind. A proposal is accepted, the others are signed |
| `title` | string | The title; for a template its name |
| `body_md` | string | The text in Markdown; raw HTML is not allowed |
| `file` | string | Local server only, instead of a text: a PDF in the working folder |
| `project` | string | The project it is about: its slug, name or id |
| `items` | array of object | The priced items; {{price.items}}, {{price.once}} and {{price.monthly}} in the text come from these |
| `currency` | string |  |
| `valid_until` | string or null | Until when it can be signed or accepted (YYYY-MM-DD; null clears it) |
| `ends_on` | string or null | When the contract ends; the agency gets a reminder 30 days before (YYYY-MM-DD; null clears it) |
| `message` | string or null | A short message in the email |
| `agency_signs` | boolean | The agency signs too (default: on a contract) |
| `signers` | array of object | Who signs for the client; default: the client's contact |

### send_document

send a draft to the client for signature or acceptance (the text freezes), remind those who have not signed yet, or void a sent document that nobody has finished. It goes out by email from Figala in the agency's name; link_only: true makes only the link. Call it first without confirm, show the user the recipients and the title, then call again with confirm: true. If the agency signs too, the user signs in the dashboard after the client.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` | `send` \| `remind` \| `void` | Default: `"send"`. |
| `document` (required) | string | Document: its number, title or id |
| `signers` | array of object | Who signs for the client; default: the client's contact |
| `message` | string or null | A short message in the email |
| `link_only` | boolean | send: no email, only the link for the user to pass on |
| `confirm` | boolean | true: send it. Without it the result only shows what would go out and to whom; send only what the user agreed to. |

### launch_project

send the client the invitation to take over the finished project: the client opens it, chooses or creates a Figala organization, orders the Pro plan (a Business organization uses its shared allowance), and the project moves there with everything running. The agency keeps working on it and gets its share of the plan. Call it first without confirm: the result shows the recipient and what is still open on the checklist. cancel takes back an open invitation.

Scope `admin` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` | `send` \| `cancel` | Default: `"send"`. |
| `project` | string | The client's project: its slug, name or id. Locally it defaults to the project linked to the folder. |
| `email` | string | Who takes it over; default: the client's address |
| `message` | string or null | A short message in the email and on the page |
| `link_only` | boolean | No email, only the link for the user to pass on |
| `confirm` | boolean | true: send it. Without it the result only shows what would go out and to whom; send only what the user agreed to. |

### manage_report

create the monthly report of a project from measured data (deployments, uptime, requests, backups; what was not measured is listed as missing), update its note or status, or send it to the client by email. Call send first without confirm, then with confirm: true. agency_overview with view reports lists them.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `create` \| `update` \| `send` |  |
| `report` | string | update, send: the report's id; or pass project and month |
| `project` | string | The client's project: its slug, name or id. Locally it defaults to the project linked to the folder. |
| `month` | string | The month (YYYY-MM) |
| `note` | string or null | The agency's sentence at the top of the report |
| `status` | `draft` \| `approved` \| `skipped` | approved: checked, ready to send; skipped: it does not go out |
| `confirm` | boolean | true: send it. Without it the result only shows what would go out and to whom; send only what the user agreed to. |

### manage_form

create, update or delete a lead form: a ready page (url) and an HTML snippet (html) for any website. What visitors send becomes a client in the stage new. agency_overview with view forms lists them.

Scope `deploy` · local and hosted

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `create` \| `update` \| `delete` |  |
| `form` | string | update, delete: its name or id |
| `name` | string | For the agency; visitors do not see it |
| `title` | string | The heading |
| `intro` | string or null | The text under the heading |
| `button` | string |  |
| `thanks` | string | The message after sending |
| `fields` | object | Name, email and message are always there |
| `enabled` | boolean |  |

### manage_agency

update the agency's profile (what clients see and what documents contain), choose the project that is the agency's own site (it runs with the Pro limits free of charge under the agency terms), or end the connection with a client's organization: access and the share stop at once, the client's projects keep running. Closing the workspace is in the dashboard.

Scope `admin` · local and hosted · destructive, a person confirms every call

| Parameter | Type | Description |
|---|---|---|
| `action` (required) | `update` \| `own_site` \| `end_connection` |  |
| `name` | string | The name clients see |
| `website` | string or null | Website |
| `country` | string or null | Two-letter country code |
| `contact_email` | string | Replies from clients go here |
| `legal_name` | string or null | The legal name in documents |
| `address` | string or null | The postal address in documents |
| `tax_id` | string or null | Tax or VAT number in documents |
| `signer_name` | string or null | Who signs for the agency |
| `signer_title` | string or null | The signer's position |
| `reports_auto_send` | boolean | Send the monthly reports without approval |
| `project` | string,null | own_site: the project's slug or id; null: none |
| `organization` | string | end_connection: the slug of the client's organization (view connections lists them) |
