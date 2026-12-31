---
description: The error codes of the Figala API, CLI and MCP server, what each means and what to do next; the causes of a failed deployment.
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# Error codes

Every error of the API has the same shape, and the CLI (`--json`) and the MCP tools return the same fields:

```json
{
  "error": {
    "code": "project.not_found",
    "message": "No such project.",
    "next_step": "List the parent resource to get a valid id (GET /v1/projects, then GET /v1/projects/{id} for its environments and services).",
    "retryable": false,
    "docs": "https://figala.dev/docs/errors/project.not_found"
  }
}
```

- `code` is stable: `<resource>.<reason>`, in English. Build on it, never on the message.
- `next_step` says what to do; an agent follows it before asking the user. It is `null` when the message says enough.
- `retryable: true` means the same request can succeed later without a change (wait, with backoff).
- `docs` is a page for the code: `https://figala.dev/docs/errors/<code>`.

## Codes with a fixed next step

| Code | Next step |
|---|---|
| `address.free_only` | A paid project keeps its figala.app address: add a custom domain instead (`figala domains add`, or the add_domain tool). |
| `address.invalid_name` | Choose another name: GET /v1/names/check?project=<name> (or `figala check-name <name>`) says whether a name is free. |
| `address.name_taken` | Choose another name: GET /v1/names/check?project=<name> (or `figala check-name <name>`) says whether a name is free. |
| `address.too_soon` | The address of a project can change once every 30 days: keep the current one, or retry after retry_after. |
| `agency.code_required` | Ask for a code with POST /v1/public/agency/documents/{token}/code, then send it to /verify; the document opens for 12 hours. |
| `agency.daily_limit` | The workspace sent its emails for today: hand the private link over yourself, or retry after midnight (UTC). |
| `agency.email_unverified` | Ask the user to open the confirmation email from Figala, then retry. |
| `agency.limit_exceeded` | The chosen organization has no room for another project: make room in it, or choose another organization. |
| `agency.linked_elsewhere` | The client ends the other connection first (organization settings, Agency), then the invitation can be accepted. |
| `agency.no_live_deployment` | Deploy the project first and wait until it is live, then share the version. |
| `agency.not_allowed` | The client's organization decides this itself: ask the client. An agency reads, creates, changes and deploys the client's projects; members, payment, tokens and notifications stay with the client. |
| `agency.not_found` | List the parent to get a valid id: GET /v1/agency/clients, /v1/agency/projects, /v1/agency/documents or /v1/agency/tasks. |
| `agency.not_registered` | A signed-in user registers it first: the Agency page of the dashboard, `figala agency register`, or POST /v1/agency. It is free. An API token belongs to one organization: use the token of the agency's organization. |
| `agency.person_required` | Ask the user to do this in the Figala dashboard: signing needs a signed-in person. |
| `ai.budget_exhausted` | Use the rule-based explanation: GET /v1/deployments/{id}/explanation (the explain_failure tool). |
| `ai.monthly_limit` | The organization's AI explanations for this month are used up; the rule-based explanation (GET /v1/deployments/{id}/explanation) stays available, and the count resets on the 1st of the month (UTC). |
| `ai.provider_error` | Try again in a few minutes; the rule-based explanation (GET /v1/deployments/{id}/explanation) stays available. |
| `ai.unavailable` | Use the rule-based explanation: GET /v1/deployments/{id}/explanation (the explain_failure tool). |
| `auth.cross_origin` | Do it in the Figala dashboard itself; a script or an agent uses an API token (FIGALA_TOKEN) instead of the browser session. |
| `auth.forbidden` | Your role does not allow this: ask an owner or admin of the organization to do it or to change your role. |
| `auth.insufficient_scope` | Use a token with the required scope (admin includes deploy, deploy includes read): run `figala login`, or create a token in the dashboard. |
| `auth.invalid_token` | Sign in: run `figala login` (or set FIGALA_TOKEN to an API token), then retry. |
| `auth.platform_admin_required` | (the message says enough) |
| `auth.required` | Sign in: run `figala login` (or set FIGALA_TOKEN to an API token), then retry. |
| `auth.sandbox_not_allowed` | Sign in first: run `figala login` (or set FIGALA_TOKEN); signed-in deployments have no such limit. |
| `auth.session_required` | This needs the user's own signed-in session: ask the user to do it in the Figala dashboard. |
| `auth.token_not_allowed` | This needs the user's own signed-in session: ask the user to do it in the Figala dashboard. |
| `auth.two_factor_required` | The user turns on two-step sign-in on their account page (https://figala.dev/dashboard, account menu); after that the same request works. An organization can require it from every member. |
| `billing.payment_required` | Read reason and hint: usually the user opens the checkout_url (it moves the named project to Pro, or the organization to Business), then retry. A project on the free plan keeps running meanwhile. |
| `claim.invalid_code` | Ask the agent for a new claim link (POST /v1/sandbox/deployments/{id}/claim); a link lives 15 minutes. |
| `config.compose_invalid` | Send the text of a Docker Compose file (docker-compose.yml) with at least one service that runs your app; the message says what could not be read. |
| `config.invalid` | Fix figala.toml at each details[].path (line and column say where), check it with POST /v1/config/validate (the validate_config tool), then apply it again. |
| `deployment.not_failed` | Only a failed deployment can be explained; check its status with GET /v1/deployments/{id}. |
| `domain.edge_ips` | Attach the www address instead (`figala domains add www.<domain>`, or add_domain with it), and forward the bare domain to it at the DNS provider if they offer that. Or move the DNS to Cloudflare (free), then attach the bare domain. |
| `export.invalid_link` | Get new download links: `figala export status <id>`, GET /v1/exports/{id}, or the export in the panel. |
| `export.link_expired` | Get new download links: `figala export status <id>`, GET /v1/exports/{id}, or the export in the panel. |
| `github.not_configured` | GitHub is not available on Figala's side right now: deploy the folder instead, or retry later. |
| `github.not_linked` | The user signs in with GitHub: give them the github_signin_url, then retry. |
| `github.token_expired` | The user signs in with GitHub: give them the github_signin_url, then retry. |
| `github.unavailable` | GitHub did not answer: retry in a minute. Nothing was changed. |
| `github.user_required` | This needs the user's own signed-in session (the repository is created in their GitHub account): ask the user to do it in the dashboard, or use `figala login`. |
| `idempotency.in_progress` | Retry the same request with the same Idempotency-Key in a few seconds. |
| `idempotency.key_reused` | Use a new Idempotency-Key: this one belongs to a different request. |
| `job.no_live_deployment` | Deploy the service first (the deploy tool, or `figala deploy`), wait until it is live, then retry. |
| `mail.disabled` | Turn app email on first: the mail_setup tool, `figala mail enable`, or PATCH /v1/projects/{id}/mail with {"smtp": true}; then retry. |
| `org.not_selected` | Send the Figala-Org header with the organization id; GET /v1/me lists your organizations. |
| `org.on_hold` | Wait: new accounts like this one are checked, and the hold ends within two business days at the latest; free projects deploy after it. Nothing to fix in the code. A paid plan is not held; support@figala.dev can look at it sooner. |
| `preview.changed` | Read the new commit of the pull request (head_sha in GET /v1/projects/{id}), then approve again with that sha. |
| `project.name_invalid` | Choose another name: `figala deploy --project <name>`, `project` in figala.toml, or the name in the create_project tool. `figala check-name <name>`, or GET /v1/names/check?project=<name>, says whether a name is free. |
| `project.name_taken` | Choose another name: `figala deploy --project <name>`, `project` in figala.toml, or the name in the create_project tool. `figala check-name <name>`, or GET /v1/names/check?project=<name>, says whether a name is free. |
| `project.not_empty` | Connect the repository to the existing service (PUT /v1/services/{id}/source), or use an empty project. |
| `project.plan_mismatch` | Leave out plan: the project then gets the one that fits the organization (free, or the shared pool of a Business organization). |
| `query.sql_error` | Fix the statement as the message says; position is the character in the SQL where the database stopped. |
| `query.timeout` | The same query will time out again: ask for less (WHERE, LIMIT, an index; `explain` shows the plan), or give it more time with timeout_seconds (at most 60). Longer work runs as a one-off job: `figala job run`, or the run_job tool. |
| `request.invalid` | Fix the request as the message says; the schema is in GET /v1/openapi.json. |
| `request.invalid_body` | Fix the request as the message says; the schema is in GET /v1/openapi.json. |
| `request.invalid_cursor` | Use the next_cursor value of the previous response, or omit cursor to start from the first page. |
| `request.invalid_form` | Fix the request as the message says; the schema is in GET /v1/openapi.json. |
| `request.invalid_json` | Fix the request as the message says; the schema is in GET /v1/openapi.json. |
| `sandbox.daily_limit` | Sign in: run `figala login` (or set FIGALA_TOKEN); signed-in deployments have no such limit. The folder's own app can still be deployed again. Without sign-in a new app is possible after retry_after. |
| `sandbox.expired` | Deploy again; an unclaimed deployment lives 1 hour. |
| `sandbox.no_capacity` | Sign in first: run `figala login` (or set FIGALA_TOKEN); signed-in deployments have no such limit. |
| `sandbox.upload_limit` | Sign in first: run `figala login` (or set FIGALA_TOKEN); signed-in deployments have no such limit. |
| `service.not_running` | Deploy the service first (the deploy tool, or `figala deploy`), wait until it is live, then retry. |
| `source.invalid_root_dir` | Give a folder inside the repository, for example apps/web, or omit root_dir for the root. |
| `source.not_connected` | Connect a GitHub repository to the service first (`figala git connect`, the connect_git tool, or PUT /v1/services/{id}/source), or deploy the folder instead. |
| `source.ref_not_found` | Use an existing branch of the connected repository, or omit ref to build its default branch. |
| `source.repo_empty` | Push the first commit to the repository, then retry the same request: the project is still empty. |
| `source.repo_not_found` | The user installs the Figala Deploy GitHub App on the repository: give them the github_connect_url, then retry. |
| `source.too_large` | Leave out build output, data and media with .figalaignore (it works like .gitignore), then deploy again. The limit is 100 MB packed and 1 GB unpacked. |
| `template.invalid_repo_name` | Choose a repository name of letters, digits, dot, hyphen and underscore (at most 100 characters), then call again with that repo_name. |
| `template.project_in_use` | Nothing changed. Put the template into a new project: `figala templates deploy <template> --project <new name>` creates it; over MCP create_project, then deploy with the template; in the API POST /v1/projects, then this request with its id. |
| `upload.too_large` | Leave out build output, data and media with .figalaignore (it works like .gitignore), then deploy again. The limit is 100 MB packed and 1 GB unpacked. |

## Reasons

The second part of a code says what happened, whatever the resource is (`domain.not_found`, `service.not_found`).

| Reason | Meaning |
|---|---|
| `action_exists` | The same action is already open for this resource. |
| `already_exists` | It already exists. |
| `already_granted` | It was already granted. |
| `asleep` | The project is paused, or the environment is asleep. |
| `billing_not_configured` | Billing is not set up for this organization yet. |
| `binding_not_allowed` | This binding is not allowed here. |
| `blocked_by_abuse_action` | An abuse action is active on it; it is lifted after the review (see the statement of reasons, or write to legal@figala.dev). |
| `budget_exhausted` | The platform-wide monthly budget for this feature is used up; it resumes on the 1st of next month (UTC). |
| `business_only` | In this country Figala sells only to registered companies. The free plan works for everyone. |
| `busy` | It is busy. |
| `ca_not_ready` | The certificate authority of the database is still being created. |
| `certificate` | The certificate is not ready or not valid. |
| `changed` | It changed since you opened it. |
| `checkout_invalid` | The checkout session is not valid any more. |
| `code_required` | The document opens after the six-digit code sent by email. |
| `confirmation_required` | A person has to confirm this action. |
| `connection_failed` | A connection could not be made. |
| `cross_origin` | The signed-in request came from another site. |
| `daily_limit` | The daily limit is reached. |
| `deadline_passed` | The deadline for this action has passed. |
| `deleting` | The resource is being deleted. |
| `direct_template` | This template deploys directly, without a repository. |
| `disabled` | It is turned off. |
| `domain_taken` | The domain is already used by another project. |
| `duplicate` | The same value appears twice. |
| `email_unverified` | The email address of the account is not confirmed yet. |
| `empty` | The value is empty. |
| `expired` | It has expired. |
| `extension_not_allowed` | The database extension is not on the allowed list. |
| `forbidden` | Your role or token does not allow this. |
| `free_only` | This is only possible on the free plan. |
| `github_error` | GitHub returned an error. |
| `has_domains` | The resource still has custom domains. |
| `in_progress` | The same operation is already running. |
| `insufficient_scope` | The token's scope (read, deploy, admin) is lower than the action needs. |
| `internal` | An error on the platform side. |
| `invalid` | The value is not valid. |
| `invalid_amount` | The amount is not valid. |
| `invalid_body` | The request body is not valid. |
| `invalid_code` | The code is not valid or has expired. |
| `invalid_command` | The command is not valid. |
| `invalid_country` | The country is not valid. |
| `invalid_cursor` | The pagination cursor is not valid. |
| `invalid_display_name` | The display name is not valid: 1-60 characters, without control characters. |
| `invalid_domain` | The hostname is not a valid domain name. |
| `invalid_flag` | The option is not valid. |
| `invalid_form` | The form is not valid. |
| `invalid_format` | The format is not valid. |
| `invalid_iban` | The IBAN is not valid. |
| `invalid_image` | The image must be a PNG or WebP file within the allowed size. |
| `invalid_invoice` | The invoice is not valid. |
| `invalid_json` | The request body is not valid JSON. |
| `invalid_key` | The key is not valid. |
| `invalid_link` | The link is not one of ours, or part of it is missing. |
| `invalid_name` | The name is not valid: 1-24 characters [a-z0-9-] depending on the resource, starting with a letter, without --. |
| `invalid_path` | The path is not valid. |
| `invalid_price` | The price is not valid for this item. |
| `invalid_project` | The project is not valid for this action. |
| `invalid_replicas` | The number of instances is not valid (0-10). |
| `invalid_repo_name` | The repository name is not valid: letters, digits, dot, hyphen and underscore, at most 100 characters. |
| `invalid_signature` | The signature does not match. |
| `invalid_size` | The size is not valid for this resource or plan. |
| `invalid_sql` | The SQL is not valid. |
| `invalid_state` | The resource is not in a state that allows this action. |
| `invalid_switch` | This switch is not possible. |
| `invalid_tax_id` | The tax id (VAT number) is not valid. |
| `invalid_time` | The time is not valid or outside the allowed range. |
| `invalid_token` | The token is not valid or has expired. |
| `invalid_type` | The type is not valid. |
| `invalid_value` | The value is not valid. |
| `invalid_version` | Only the current final version can be used. |
| `key_reused` | The Idempotency-Key was used for a different request. |
| `key_taken` | The name is already used. |
| `last_project` | This is the last paid project of the subscription. |
| `limit_exceeded` | A limit of the plan or the platform is reached. |
| `link_expired` | The download link has expired; links live for one hour. |
| `link_not_allowed` | Links are not allowed here. |
| `linked_elsewhere` | The organization is already connected with another agency. |
| `monthly_limit` | The monthly limit of the organization for this feature is used up; it resets on the 1st of the month (UTC). |
| `multiple_installations` | The GitHub App is installed on more than one account; the account must be chosen. |
| `name_taken` | The name is already used. |
| `never_live` | It was never live. |
| `no_backup` | There is no backup for this. |
| `no_capacity` | There is no free capacity right now. |
| `no_image` | There is no image to deploy. |
| `no_live_deployment` | The service has no live deployment. |
| `no_partner` | There is no partner for this. |
| `no_project` | There is no project for this. |
| `no_subscription` | The organization has no subscription. |
| `node` | A server of the platform is not available. |
| `not_allowed` | An agency cannot do this in a client's organization. |
| `not_allowed_in_preview` | This is not available in a preview environment. |
| `not_configured` | It is not set up on Figala's side. |
| `not_connected` | No repository is connected. |
| `not_consumer` | This applies only to a Consumer (a customer who is not acting for a business). |
| `not_empty` | The project already has a service; this needs an empty one. |
| `not_failed` | Only a failed deployment can be explained. |
| `not_found` | It does not exist, or you cannot see it. |
| `not_hosted` | It is not hosted on Figala. |
| `not_in_plan` | The plan does not include this. |
| `not_linked` | The user has not connected GitHub. |
| `not_needed` | It is not needed. |
| `not_pausable` | Only an active free project without a running deployment can be paused. |
| `not_paused` | The project is not paused; only a paused free project can be resumed. |
| `not_preview` | This only works on a preview environment. |
| `not_ready` | It is not ready yet. |
| `not_registered` | The organization has no agency workspace. |
| `not_running` | It is not running. |
| `not_selected` | No organization is selected. |
| `not_suspended` | It is not suspended. |
| `not_visible` | It is not visible to you. |
| `notice_too_short` | The start is too close: planned maintenance must be announced at least 5 days ahead (an urgent security fix needs a reason). |
| `on_hold` | The account waits for a short manual review. |
| `overlap` | It overlaps with an existing one. |
| `password_length` | The password is too short or too long. |
| `password_not_allowed` | A password cannot be set with this protection. |
| `password_preview_only` | Password protection is only available on previews; use figala_login on production. |
| `password_required` | A password is required with this protection. |
| `payment_required` | A paid plan is needed for this. |
| `person_required` | Only a signed-in person can do this, not a token or an agent. |
| `plan_limit` | A limit of the plan is reached. |
| `platform_admin_required` | Only Figala's staff can do this. |
| `postgis_needs_new_cluster` | PostGIS needs a new database (the image differs). |
| `primary_exists` | The project already has a primary service. |
| `project_in_use` | The project already runs something else, and the template does not fit next to it. |
| `provider_error` | An external service did not answer or gave no usable answer. |
| `public_access_invalid` | The public access setting is not valid. |
| `ref_not_found` | The branch or commit does not exist. |
| `registry_error` | The image registry returned an error. |
| `registry_not_allowed` | Only public registries can be used. |
| `repo_exists` | A repository with this name already exists. |
| `repo_not_found` | The repository cannot be reached: the Figala Deploy GitHub App is not installed on it. |
| `repository_template` | This template is deployed through a new repository. |
| `required` | Sign-in is required. |
| `same_decider` | The same person cannot decide twice. |
| `sandbox_not_allowed` | This cannot be done before sign-in. |
| `service_not_found` | The service does not exist. |
| `session_required` | This needs the user's own signed-in session. |
| `sql_error` | The database returned an error for the query. |
| `taken` | It is already taken. |
| `tax_id_required` | In this country Figala sells only to registered companies, so the order needs the company's local tax number. |
| `terms_outdated` | The terms were updated and have to be accepted again. |
| `timeout` | It did not finish in time. |
| `token_expired` | The GitHub sign-in has expired. |
| `token_not_allowed` | This cannot be done with an API token. |
| `too_large` | It is too large. |
| `too_long` | It is too long. |
| `too_many` | There are too many. |
| `too_short` | It is too short. |
| `too_soon` | It was done recently; it can be done again later. |
| `unavailable` | It is temporarily unavailable. |
| `unresolved_reference` | A ${{...}} reference points to something that does not exist. |
| `unsupported_engine` | The database engine is not supported here. |
| `upload_limit` | The uploads allowed before sign-in are used up. |
| `use_v1` | This sign-in endpoint is closed; the /v1 API does it. |
| `user_required` | This needs the user's own GitHub account. |
| `value_too_long` | The value is too long. |
| `vat_id_name_mismatch` | In VIES the VAT number belongs to another company name. |
| `volume_restoring` | The volume is being restored. |
| `withdrawal` | The withdrawal is not possible. |

## A failed deployment

A failed deployment or build has a cause code too; `explain_failure` (MCP), `figala deploy --json` and
`GET /v1/deployments/{id}/explanation` return it with the cause found in the log and the fix. The previous version keeps
running.

### build.step_failed

A build step exited with an error.

- Read the end of the build log: GET /v1/builds/{id}/logs?format=text.
- Run the same build command locally, fix the error, and deploy again.

The explanation reads the end of the build log.

### build.oom

The build ran out of memory.

- Every build has 2 GB of memory, on every plan. Lower what it needs: turn off source maps, build fewer pages at once, or cap Node.js with NODE_OPTIONS=--max-old-space-size=1536 as a build-time variable.
- If it still does not fit, build the image outside Figala (in GitHub Actions, for example), push it to a public registry, and deploy that: image in figala.toml.

The explanation reads the end of the build log.

### build.disk_full

The build ran out of disk space.

- Every build has 10 GB of disk, on every plan, for the packages, the caches and the finished image. Leave out what the app does not need: datasets, model files, test browsers, development packages.
- Load large files when the app runs, into a volume or a bucket.
- If it still does not fit, build the image outside Figala (in GitHub Actions, for example), push it to a public registry, and deploy that: image in figala.toml.

The explanation reads the end of the build log.

### build.timeout

The build did not finish within 30 minutes, the time limit on every plan.

- Look for a step that hangs (a watch mode, an interactive prompt, a dev server started in the build).
- Avoid downloading large files during the build; the dependency cache speeds up the next build.
- If it needs more time, build the image outside Figala (in GitHub Actions, for example), push it to a public registry, and deploy that: image in figala.toml.

The explanation reads the end of the build log.

### build.sandbox_lost

The build failed on the platform side, not because of the code. Retrying can help.

- Start the deployment again (POST /v1/services/{id}/deployments with the same source).
- If it fails the same way again, contact support with the deployment id.

### build.sandbox_stopped

The build failed on the platform side, not because of the code. Retrying can help.

- Start the deployment again (POST /v1/services/{id}/deployments with the same source).
- If it fails the same way again, contact support with the deployment id.

### build.sandbox_waiting

The build failed on the platform side, not because of the code. Retrying can help.

- Start the deployment again (POST /v1/services/{id}/deployments with the same source).
- If it fails the same way again, contact support with the deployment id.

### build.sandbox_not_started

The build failed on the platform side, not because of the code. Retrying can help.

- Start the deployment again (POST /v1/services/{id}/deployments with the same source).
- If it fails the same way again, contact support with the deployment id.

### build.image_missing

The build failed on the platform side, not because of the code. Retrying can help.

- Start the deployment again (POST /v1/services/{id}/deployments with the same source).
- If it fails the same way again, contact support with the deployment id.

### build.upload_expired

The uploaded source expired before the build started (uploads live 24 hours).

- Upload the folder again: figala deploy.

### build.variables_unresolved

A variable references something that does not exist, so the build did not start.

- Fix the ${{...}} reference the message names: GET /v1/services/{id}/variables shows the variables.
- Create the missing database or bucket first, or remove the reference.

### build.no_source

The service has no source to build.

- Deploy from a folder (figala deploy), a repository (connect_git) or a template.

### deploy.image_pull

The container image cannot be pulled.

- Check the image reference (name, tag, digest); only public registries can be used.
- For a private image, build from source instead.

### deploy.container_config

The container cannot be created from its configuration.

- Check the start command and the variables of the service (GET /v1/services/{id}).

The explanation reads the end of the runtime log.

### deploy.oom

The app ran out of memory and was killed.

- Give the service more memory with size in figala.toml (for example size = "1gb"), up to the limit of the plan: 512 MB for the apps of a free project, 1 GB on Pro. Before sign-in an app has 256 MB.
- Look for a memory leak or a large in-memory cache.

The explanation reads the end of the runtime log.

### deploy.crash_loop

The app starts and exits again and again.

- Read the runtime log: GET /v1/services/{id}/logs?format=text.
- Run the start command locally with the same variables (figala run -- <start command>).

The explanation reads the end of the runtime log.

### deploy.no_capacity

No server has room for the app right now; the previous version keeps running. Retrying can help.

- Deploy again in a few minutes: capacity is freed when other deployments finish or a server returns from maintenance.
- If it repeats, a smaller size (size in figala.toml) fits more easily; write to support@figala.dev, we add servers.

### deploy.health_timeout

The app started but did not become healthy within the time limit.

- Listen on 0.0.0.0 and on the port in the PORT variable. If the port of the app is fixed, set the same number for the service: port in figala.toml, or Port under Settings.
- If a health path is set, it must answer 2xx or 3xx; check it with the service's health setting.

The explanation reads the end of the runtime log.

### deploy.release_held

The pre-deploy command (migration) of this commit did not run, so none of its services moved to the new version; the previous version keeps running.

- Fix the deployment of the service that has the pre-deploy command: figala explain on that deployment says why it failed.
- Then nothing else is to be done: when its pre-deploy command has run, this service follows with the image that is already built.

### deploy.predeploy_failed

The pre-deploy command (migration) failed; the previous version keeps running.

- Read the end of the log in the reason, fix the migration, and deploy again.
- Run the command locally against a copy of the database to reproduce it.

The explanation reads the end of the runtime log.

### deploy.predeploy_timeout

The pre-deploy command (migration) did not finish in time; the previous version keeps running.

- Make the migration faster or split it; long data changes belong in a job (run_job), not in the pre-deploy command.

The explanation reads the end of the runtime log.

### deploy.predeploy_oom

The pre-deploy command ran out of memory; the previous version keeps running.

- Lower the memory use of the migration, for example by changing the rows in smaller batches.
- Or give the service more memory: size in figala.toml, up to the limit of the plan.

The explanation reads the end of the runtime log.

### deploy.predeploy_not_started

The build failed on the platform side, not because of the code. Retrying can help.

- Start the deployment again (POST /v1/services/{id}/deployments with the same source).
- If it fails the same way again, contact support with the deployment id.

### deploy.objects_failed

The build failed on the platform side, not because of the code. Retrying can help.

- Start the deployment again (POST /v1/services/{id}/deployments with the same source).
- If it fails the same way again, contact support with the deployment id.

### deploy.no_image

The deployment has no image (its build is missing).

- Deploy again; a new build creates the image.

### deploy.variables_unresolved

A variable references something that does not exist.

- Fix the ${{...}} reference the message names: GET /v1/services/{id}/variables shows the variables.

### deploy.cron_invalid

The cron service has an invalid or missing schedule or command.

- Set schedule (5 fields, UTC) and command for the cron service in figala.toml.

### deploy.awake_hours_used

The free apps of this account have used this month's 750 awake hours: the database sleeps, so the pre-deploy command cannot run. The previous version is kept.

- Move the project to Pro on the Billing page (POST /v1/orgs/{id}/checkout returns the link): a Pro app never sleeps. Then deploy again.
- Or deploy again on the 1st, when the hours start over.

### deploy.deleted

The service or the project was deleted during the deployment.

### deploy.build_failed

The build of this deployment failed.

The explanation reads the end of the build log.

## A live app whose address answers with an error

A deployment goes live when the port of the app accepts connections. Right after that Figala checks the status code of its public
address. If it is 400, 403, 404, 500, 502 or 504, or no answer comes in 10 seconds, the deployment stays live and carries a
`hint` with a code and what to do:

| Code | Meaning |
|---|---|
| `live.address` | the address answers with this status, or not at all; `status` has the number |
| `app.tables_missing` | the address answers with a server error, and the runtime log says that a database table is missing: the [migrations](databases.md#migrations) did not run |

The hint is on the project's page and the deployment's page in the dashboard, in `figala status`, `figala projects` and `figala deployments`,
in `project_status`, `list_projects`, `list_deployments` and `deployment_status` (MCP), and in the API. `explain_failure` adds the
lines of the runtime log that show the reason. If the address answers with a server error, the [status of the
commit](fix-failed-deploys.md#the-status-on-the-commit) on GitHub turns red.

Figala reads the status code only, never the page. It checks again every ten minutes, and after a one-off job succeeds, and removes the hint
when the address is fine; an app that sleeps is left asleep. With a [health path](figala-toml.md) an app that answers with an error
does not go live at all.
