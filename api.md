---
description: The Figala REST API: the address, authentication, organizations, errors, pagination, idempotency, the rate limit, and every endpoint.
---
<!-- Generated from the code by apps/panel/scripts/docs.mjs. Do not edit: change the source it names. -->

# API reference

The dashboard, the CLI and both MCP servers call the same API. The full OpenAPI 3.1 document, with every request and
response schema, is at `https://api.figala.dev/v1/openapi.json`.

```bash
curl -s https://api.figala.dev/v1/projects -H "Authorization: Bearer $FIGALA_TOKEN"
```

## Basics

| What | How |
|---|---|
| Address | `https://api.figala.dev/v1` |
| Authentication | `Authorization: Bearer fgl_…` (an API token from the dashboard, scope `read`, `deploy` or `admin`), or an OAuth access token (the CLI's sign-in, the hosted MCP server) |
| Organization | an API token belongs to one organization; with an OAuth token send `Figala-Org: <organization id>` (`GET /v1/me` lists them) |
| Format | JSON; times in ISO 8601, UTC |
| Lists | `?limit=` and `?cursor=`: pass the `next_cursor` of the previous page |
| Retries | send `Idempotency-Key` on every create: the same key and request within 24 hours returns the stored response (`Idempotent-Replayed: true`) |
| Rate limit | 600 requests a minute per token; above it `429` with `Retry-After` |
| Errors | `{ "error": { "code", "message", "next_step", "retryable", "docs" } }`: [Error codes](errors.md) |

A step that needs a person returns the link in the result (`checkout_url`, `github_connect_url`, `claim_url`). A
deployment is asynchronous: `POST` returns at once, then read `GET /v1/deployments/{id}` until it is `live` or
`failed`; on failure `GET /v1/deployments/{id}/explanation` gives the cause and the fix.

## Projects

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/projects` | The projects of the organization. For an agency, include=clients adds the projects in the organizations of its connected clients, each with organization and client |
| `POST` | `/v1/projects` | Create a project; its namespace in the cluster is ready within seconds. The default plan is free (no card, at <name>.figala.app). A paid plan needs a live subscription: without one the project is created on the free plan, payment_required is true and checkout_url moves it to the requested plan |
| `POST` | `/v1/projects/{id}/transfer` | Offer the project to another organization (to: its slug) or to an email address (the owner of the client; no account needed yet): the receiver gets an email with accept_url; valid for 14 days, one open offer per project. After acceptance the project moves without downtime and from then on the receiver pays; the GitHub connection is cut (it used the giver's installation). Owner or admin |
| `GET` | `/v1/projects/{id}` | Overview of the project in one call: its data, environments, services with their URLs, the live and the last deployment of each (with failure.code on failure) |
| `PATCH` | `/v1/projects/{id}` | The plan of the project (plan: free to paid immediately on a live subscription, prorated on the next invoice, without one 402 billing.payment_required with the checkout_url for this project; between paid plans up immediately, down at the end of the paid cycle; paid to free at the end of the paid cycle if it fits the free plan; owner, admin or billing), its display name (name: the slug and the addresses stay; developer and up) and a free project's address (address: <address>.figala.app, the old one redirects for 30 days, once every 30 days: 429 address.too_soon with retry_after; 409 address.name_taken, address.free_only; 422 address.invalid_name with reason format, brand or offensive) |
| `DELETE` | `/v1/projects/{id}` | Delete a project (restorable for 7 days; the name stays taken until then). In a subscription the project runs until the end of the paid cycle (billing_ends_at), the confirmation goes to the billing address; before deleting the last paid project, cancel the subscription (409 billing.last_project) |
| `POST` | `/v1/projects/{id}/services` | Create a service. The primary one gets the project's address, <project>.figala.app; the others get <service>--<project>.figala.app. Without primary, the project's first web, static or image service is the primary one |
| `POST` | `/v1/projects/{id}/repository` | Deploy an existing GitHub repository into an empty project, in one step: the services of its figala.toml (or one web service without the file), the variables of a pasted .env, the Postgres database and the migration command the code asks for (or what database and predeploy say), and the first build from the head of the branch; later pushes to the branch deploy by themselves. The repository must be in GET /v1/orgs/{id}/repositories; if it is not, the error carries github_connect_url for the user. After an error the project is still empty, and the same request can be repeated. Idempotency-Key recommended |
| `GET` | `/v1/projects/{id}/variables` | The variables of a scope; secret values do not come out (null). Scope: organization < project < environment < service, the narrower wins |
| `PUT` | `/v1/projects/{id}/variables` | Set variables with merging (null deletes, keys not listed stay). References: ${{<service>.<KEY>}}, ${{<service>.PUBLIC_URL}}, ${{<service>.PRIVATE_URL}}; resolved at deployment. requires says what is needed for the change to take effect |
| `GET` | `/v1/projects/{id}/environments` | The environments of the project (databases and environment variables belong to them) |
| `GET` | `/v1/projects/{id}/config` | The production environment of the project as figala.toml (without secrets), and the status of the last apply (applied_at, source: commit or api, error) |
| `PUT` | `/v1/projects/{id}/config` | Apply figala.toml (the body is the raw TOML) in one transaction; dry_run=true: only the plan. A service in the file is described by the file; what the file does not mention stays (with a warning). It does not deploy a service built from source: requires says whether that is needed (none, redeploy, rebuild); a new or changed image service (image in the file) is deployed at once (deployments, image_errors). 422 for an invalid file, every error with its key path (details) |
| `PATCH` | `/v1/projects/{id}/preview-protection` | The protection of the project's previews (figala.toml [previews] protection): new PR previews get it, apply_to_existing (default true) applies it to the existing ones too |
| `GET` | `/v1/projects/{id}/shared-databases` | The databases of other projects that this project reads |
| `GET` | `/v1/projects/{id}/buckets` | The file storage of the project: the buckets with their measured size; usage is the project total with the plan limit |
| `POST` | `/v1/projects/{id}/buckets` | New bucket (at most 5 per project). 202: the controller creates it within a minute (ready). The production environment's S3_ENDPOINT, S3_REGION, S3_BUCKET, S3_ACCESS_KEY_ID, S3_SECRET_ACCESS_KEY (when public, S3_PUBLIC_URL) variables reference the bucket if there is no S3_BUCKET there yet; other buckets through the ${{<name>.S3_BUCKET}} reference. While the key is being created, a deployment that references it waits (at most 15 minutes). 409: the name is taken (service, database or bucket), bucket.too_many, bucket.limit_exceeded (the plan limit is full), bucket.deleting |
| `GET` | `/v1/projects/{id}/mail` | The app email status: whether it is enabled, the sending tier and its limits, the monthly limit and its use, test sending |
| `PATCH` | `/v1/projects/{id}/mail` | Enable or disable app email. When on, the project's SMTP_URL variable is ${{mail.SMTP_URL}} (if it has none of its own), and every service gets its own credential with the next deployment; when off, the reference is deleted and the credentials are revoked. The same as the [mail] smtp key of figala.toml |
| `GET` | `/v1/projects/{id}/mail/domains` | The sending domains with their records and status |
| `POST` | `/v1/projects/{id}/mail/domains` | New sending domain (at most 5 per project; a paid plan: on the free plan 402 billing.payment_required, reason domain, the free plan sends from <address>@apps.figala.app): the root, the sending subdomain is fgl.<name>. The response gives the three CNAMEs; the customer's root SPF and MX stay untouched. 409 mail.domain_taken: the name is already a sending domain (here or in another project); mail.too_many; 422 mail.invalid_domain |
| `GET` | `/v1/projects/{id}/mail/domains/{d}/connect` | The fastest way to set the records of a sending domain: the DNS provider and its DNS page, and a one-click link where the provider supports Domain Connect |
| `GET` | `/v1/projects/{id}/mail/domains/{d}` | One sending domain by id or name |
| `DELETE` | `/v1/projects/{id}/mail/domains/{d}` | Delete the sending domain: the gate stops sending from it immediately; the controller deletes it at the provider, the DKIM record in our zone after 7 days |
| `GET` | `/v1/projects/{id}/mail/smtp-credentials` | The SMTP credentials (the automatic ones too), without passwords |
| `POST` | `/v1/projects/{id}/mail/smtp-credentials` | Manual SMTP credential for a service (at most 20 live per project); the password and the smtp_url appear only in this response. The credential is valid only from the namespace of the service's environment. 409 mail.disabled: enable app email first |
| `DELETE` | `/v1/projects/{id}/mail/smtp-credentials/{cid}` | Revoke the credential; the gate rejects it on the next connection. For an automatic credential the next deployment issues a new one |
| `GET` | `/v1/projects/{id}/mail/log` | The sending log for 30 days, newest first; without subject and content |
| `GET` | `/v1/projects/{id}/mail/stats` | Daily counters (UTC day: accepted, delivered, bounced, complaint, rejected), the total and the monthly limit |
| `GET` | `/v1/projects/{id}/mail/suppressions` | The suppression list: the gate rejects these addresses with 550 |
| `DELETE` | `/v1/projects/{id}/mail/suppressions/{address}` | Remove an address from the suppression list (if it is verified as live); if it bounces again, it is added again |
| `POST` | `/v1/projects/{id}/resume` | Resume a paused free project (it pauses after 7 days without real traffic; its app does not run, its data is kept, and after 6 months paused it is deleted, with two warnings): it is active again and, if the account's awake hours of the month allow, wakes now (awake). It counts towards the 3 active free projects again: without a free slot 402 billing.payment_required (free_projects) with the checkout link; a project that is not paused gets 409 project.not_paused |
| `POST` | `/v1/projects/{id}/pause` | Pause an active free project by hand: its app, cron job and database stop, its data is kept, and it frees one of the 3 active free projects. POST /v1/projects/{id}/resume starts it again. After 6 months paused it is deleted (deletion_date), with two warnings before that. 409 project.not_pausable on a paid project, or while a deployment is running |
| `POST` | `/v1/projects/{id}/export` | Full export of the project in one call (free, EU Data Act). 202: the controller assembles it; if one is already running, that one is returned (200). Owner or admin, admin scope: the export contains every secret and all data |
| `GET` | `/v1/projects/{id}/exports` | The exports of the project (the last 20), without download links |
| `GET` | `/v1/projects/{id}/addons` | The add-ons of the project: quantity and monthly net fee per item |
| `POST` | `/v1/projects/{id}/addons` | Buy an add-on for the project (per-project plan): immediately, prorated on the next invoice; billed monthly also next to an annual plan |
| `DELETE` | `/v1/projects/{id}/addons/{item}` | Cancel an add-on (?quantity=n): immediately, with a prorated credit for the unused part |
| `GET` | `/v1/projects/{id}/deleted-services` | Deleted services of the project that can still be restored (7 days; the volume is kept until then) |
| `GET` | `/v1/projects/{id}/deleted-databases` | Deleted Postgres databases of the project that can still be brought back from their backup (until the end of the plan's backup retention) |

## Names

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/names/check` | Whether a name is free for a project and its address (<name>.figala.app): the format, reserved names, brand names (with typos) and offensive words, other projects' names and addresses (an old address that still redirects too). Works without sign-in too, at most 60 a minute per address |

## Organizations

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/orgs/{id}/transfers` | Incoming and outgoing project transfers of the organization (the latest 50); incoming also includes offers to the signed-in user's verified email that have no organization yet |
| `GET` | `/v1/orgs/{id}/repositories` | The GitHub repositories the organization can deploy from (those the Figala Deploy app can see, the most recently pushed first), the installations with the link to change their selection on GitHub, and the link that connects another account. Needs the deploy scope: the list holds the names of private repositories, and a token limited to projects does not get it |
| `GET` | `/v1/orgs/{id}/repositories/detect` | What a repository asks for before its first deployment, without deploying it: a Postgres database, the migration command, the health path. POST /v1/projects/{id}/repository uses the same answer |
| `GET` | `/v1/orgs/{id}/variables` | The variables of a scope; secret values do not come out (null). Scope: organization < project < environment < service, the narrower wins |
| `PUT` | `/v1/orgs/{id}/variables` | Set variables with merging (null deletes, keys not listed stay). References: ${{<service>.<KEY>}}, ${{<service>.PUBLIC_URL}}, ${{<service>.PRIVATE_URL}}; resolved at deployment. requires says what is needed for the change to take effect |
| `GET` | `/v1/orgs/{id}/branding` | The client view of an agency (white label): the display name and the logo that members with the viewer role see in the dashboard header instead of Figala's. available is false if the organization is not an agency |
| `PUT` | `/v1/orgs/{id}/branding` | Set the display name of the client view (1-60 characters; null removes it). Owner or admin; agencies only |
| `DELETE` | `/v1/orgs/{id}/branding` | Remove the client view (the name and the logo). Owner or admin |
| `GET` | `/v1/orgs/{id}/branding/logo` | The logo of the client view, as the stored image (image/png or image/webp) |
| `PUT` | `/v1/orgs/{id}/branding/logo` | Upload the logo of the client view: the raw file as the body, PNG or WebP (SVG is not accepted), at most 256 KB, 16-4096 pixels on each side; the type and size are read from the file. Owner or admin; agencies only |
| `DELETE` | `/v1/orgs/{id}/branding/logo` | Remove the logo of the client view (the name stays). Owner or admin |
| `GET` | `/v1/orgs/{id}/members` | The members of the organization with role, two-step sign-in and last activity, and the pending invitations. Every member can read it |
| `POST` | `/v1/orgs/{id}/members` | Invite by email (owner, admin; signed in). The invitee opens the link of the email (/meghivo/{id}), signs in with that address and accepts; the member limit of the plan applies at acceptance. Only an owner can invite an owner |
| `GET` | `/v1/orgs/{id}` | The organization: name, kind, your role, whether two-step sign-in is required, and how many members have it on |
| `PATCH` | `/v1/orgs/{id}` | Rename the organization, or require two-step sign-in from every member (owner, admin; signed in). You need it on yourself first; members without it get 403 auth.two_factor_required until they turn it on |
| `GET` | `/v1/orgs/{id}/notifications` | The notification channels (without their secret destination), how many owners and admins get e-mail, the dashboard rows, and for every event type the channels that get it (the rule, or the default). Every member can read it |
| `GET` | `/v1/orgs/{id}/notifications/inbox` | The latest events of the organization, newest first, with the same sentences that went out by e-mail, Slack or webhook: what happened, in which project, and the dashboard page where you can act on it |
| `GET` | `/v1/orgs/{id}/deployments` | The latest deployments of every project in the organization, newest first (previews included), with the project, the service, the environment and the commit; and `days`: how many went live and how many failed per day (UTC) |
| `GET` | `/v1/orgs/{id}/traffic` | The requests of the last 24 hours per project (production only), with the server errors (5xx) and an hourly breakdown, oldest first |
| `PATCH` | `/v1/orgs/{id}/alert-rules` | Turn one channel on or off for a group of events (owner, admin). E-mail cannot be turned off for billing.payment_failed, security.scan_findings and the free project events (project.paused, project.deletion_warning, project.deleted) |
| `GET` | `/v1/orgs/{id}/notification-channels` | The notification channels of the organization (webhook, Slack, Discord, Telegram); the destination is never returned |
| `POST` | `/v1/orgs/{id}/notification-channels` | Connect Slack or Discord with the incoming webhook URL (live at once, a test message follows), or Telegram: the response has a one-time link to the Figala bot, valid for 30 minutes (owner, admin). At most 10 channels per organization |
| `GET` | `/v1/orgs/{id}/webhooks` | The outgoing webhooks with the events each one gets |
| `POST` | `/v1/orgs/{id}/webhooks` | A new outgoing webhook (owner, admin). The URL must be https and resolve to public addresses only. Every request is a signed POST: Figala-Signature: t=<unix>,v1=<hex HMAC-SHA256 of "<t>.<raw body>" with the secret>; reject a t older than 5 minutes. The secret (fgl_whsec_…) is shown only in this response. Retries with backoff for 24 hours |
| `PATCH` | `/v1/orgs/{id}/members/{mid}` | The role of a member (owner, admin; signed in). The last owner cannot be demoted; only an owner can make an owner |
| `DELETE` | `/v1/orgs/{id}/members/{mid}` | Remove a member (owner, admin; signed in). The last owner cannot be removed |
| `DELETE` | `/v1/orgs/{id}/invitations/{iid}` | Cancel a pending invitation (owner, admin; signed in) |
| `GET` | `/v1/orgs/{id}/integrations` | The GitHub App installations of the organization (account, suspension, since when, the link to manage it on GitHub), the repositories connected to projects, and the link that connects a new installation |
| `GET` | `/v1/orgs/{id}/usage` | The limits of this month (UTC) per project, or once for the shared limit of the Business plan: build minutes, served traffic, log ingestion and app e-mail, with use and limit (no extra charge; a notice at 80%); for a free project also database_bytes against its 500 MB. With free projects, free adds the account's awake hours (750 a month), its active free projects (3) and the paused ones |
| `GET` | `/v1/orgs/{id}/subscription` | Billing of the organization: status, customer type, the contract language (contract_language: English, or the language of a consumer in Germany, Spain, France, Italy, Poland or Romania; the order pages and the confirmation e-mail are in it), the subscription with its items, the ordered plan that has not started yet (pending_start: starts_at, plan, projects; a consumer who did not ask for an immediate start starts after the 14-day withdrawal period), the order whose first payment did not go through (pending_payment: pay_by, plan, projects; pay it with POST /v1/orgs/{id}/payment-method), what the Business plan would cover today (business: projects, included, extra; the extra projects are billed as business_project add-ons), an unpaid invoice of the subscription (overdue: since, stops_at, stopped, ended, in_transit, order; the apps stop at stops_at and start again once it is paid the same way; with order, the plan and the projects of an order whose start was declined, nothing stops: they stay on the free plan until it is paid; ended: the subscription ended because of it, and a new order needs it paid first; in_transit: it is paid, and the stopped apps start again when the money arrives), the invoices and the contract actions (cancellation, withdrawal). While a switch of the plan waits for the end of the cycle, subscription.items are the running ones with ends_at, and pending_plan.items the ones that follow |
| `GET` | `/v1/orgs/{id}/invoices/{iid}/pdf` | One invoice of the organization as a PDF (iid: the id in invoices of the subscription; invoices[].pdf says whether the file is there, normally within minutes of the invoice) |
| `POST` | `/v1/orgs/{id}/subscription/interval` | Switch the running subscription from monthly to annual payment: plans 25% off, add-ons stay monthly; the cycle restarts now, the unused part of the month is credited and the year is invoiced at once (during a consumer's deferred start without an invoice). Owner or billing role, signed in; not with an API token |
| `POST` | `/v1/orgs/{id}/subscription/start` | Start an ordered plan now that waits for the end of the 14-day withdrawal period (pending_start of the subscription): the first charge is made at once, the project or the organization moves to the plan when it succeeds, and a custom domain ordered with it is added. The right to withdraw ends on the same day as before; after a withdrawal the days until then are paid. started says whether the plan runs; an unpaid first invoice is in overdue. 409 when nothing waits to start. Owner or billing role, signed in; not with an API token |
| `GET` | `/v1/orgs/{id}/subscription/plan` | Preview a switch of the running subscription between per-project plans and the Business plan (plan=business or per_project; for per_project optionally projects=<id or slug>:<pro\|free>,…): the direction (up: at once with a prorated invoice; down: at the end of the paid cycle; revoke), when it takes effect, the blockers, the shared pool's use and limit under the new plan, the items before and after (projects over the 3 of the Business plan become business_project add-ons), the add-ons that end, and each project's plan afterwards |
| `POST` | `/v1/orgs/{id}/subscription/plan` | Switch the running subscription: per-project plans to Business at once with a prorated invoice (the projects join the shared pool, project add-ons other than an extra domain end and are credited); back to per-project plans at the end of the paid cycle without proration (the projects' plans per `projects`; by default a project with a custom domain is Pro, the others free if they fit). Requesting the current plan revokes a pending change. 409 billing.plan_switch_blocked lists the blockers. Owner or billing role, signed in; not with an API token |
| `GET` | `/v1/orgs/{id}/billing-details` | Billing details: name, email, address, customer type, VAT ID and whether it is verified, and a short description of the default payment method (null before the first checkout) |
| `PATCH` | `/v1/orgs/{id}/billing-details` | Change the billing details with the checkout rules: the country only within the same currency, the customer type stays the contract's, a VAT ID only for a business (checked again in VIES when it changes). Owner or billing role |
| `POST` | `/v1/orgs/{id}/payment-method` | Change the payment method of the running subscription: returns checkout_url (Stripe Checkout, setup mode) for the person to open; afterwards the new method is the default and open invoices that already failed are charged again, the first invoice of an order too (pending_payment in GET /v1/orgs/{id}/subscription). With pay: true the goal is the unpaid invoice: if the bank wants the person to approve the charge, checkout_url is the invoice page at Stripe (bank_approval true, session null); if it is paid already, 200 with paid true and no checkout_url. Owner or billing role |
| `POST` | `/v1/orgs/{id}/checkout` | The checkout (no trial): the order (plan pro for the named free project_id, or business for the organization), the consumer steps logged (acceptances, request for an immediate start), the Stripe customer with tax id, and the hosted Checkout of the payment method in setup mode; the url of the response is the Checkout. 409 billing.state if the organization already has a subscription (switch a project with PATCH /v1/projects/{id}); 409 billing.first_payment_failed if the first payment of the last order did not go through (POST /v1/orgs/{id}/payment-method) |
| `POST` | `/v1/orgs/{id}/checkout/{session}/complete` | Complete the checkout after Checkout: default payment method, the subscription with the order; the project moves to the paid plan once the first payment succeeds (a consumer without an immediate start: after the 14-day withdrawal period, starts_at); the confirmation by email |
| `POST` | `/v1/orgs/{id}/cancellations` | Cancellation (§312k BGB): one project or the whole subscription, at the end of the paid cycle (a consumer with annual payment: from the next day, the unused part of the annual fee refunded by day within 14 days, effective_at tells which); the confirmation goes to the given address at once. With `switching` for switching providers or leaving (EU Data Act): kind provider, on_premises or erase; the notice period is at most two months (for the annual fee as well), then a 0-30 day transition at the usual fee (none for erase), the fee for the time after the end is refunded with a credit note, the data can be downloaded for 76 days after the end (for erase it is erased right after the end, restorable on request for 7 days); a switched project does not return to the free plan unless stay_free is set; a confirmation e-mail follows the final erasure |
| `POST` | `/v1/orgs/{id}/cancellations/{cid}/revoke` | Revoke the cancellation of the whole subscription until the end of the cycle (cancelling a project cannot be revoked: the project can be added again) |
| `POST` | `/v1/orgs/{id}/cancellations/{cid}/transition` | The new end of the switching transition (EU Data Act, Art. 25): it can be shortened to the end of the notice period, extended once, by at most one year; at least one hour before the end |
| `POST` | `/v1/orgs/{id}/cancellations/{cid}/completed` | The switch is complete (EU Data Act, switching.md 1.7): the contract ends as soon as possible, at the end of the notice period or, if that has passed, in about one hour; the fee for the time after the end is refunded. Without it the switch counts as completed at the end of the transition (we ask by e-mail seven days before) |
| `POST` | `/v1/orgs/{id}/cancellations/{cid}/not-completed` | The switch has not been completed (EU Data Act, switching.md 1.7): the contract continues at the standard fees until a new switching notice; nothing stops and nothing is erased; at least one hour before the end. Not for leaving with erasure (revoke the cancellation instead) |
| `GET` | `/v1/orgs/{id}/addons` | The add-ons of the shared pool of the Business plan |
| `POST` | `/v1/orgs/{id}/addons` | Add-on for the shared pool of the Business plan (business_project: one more project with its share of the limits): immediately, prorated |
| `DELETE` | `/v1/orgs/{id}/addons/{item}` | Cancel an add-on of the Business plan (?quantity=n): immediately, with a prorated credit |
| `POST` | `/v1/orgs/{id}/withdrawals` | Withdrawal from the contract (Directive 2023/2673, Art. 11a): for an EU consumer, within 14 days of the contract; immediate termination, refund with a credit note, the receipt with the content of the statement and the time of receipt |
| `GET` | `/v1/orgs/{id}/price-changes` | Announced price changes that concern the organization (Terms 6.7): the old and the new net price (cent), the reason, the effective date; a Consumer must accept a new price expressly (needs_acceptance), otherwise the current price stays (outcome kept_old) |
| `POST` | `/v1/orgs/{id}/price-changes/{change}/accept` | A Consumer accepts a new price expressly (Terms 6.7.c); recorded with the time and IP. The item moves to the new price from the effective date, the period already paid for does not change. A Business customer does not need to accept (409). |
| `GET` | `/v1/orgs/{id}/legal-acceptances` | The contract documents (terms, dpa, aup): the current and the accepted version, and whether a new version waits for the acceptance of a Consumer (Terms 18.4; until then the accepted version stays in force) |
| `POST` | `/v1/orgs/{id}/legal-acceptances` | Accept the current final version of a contract document (recorded with the time and IP; a signed-in user) |
| `POST` | `/v1/orgs/{id}/referral` | Bind the organization to the partner who brought it: the code of the partner link (the partner's slug); once, before the first paid invoice |
| `GET` | `/v1/orgs/{id}/partner` | The referral earnings of the organization: its code, the kind (referrer: 20% for the first 12 months as balance credit; agency: 25% for as long as the client stays, paid quarterly by transfer), the customers brought, the open commission, the statements, the bank account (masked) |
| `GET` | `/v1/orgs/{id}/partner/statements/{sid}` | One quarterly commission statement with its lines; ?format=csv the lines as CSV |
| `POST` | `/v1/orgs/{id}/partner/statements/{sid}/invoice` | The agency's invoice for a payable statement (PDF, ≤ 5 MB): the net is the statement amount; VAT invoices are checked manually; paid within 30 days of receipt |
| `PUT` | `/v1/orgs/{id}/partner/payout-account` | The agency's bank account for the commission transfer (IBAN with checksum); only with the dashboard session |
| `GET` | `/v1/orgs/{id}/agency` | The client's side: which agency looks after this organization's projects, since when, what it can do, and that it receives a share. null when there is none |
| `DELETE` | `/v1/orgs/{id}/agency` | The client ends the connection (owner or admin): the agency loses access at once and receives no more share. Projects, plan and price stay as they are |

## Transfers

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/transfers/{tid}` | A transfer with the project and the two sides, for a member of either organization or the email recipient; can_accept_in lists the user's organizations where it can be accepted (owner or billing) |
| `DELETE` | `/v1/transfers/{tid}` | The giver cancels a pending or payment-awaiting transfer |
| `POST` | `/v1/transfers/{tid}/accept` | Accept into the Figala-Org organization (owner or billing) with the plan of the project (per-project plans). On the Business plan the project joins the shared pool, up to the projects of the plan (402 billing.payment_required with reason business_projects). With a live subscription the project moves at once (200); without one 202 awaiting_payment with checkout_url: the project moves with the first subscription. The giver's subscription is credited for the rest of the cycle |
| `POST` | `/v1/transfers/{tid}/decline` | The receiver declines |

## Services

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/services/{id}/uploads` | Upload source (ZIP or tar.gz, at most 100 MB); checked and normalized into R2, can be built for 24 hours |
| `GET` | `/v1/services/{id}/builds` | The builds of the service, newest first |
| `POST` | `/v1/services/{id}/builds` | Build from the uploaded source (upload_id), or from the head of the connected GitHub branch now (source: git, optional ref); with deploy: true the build is deployed when it succeeds (deployment_id in the response). An older queued or running build of the service is cancelled. Status: GET /v1/builds/{id} |
| `DELETE` | `/v1/services/{id}/build-cache` | Clear the build cache of the service: the next build starts cold, with an empty cache |
| `PUT` | `/v1/services/{id}/source` | Connect the service to a GitHub repository: the repository must be in a live Figala Deploy installation of the organization; from then on a push to the watched branch starts a build. If it is not, the error carries github_connect_url for the user |
| `GET` | `/v1/services/{id}/detect` | What the code of the service's connected repository asks for (a Postgres database, the migration command, the health path), next to what is set already. A setting that is missing here is the usual reason why a new app answers 500 |
| `GET` | `/v1/services/{id}/deployments` | The deployments of the service, newest first (at most 50), with the source of the build (commit, message, upload) and who started it |
| `POST` | `/v1/services/{id}/deployments` | Deploy from a finished (successful) build (build_id), or from a ready image in a public registry (image; the tag is resolved to a digest, internal registries are not allowed). The old version keeps receiving traffic until the new one is healthy; if it never is, the old one stays and the deployment carries the cause. Idempotency-Key recommended |
| `GET` | `/v1/services/{id}/variables` | The variables of a scope; secret values do not come out (null). Scope: organization < project < environment < service, the narrower wins |
| `PUT` | `/v1/services/{id}/variables` | Set variables with merging (null deletes, keys not listed stay). References: ${{<service>.<KEY>}}, ${{<service>.PUBLIC_URL}}, ${{<service>.PRIVATE_URL}}; resolved at deployment. requires says what is needed for the change to take effect |
| `GET` | `/v1/services/{id}/variables/resolved` | The runtime variables of the service, resolved, with the secret values (figala run: run a local command with them). Admin scope, every read is recorded in the audit log (the keys). Not on the MCP: the secrets would reach the agent's context |
| `GET` | `/v1/services/{id}` | The settings of the service, its source (GitHub repository and branch, or image), its live deployment, its volume and the detection warnings (warnings: SQLite) |
| `PATCH` | `/v1/services/{id}` | The settings of the service. requires: root_dir and dockerfile_path need a rebuild, the rest a redeploy; the running version keeps its own settings snapshot |
| `DELETE` | `/v1/services/{id}` | Delete the service: the confirm parameter is the service name. It stops, its addresses are freed (the project address stays with the project); a service with custom domains cannot be deleted (has_domains). Its volume is kept for 7 days (until volume_deleted_after), and until then the name stays reserved |
| `POST` | `/v1/services/{id}/domains` | Attach a custom domain: the response carries the records to set (_figala TXT and CNAME; for an apex domain the path that fits the DNS provider). The controller checks live: waiting for DNS → validation → certificate → active. We do not manage customer zones: the customer sets the records. A project on the free plan gets 402 billing.payment_required (reason domain) with the checkout_url that moves it to Pro; Pro covers one registered domain with its subdomains, a further one needs the domain_1 add-on |
| `GET` | `/v1/services/{id}/domains` | The domains of the service |
| `GET` | `/v1/services/{id}/domains/check` | Before attaching a custom domain (and before paying for it): can this hostname be attached to the service, where its DNS is, and which records it will need. It changes nothing and answers for a project on the free plan too. The values of the records are created when the domain is added; do not change the DNS before that |
| `POST` | `/v1/services/{id}/restart` | Restart with the same version: rolling replacement, the old pods stop after the new ones are ready. A sleeping environment wakes up; 409 for cron and for a paused project |
| `GET` | `/v1/services/{id}/logs` | The service log, newest line first. A line with container figala is from the platform: the process stopped (out of memory, an exit code) and was started again, or a scheduled run failed. Filtered to the service's pods; q is a case-insensitive search text (not LogsQL), level is one level. The free plan can search back 1 day, previews 7 days, other plans 30; ?format=text: plain text |
| `GET` | `/v1/services/{id}/logs/stream` | Live tail of the service log with SSE: a line event per line (time, pod, container, message), the platform's own lines (container figala) up to a minute after the stop, a heartbeat every 25 s, at most 30 minutes. history (s, at most 900) also brings the lines before the tail |
| `GET` | `/v1/services/{id}/requests` | The requests of the service from the request log, newest first: time, method, host, path (without query), status code, response time (ms), response size (bytes). The visitor's address is not in the log. status is a response class; the free plan can search back 1 day, previews 7 days, other plans 30 |
| `GET` | `/v1/services/{id}/metrics` | The metrics of the service: cpu (cores) and memory (bytes) of its pods, requests and errors (requests/s; errors are the 5xx), latency_p95 (s) and served_bytes (response bodies, bytes/s) from Traefik summed over its routes; the units are in units, the period totals (number of requests, bytes served) in totals. The range is 1h, 6h, 24h, 7d or 30d, within the plan's look-back |
| `GET` | `/v1/services/{id}/volumes` | The volume of the service (at most one per service, the list has 0 or 1 items): path, size, node, backup schedule |
| `POST` | `/v1/services/{id}/volumes` | Set the persistent volume of the service: path and size (whole GB, the volumes of the environment together within the plan limit; can grow, online; cannot shrink). 201: new volume, 200: the existing one changed. For web, worker and image types; runs one instance, replaced with a stop; takes effect without a new build. In a preview the path gets temporary storage. 409 volume.deleting: the previous volume is still being deleted |
| `DELETE` | `/v1/services/{id}/volumes` | The volume and its data are deleted; confirm with ?confirm=<service name> |
| `POST` | `/v1/services/{id}/scale` | Number of instances (0-10), without a new deployment. warnings: for Next.js the cache is separate per instance; with 0 instances the service stops. 409 for cron |
| `POST` | `/v1/services/{id}/jobs` | One-off job: the command runs with the image and variables of the service's live deployment, as a Kubernetes Job (for example seed data). 202: queued; at most 3 at a time per project (429), 409 without a live deployment. A sleeping environment wakes for the job, a paused project resumes |
| `GET` | `/v1/services/{id}/jobs` | The last 50 jobs of the service |
| `POST` | `/v1/services/{id}/restore` | Restore a deleted service within 7 days: the service, its volume (if still kept) and its address; its objects are applied again from its last live deployment |

## Templates

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/templates` | The templates (no sign-in needed) |
| `POST` | `/v1/templates/{id}/deploy` | Deploy a template into a project. A direct template (deploy: direct) applies its figala.toml to the project (services, database, volume, generated secrets) and deploys its ready images: no repository, works with an API token too. A repository template: the Figala Deploy App creates a new repository from the template in your GitHub account (on your behalf, so it needs a signed-in session and a linked GitHub account, not an organization API token), the service's source becomes this repository, and the first build starts from its head. Idempotency-Key recommended |

## Deployments

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/deployments/{id}` | The deployment status with its transitions: queued → building → migrating → starting → live, or failed (with failure.code and reason), cancelled, superseded, rolled_back |
| `POST` | `/v1/deployments/{id}/rollback` | Roll back to this earlier live deployment: image, settings and variables together, without rebuild or migration. The database does not roll back: if a migration ran in between, migration_between: true |
| `POST` | `/v1/deployments/{id}/cancel` | Cancel while queued, building or migrating (the build and the migration stop too); a starting deployment cannot be cancelled |
| `GET` | `/v1/deployments/{id}/explanation` | Why a deployment failed and how to fix it (rule-based): the failure code from the reason, the end of the build log and the runtime log around the deployment; the cause found, up to 5 evidence lines, the fix steps. a live deployment with a hint (its address answers with an error) is explained the same way, with failure null; explanation is null for every other one |
| `GET` | `/v1/deployments/{id}/ai-explanation` | The stored AI explanation of a failed deployment (if one was requested), the organization's monthly AI explanations (used, limit, resets_at) and whether the feature is available. For agents the rule-based explanation (explainFailure) is the one to use |
| `POST` | `/v1/deployments/{id}/ai-explanation` | Ask the AI assistant why a deployment failed (dashboard only: a signed-in session with deploy rights). The language model (Anthropic) gets the rule-based diagnosis and the last 100 lines of the build and runtime log with the project's secrets redacted. Once per deployment: a second request returns the stored answer (200); a new one is 201. Counts against the organization's monthly limit (10 without a subscription, 50 with one) |
| `POST` | `/v1/deployments/{id}/ai-explanation/feedback` | Tell whether the AI explanation of a deployment helped (signed-in session) |
| `GET` | `/v1/deployments/{id}/events` | The deployment's live events (SSE): status (the deployment on every change), step (a status transition: from, to, detail, at), agent (a call on the project by an agent or token, from the audit log: action, actor as <user> · <client>, kind cli, mcp or token), end (it reached a final status; the stream closes). A heartbeat every 25 s; resumes after Last-Event-ID. The build log is GET /v1/builds/{id}/logs |

## Environments

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/environments/{id}/variables` | The variables of a scope; secret values do not come out (null). Scope: organization < project < environment < service, the narrower wins |
| `PUT` | `/v1/environments/{id}/variables` | Set variables with merging (null deletes, keys not listed stay). References: ${{<service>.<KEY>}}, ${{<service>.PUBLIC_URL}}, ${{<service>.PRIVATE_URL}}; resolved at deployment. requires says what is needed for the change to take effect |
| `POST` | `/v1/environments/{id}/sleep` | Put a preview, or the production environment of a free project, to sleep: the app goes to 0 instances, the database hibernates, the address wakes it on the first real request (a free app also sleeps by itself after 15 minutes without real traffic). 409 environment.not_preview for production on a paid plan (always awake; scale the service to 0 instead) |
| `POST` | `/v1/environments/{id}/wake` | Wake a sleeping preview or free production environment, as the first request would: above the plan's limit of awake previews, the least recently used one goes to sleep (put_to_sleep). A free app does not stay awake: always_awake true, or waking after the account's 750 awake hours of the month, gets 402 billing.payment_required (always_awake) with the checkout link; a paused project gets 409 (resume it first) |
| `POST` | `/v1/environments/{id}/approve` | Approve the preview of a fork pull request (owner or admin, signed in only): then the build of the PR head starts, without secrets; every new commit needs approval again. Commenting /figala approve on the PR does the same, from a GitHub account linked to Figala |
| `PATCH` | `/v1/environments/{id}/protection` | Who can open an environment's addresses: none (public), figala_login (members of the organization, with Figala sign-in) or, on a preview only, password (the gate's lock page with one password, without the browser's password dialog). The password is stored only as a hash; changing it invalidates every earlier sign-in. Production with figala_login: a template whose first visitor becomes the admin starts so, and an internal tool can stay private; its custom domains are behind the gate too, an apex domain in primary mode does not serve until public. The gate follows within 5 seconds, the route within about a minute. On protected addresses the gate reserves the /_figala/ path |
| `GET` | `/v1/environments/{id}/databases` | The databases of the environment |
| `POST` | `/v1/environments/{id}/databases` | New database with the plan's size: Postgres, or MariaDB or Valkey on the Pro plan (engine). The environment's DATABASE_URL (Valkey: REDIS_URL) variable gets the reference (${{<name>.DATABASE_URL}}) if it has none yet. One per environment; in production with backups (Postgres: WAL every 60 s and a daily base backup; MariaDB: daily dump; Valkey: hourly snapshot; retention per plan), in previews without |

## Before sign-in

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/sandbox/deployments` | Deploy before sign-up (no account): a project in the system organization with a web service and an fsb_ token for 1 hour (upload, build, deploy, variables, database). The app runs behind the access gate: nobody can see it until it is claimed. Limits: 3 a day per IP address (per /64 on IPv6), 300 at a time system-wide, only from free capacity (429 sandbox.daily_limit, 503 sandbox.no_capacity) |
| `GET` | `/v1/sandbox/deployments/{id}` | The sandbox deployment status: active, claimed, publishing, review, published, expired. With the fsb_ token after the claim only {id, status: claimed, stage} (stage: publishing, review or published); poll it while the user claims, then sign in |
| `POST` | `/v1/sandbox/deployments/{id}/claim` | The claim link (RFC 8628 fields): give claim_url to the user unchanged; it lives 15 minutes and a new one replaces the old one. Claiming moves the project to the user's personal organization and revokes the fsb_ token; the agent gets no user token and has to sign in (figala login) |
| `POST` | `/v1/sandbox/deployments/{id}/publish` | Publish a claimed deployment (a free project, no card). A claim starts this by itself, so it is only needed for a deployment claimed before that (idempotent): the start page is checked for phishing patterns; clean → public (the gate is removed, no expiry, the database grows to the plan size with backups), suspicious → manual review |
| `POST` | `/v1/claims/{code}` | Claim a sandbox deployment with the user's signed-in session (not with a token): the project moves to the user's personal organization as a free project (it counts toward the 3 active free projects: 402 free_projects), the agent's token is revoked, and it goes public without a card after the content check (status publishing, then published or review). address chooses <address>.figala.app (the sb- address redirects for 30 days). The claim page /atvetel?code= calls this after showing where the request came from |

## Identity

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/me/agents` | The signed-in user's agents since a time: connected (OAuth tokens issued after the CLI device code or a remote MCP consent; client name and scopes), calls (agent calls on the user's behalf), deployments (started since then in the user's organizations). Only with a user (session or OAuth token) |
| `GET` | `/v1/me` | Who is calling: the authentication type and scopes, the user (terms_accepted: the terms were accepted at the first sign-in) and every organization with its role. With an OAuth token it answers without the Figala-Org header, so an agent learns the organization ids here first; with an fgl_ API token only the token's organization |
| `GET` | `/v1/me/connections` | The agents and the CLI connected to the signed-in user through the browser sign-in (OAuth), per client, with the scopes and since when |
| `DELETE` | `/v1/me/connections/{client_id}` | Revoke the connection of an agent or the CLI: its refresh tokens are revoked, the access tokens expire, the consent is removed (it asks again next time) |
| `GET` | `/v1/me/sessions` | Your signed-in browsers and devices (signed in; no tokens in the response); the current one is marked |
| `DELETE` | `/v1/me/sessions/{id}` | Sign out another browser or device (signed in) |
| `GET` | `/v1/me/deletion` | Whether your account can be deleted, and if not, which organizations block it (you are their only owner and they have projects, members or a subscription). The deletion itself is confirmed by e-mail |

## Domains

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/domains/{id}` | The domain status, the records to set and the warnings |
| `DELETE` | `/v1/domains/{id}` | Delete: removed from routing immediately, the certificate in the next round; 30 days of quarantine. delete_records lists the records to remove from the customer's DNS |
| `PATCH` | `/v1/domains/{id}` | Switch the mode of an apex domain (between redirect and serve, or from the old registrar redirect to either); the records do not change. The Cloudflare path needs deleting and re-adding |
| `GET` | `/v1/domains/{id}/connect` | The fastest way to set the records: the DNS provider and its DNS page, and a one-click link where the provider supports Domain Connect |
| `POST` | `/v1/domains/{id}/check` | Check now (after setting the records) |

## Jobs

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/jobs/{id}` | The status, exit code and cause of the job |
| `GET` | `/v1/jobs/{id}/logs` | The job log: SSE (line, status, end; resumes after Last-Event-ID or ?after=<line number>), ?follow=false only the existing lines, ?format=text plain text. Secrets are masked |

## Configuration

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/config/validate` | Validate figala.toml without a project and without sign-in (the body is the raw TOML); every error at once, with its key path, line and column. warnings names what is valid but probably not meant, for example a reference to a service that does not exist. The schema: https://figala.dev/schema/figala.json |

## Compose

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/compose` | Convert a Docker Compose file to figala.toml, without a project and without sign-in (the body is the raw YAML, at most 64 KiB). Nothing is created or stored. Containers become services; Postgres, MariaDB or Redis becomes the managed database; addresses, users and passwords of the database become references; secret values are never copied: they are generated, or listed in set_after. notes says what has no equivalent; errors lists what to fix by hand before applying it (valid is false then) |

## Databases

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/databases/{id}` | The database status |
| `PATCH` | `/v1/databases/{id}` | The connection pooler (PgBouncer, transaction mode) on/off and the extensions. With the pooler on, DATABASE_URL and PG* point to pg-<name>-pool, DATABASE_URL_DIRECT always to the primary (for migrations, LISTEN/NOTIFY); the change reaches the apps with the next deployment. PostGIS is not on the standard image: 409 database.postgis_needs_new_cluster, enable it with a restore (POST /v1/databases/{id}/restore with extensions) |
| `DELETE` | `/v1/databases/{id}` | Permanent deletion: the confirm parameter is the database name |
| `POST` | `/v1/databases/{id}/restore` | Restore to a point in time (target_time, RFC 3339), to the state of a base backup (backup_id) or to the latest state: a new cluster from the backup, the old one lives until the swap. If there was no transaction after the target time, the latest state comes (fallback: true, actual_time is the actual time). On the free plan there is no point-in-time restore: target_time gets 402 billing.payment_required (free_limit) with the checkout link; the latest state and the daily backups of the last 3 days work |
| `GET` | `/v1/databases/{id}/restores` | The restores of the database, newest first |
| `GET` | `/v1/databases/{id}/restore-tests` | The report of the monthly restore tests (tables, rows, duration, problems found; without customer data), newest first |
| `POST` | `/v1/databases/{id}/restore-tests` | Manual restore test now: a temporary cluster from the backup, tables and rows counted, deleted at the end. The scheduled test runs once a month by itself |
| `GET` | `/v1/restores/{id}` | The restore status: restoring → ready → swapping → swapped; failed, cancelled |
| `DELETE` | `/v1/restores/{id}` | Cancel: the restored cluster is deleted, the old one stays |
| `POST` | `/v1/restores/{id}/swap` | Swap: the finished restore becomes the database; the internal address and DATABASE_URL do not change, the services that connect to it restart by themselves, and the old cluster is deleted after they moved over (its backup is kept for the retention period) |
| `PATCH` | `/v1/databases/{id}/public-access` | Public access on/off: <name>--<project>.db.figala.app:5432, production environment only, with an IP list (when on, at least one CIDR; everyone: 0.0.0.0/0). sslmode=require is enough for every client; verify-full with the CA from GET /v1/databases/{id}/ca |
| `GET` | `/v1/databases/{id}/shares` | The projects that read this database |
| `POST` | `/v1/databases/{id}/shares` | Let another project of the organization read this Postgres database (production environments, at most 3 projects per database). Owners and admins only. Both projects need a paid plan: 402 billing.payment_required for the one on the free plan. 202: the role and the network path open within about a minute (ready); a deployment that uses the reference waits for it |
| `GET` | `/v1/databases/{id}/shares/{share}` | The share status: creating → ready; ended |
| `DELETE` | `/v1/databases/{id}/shares/{share}` | Stop sharing: the network path closes and the role is dropped within about a minute; a query already running is cut about two minutes later. The variable the share created is removed from the reading project |
| `GET` | `/v1/databases/{id}/shares/{share}/credentials` | The read-only login of the share (admin scope, every read is in the audit log). The address is internal: it answers only to the reading project |
| `GET` | `/v1/databases/{id}/ca` | The cluster's own CA (PEM) for verify-full; the same after a restore |
| `POST` | `/v1/databases/{id}/query` | Data browser (Postgres): one SQL statement with parameters. read (default, deploy scope): with the read-only role, in a read-only transaction; write (admin scope): as the owner, in one transaction. Row limit (default 200, at most 5000), timeout (default 15, at most 60 s), cells as text, cut at 10,000 characters. Every query is logged (with the SQL hash). 422 query.sql_error: the Postgres error (pg_code, position); 422 query.timeout; 409 query.not_available (being created, asleep) or query.engine (MariaDB, Valkey); 429 query.busy (two at a time per database) |
| `GET` | `/v1/databases/{id}/usage` | Current use of a Postgres database: size, connections and their maximum, cache hit ratio, commits, rollbacks, deadlocks, number of tables and the installed extensions (measured with a fixed statistics query, cached for 30 seconds) |
| `GET` | `/v1/databases/{id}/metrics` | The processor (cores) and the memory (bytes) of the database over time, with its limits; any engine. The range is 1h, 6h, 24h, 7d or 30d, within the plan's look-back |
| `GET` | `/v1/databases/{id}/credentials` | The credentials (user, password, internal and public connection string); admin scope, every read is recorded in the audit log |
| `POST` | `/v1/databases/{id}/tunnel` | A ticket for the database tunnel (figala db connect, db shell, run): open a WebSocket to url within 60 seconds with the subprotocols figala-tunnel.v1 and ticket.<ticket>; binary messages carry the TCP stream to the database inside the cluster. One use per ticket; admin scope, recorded in the audit log. The database login still needs its credentials |
| `GET` | `/v1/databases/{id}/backups` | The backup status and the base backups, newest first. WAL is continuous (60 s), the base backup daily |
| `POST` | `/v1/databases/{id}/undelete` | Bring a deleted Postgres database back from its backup, to its latest archived state: a new cluster is built from the backup and takes over the old address and credentials; the automatic DATABASE_URL returns if its place is free |

## Export

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/exports/{id}` | The export status with its parts; when ready, a one-hour signed download link for every finished part (each request gives a new one and is recorded in the audit log) |
| `GET` | `/v1/exports/{id}/file` | One file of a finished export, as a stream; the address is the `download_url` of GET /v1/exports/{id}, its signature is the authorization (no token needed), and `Range` requests resume a broken download |

## File storage

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/buckets/{id}` | The bucket: status, endpoint, public address, measured size, key id (without the secret) |
| `PATCH` | `/v1/buckets/{id}` | Public or private. When public, the files can be read under public_url (without listing), the address is live within 1-2 minutes (public_ready) |
| `DELETE` | `/v1/buckets/{id}` | The bucket and all its files are deleted permanently; the key and the public address stop immediately. Confirm with ?confirm=<bucket name> |
| `GET` | `/v1/buckets/{id}/credentials` | The S3 credential (endpoint, region, bucket, key, secret, public address; env with the variable names); admin scope, every read is recorded in the audit log. 409: the key is still being created |
| `GET` | `/v1/buckets/{id}/objects` | Browse the file storage: the files and the folders under a prefix (folder path ending with /), at most 200 files a page (next_cursor); only names, sizes and times, read with the bucket's own key |
| `DELETE` | `/v1/buckets/{id}/objects` | Delete one file for good; only from the dashboard (a signed-in session, not a token). The app deletes files over S3 with the bucket's own key |
| `POST` | `/v1/buckets/{id}/objects/link` | A signed address for one file, valid for 15 minutes: download (GET; inline for display; 404 when there is no such file) or, with upload: true, upload (PUT, straight to the storage; send the file's content-type, a public file is served with it). Every address is recorded in the audit log (the key, not the address) |
| `POST` | `/v1/buckets/{id}/objects/previews` | Signed display addresses for up to 60 files at once, valid for 15 minutes (the image grid of the file manager). One request is one entry in the audit log, with the number of files |
| `POST` | `/v1/buckets/{id}/keys` | Key rotation: the new key is ready within a minute; the old one stops after 24 hours, or with revoke_previous: now every earlier key stops immediately. The services get the new one with the next deployment |

## Builds

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/builds/{id}` | The build status, with the scan summary |
| `GET` | `/v1/builds/{id}/logs` | The build log. SSE by default: line (id: container:line, data: container, n, t, time), status (status, cold_start) and end events, a heartbeat every 25 s; resumes after Last-Event-ID or ?after=. ?follow=false: only the existing lines; ?format=text: plain text, with the time in front of each line on &timestamps=true. The free plan can search back 1 day, other plans 30 |
| `GET` | `/v1/builds/{id}/scan` | The full scan report (gitleaks, osv-scanner, .env); without secret values |

## API tokens

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/tokens` | The API tokens of the organization (without the full token) |
| `POST` | `/v1/tokens` | Issue an API token; the full token appears only in this response |
| `DELETE` | `/v1/tokens/{id}` | Revoke a token; the next request gets 401 |

## Audit log

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/audit` | The audit log of the organization, newest first, with the name of the target (target.name) for projects, services, environments, databases, domains and buckets; format=csv exports at most 5000 rows of the filter |

## CLI

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/cli` | The CLI configuration (client_id, endpoints) |

## Admin

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/admin/overview` | Platform admin: the open abuse cases by deadline, the actual memory use of the machines, the build queue, the mail gateway queue and what waits for approval |
| `GET` | `/v1/admin/acquisition` | Platform admin: how far signups got by the source they named (project, live deployment, returning, paying) and how the first project was made; totals only |
| `POST` | `/v1/admin/cli-kliens` | Platform admin: registration of the CLI OAuth client (idempotent) |
| `POST` | `/v1/admin/cursor-kliens` | Platform admin: registration of Cursor's MCP OAuth client (idempotent, without a secret) |
| `GET` | `/v1/admin/node-recoveries` | Platform admin: node-loss recoveries: status, affected databases, the fencing record |
| `POST` | `/v1/admin/node-recoveries/{id}/approve` | Platform admin: approve a recovery waiting for approval; then the node is fenced (confirmed power-off) and the restore runs |
| `POST` | `/v1/admin/node-recoveries/{id}/retry` | Platform admin: retry after an unconfirmed fencing (after the manual check of the runbook) |
| `POST` | `/v1/admin/mail/projects/{id}/unsuspend` | Platform admin: lift the suspension of app email sending; the tier returns to the one before the suspension, the reason goes to the audit log |
| `GET` | `/v1/admin/abuse/cases` | Platform admin: the abuse queue by deadline (open, investigating, action_taken, appealed), with the actions |
| `POST` | `/v1/admin/abuse/cases` | Platform admin: open an abuse case by hand (provider signal, e-mailed notice, authority order); the level and the deadline follow chapter 7.5 |
| `POST` | `/v1/admin/abuse/reports` | Platform admin: record a notice received by e-mail, from a provider or an authority (DSA Art. 16); opens cases for the hosted addresses and confirms receipt |
| `GET` | `/v1/admin/abuse/cases/{id}` | Platform admin: one abuse case with its actions |
| `POST` | `/v1/admin/abuse/cases/{id}/actions` | Platform admin: one-button action on a case (host name block with the notice page, egress lock, service stop, app email suspension, project or organization stop); applied within seconds |
| `POST` | `/v1/admin/abuse/actions/{id}/lift` | Platform admin: lift an active action, with the reason |
| `POST` | `/v1/admin/abuse/cases/{id}/decision` | Platform admin: the decision on a case |
| `POST` | `/v1/admin/abuse/cases/{id}/appeal` | Platform admin: record the customer's objection (within 6 months of the decision) |
| `POST` | `/v1/admin/abuse/cases/{id}/appeal-decision` | Platform admin: decide the objection; if possible a person other than the original decider (otherwise single_reviewer: true, and the answer says so); an upheld objection lifts every active action |
| `GET` | `/v1/admin/contract-statements` | Platform admin: cancellations and withdrawals sent without signing in, the open ones; ?all=true adds the handled ones |
| `PATCH` | `/v1/admin/contract-statements/{id}` | Platform admin: execute a statement (cancellation at the end of the paid period, withdrawal with the time of receipt, both confirmed by e-mail) or close it with a note |
| `GET` | `/v1/admin/expert-requests/{id}` | Platform admin: an expert request with the attached logs |
| `PATCH` | `/v1/admin/expert-requests/{id}` | Platform admin: move a request on (in_progress with an optional ticket reference, done, cancelled) |
| `GET` | `/v1/admin/support-tickets` | Platform admin: the support queue: tickets waiting for our reply, paid plans first, then by due time; ?all=true adds the answered and closed ones. Metadata only (sender, subject, times), no mail body |
| `PATCH` | `/v1/admin/support-tickets/{id}` | Platform admin: close a ticket (no reply needed), mark it answered elsewhere (the clock stops), or reopen it (the clock starts now) |
| `GET` | `/v1/admin/incidents` | Platform admin: incidents (hidden ones too) with their updates, and maintenance windows with the notification state |
| `POST` | `/v1/admin/incidents` | Platform admin: open an incident on the status page (status.getfigala.com) and the dashboard banner |
| `POST` | `/v1/admin/incidents/{id}/updates` | Platform admin: a public update (status and text; impact, components and title may change). resolved closes it, another status reopens it |
| `PUT` | `/v1/admin/incidents/{id}/postmortem` | Platform admin: publish or correct the postmortem of a resolved incident |
| `POST` | `/v1/admin/maintenance` | Platform admin: announce maintenance (planned at least 5 days ahead; security with a reason). The announcement goes to the dashboard banner, by email and the channels to every organization with a project, and to the status page; a reminder 24 hours before |
| `POST` | `/v1/admin/maintenance/{id}` | Platform admin: cancel a maintenance window before it starts (the customers are told), or end a running one early |
| `GET` | `/v1/admin/imports/{id}/invoice` | Platform admin: the uploaded invoice of a migration credit request (PDF) |
| `POST` | `/v1/admin/imports/{id}/credit` | Platform admin: approve (the credit is granted at once) or reject a migration credit request |
| `GET` | `/v1/admin/ads` | Platform admin: the ads of figala.dev by campaign, ad and country, from the visit to the revenue; ?format=csv the full table |
| `GET` | `/v1/admin/payouts` | Platform admin: agency commissions to pay (approved, unpaid invoices); ?format=csv the transfer list |
| `POST` | `/v1/admin/commission-statements/{sid}/approve` | Platform admin: manual approval of an agency VAT invoice (then it goes to the transfer list) |
| `POST` | `/v1/admin/commission-statements/{sid}/paid` | Platform admin: paying out the commission with the reference of the bank transfer |
| `POST` | `/v1/admin/orgs/{id}/credits` | Platform admin: a credit after the evidence: migration (monthly: 100% for two months; annual: balance with two months' fees), student (1 Pro project for 12 months), oss (1 Pro project until revoked) |
| `GET` | `/v1/admin/price-changes` | Platform admin: price changes with the outcome per organization (kept_old: a Consumer did not accept; a termination under Terms 9.3 is a human decision) |
| `POST` | `/v1/admin/price-changes` | Platform admin: announce a price change of a catalog item (Terms 6.7): the new Stripe price, the reason (goes to the customers), effective at least 60 days later. Business customers are informed, Consumers are asked to accept. |
| `POST` | `/v1/admin/price-changes/{change}/cancel` | Platform admin: withdraw an announced price change before it takes effect; the notified organizations get an e-mail that the price does not change |
| `POST` | `/v1/admin/orgs/{id}/terminate` | Platform admin: termination by Figala without cause: ends after 60 days, the fee for the time after the end is refunded with a credit note, the data can be downloaded for 76 days; the customer gets an email |
| `POST` | `/v1/admin/credits/{cid}/revoke` | Platform admin: revoke a €0 credit (open source, student); the project goes back to the paid item |

## Pricing

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/pricing` | The price list (public): every price is net, the same number for individuals and businesses; checkout adds the local tax before the order. With customer_type=consumer and country, tax and gross carry that tax too (calculated by Stripe Tax, cached for a day per country) |

## Feedback

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/feedback` | Feedback to the Figala team from a signed-in user: general text (the dashboard's Feedback link) or whether a failure explanation helped (failure_explanation with deployment_id). Not with an API token; at most 30 a day per user |

## Support

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/support/expert-requests` | The organization's expert help requests with status and amounts |
| `POST` | `/v1/support/expert-requests` | Order expert help (01. 1.9): quick_fix 49 € or rescue 149 € net, charged at once, with VAT where it applies (consumers outside the United Kingdom pay none on this work), on an invoice from Figala (owner or billing role, signed in or CLI; not with an API token or over MCP), a custom quote without payment (developer too), or migration: the free move of one app from another platform for the first 20 organizations, once per organization (developer too, no project needed). The work is done by Figala; the attached logs are visible to the developer who works on the request. A failed charge leaves the request payment_failed (the invoice is voided); fix the payment method on the billing page and order again. If the bank asks the buyer to approve the payment (3D Secure), the request stays requested with a payment_url: open it within 23 hours to approve the payment or to pay with another card |
| `GET` | `/v1/support/expert-requests/preview` | The total before ordering, with VAT from your billing address and tax ID (a consumer sees the gross price before the order button). For migration: places_total, places_left and whether this organization has asked already (requested) |

## Contract-statements

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/contract-statements` | Cancel a contract or withdraw from it without signing in (public; the forms on figala.dev/cancel and figala.dev/withdraw). The confirmation goes to confirmation_email at once; Figala carries it out within one business day. The answer does not tell whether the contract exists. Signed in, use POST /v1/orgs/{id}/cancellations and /withdrawals: they take effect at once |

## Privacy-complaints

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/privacy-complaints` | Complain about how Figala handles personal data, without signing in (public; the form on figala.dev/privacy-complaint). The confirmation goes out at once, the outcome by e-mail |

## Abuse-reports

| Method | Path | What it does |
|---|---|---|
| `POST` | `/v1/abuse-reports` | Report illegal content or abuse on an app hosted on Figala, without signing in (public; the form on figala.dev/report; Digital Services Act, Article 16). With an e-mail address the confirmation goes out at once and the decision follows; missing tells what the notice still lacks |

## Status

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/status` | The platform's incidents (open ones and the last 90 days, with updates and postmortems) and maintenance windows (public). The live component checks are on https://status.getfigala.com, which runs outside the platform |

## Migration

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/imports` | The organization's migrations from another platform (the last 50), with the report and the state of each step |
| `POST` | `/v1/imports` | Start a migration: the compatibility report for an app from Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable or Bolt. Give repo (in the organization's GitHub installation; Figala reads it) or files (path → content, at most 300 files and 2 MB). The report lists what is tied to the old platform (@vercel/* packages, edge runtime, Netlify Functions, platform config files, …) with the replacement on Figala |
| `GET` | `/v1/imports/{id}` | One migration: the report, the imported variables (keys only), the database import (queued, running, done or failed, with the table and row counts) and the migration credit request |
| `GET` | `/v1/imports/{id}/report` | The compatibility report of a migration: the framework, and each finding with its files and the replacement |
| `POST` | `/v1/imports/{id}/variables` | Paste the old platform's .env onto a service: every value becomes a secret; the old platform's own variables (VERCEL_*, NETLIFY_*, RAILWAY_*, RENDER_*, HEROKU_*, KOYEB_*, PORT, NODE_ENV) and FIGALA_* are skipped. The response has the keys only. A new deployment picks them up |
| `POST` | `/v1/imports/{id}/database` | Copy the old Postgres database into a ready Postgres database of the project (pg_dump \| pg_restore --clean, then the row count of every table is compared). Asynchronous: poll GET /v1/imports/{id} until database.status is done or failed. Existing tables of the target with the same names are replaced, so use a fresh database. The source address is stored encrypted and deleted when the import ends |
| `PUT` | `/v1/imports/{id}/invoice` | Upload the old provider's last invoice (PDF, at most 5 MB, as the raw body) for the migration credit (two months' fees; once per organization). A Figala admin checks it and decides; owner or billing role |

## Notification-channels

| Method | Path | What it does |
|---|---|---|
| `DELETE` | `/v1/notification-channels/{id}` | Remove a channel; its pending deliveries are cancelled and it leaves every rule (owner, admin) |
| `PATCH` | `/v1/notification-channels/{id}` | Enable a disabled channel again; the failure counter resets (owner, admin) |
| `POST` | `/v1/notification-channels/{id}/test` | Send a test message (event type ping) to the channel, regardless of the rules (owner, admin) |
| `GET` | `/v1/notification-channels/{id}/deliveries` | The last 50 deliveries of the channel: event, status, attempts, the response code and a short reason |
| `POST` | `/v1/notification-channels/{id}/deliveries/{did}/retry` | Send a failed or cancelled delivery again, with the same event id; the retry schedule starts over (owner, admin) |

## Webhooks

| Method | Path | What it does |
|---|---|---|
| `DELETE` | `/v1/webhooks/{id}` | Remove a webhook (owner, admin) |
| `POST` | `/v1/webhooks/{id}/test` | Send a signed ping event to the webhook (owner, admin) |
| `POST` | `/v1/webhooks/{id}/secret` | A new signing secret, shown only in this response; for 24 hours every request carries a second v1 signature with the previous secret (owner, admin) |
| `GET` | `/v1/webhooks/{id}/deliveries` | The last 50 deliveries of the webhook |

## Invitations

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/invitations/{iid}` | The invitation for the invitee (signed in with the address it was sent to): the organization, the role, who invited, until when it is valid |
| `POST` | `/v1/invitations/{iid}/accept` | Accept the invitation: the signed-in user becomes a member with the invited role |
| `POST` | `/v1/invitations/{iid}/reject` | Decline the invitation |

## Deleted-projects

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/deleted-projects` | Deleted projects of the organization that can still be restored (7 days after the deletion, unless permanent erasure was requested) |
| `POST` | `/v1/deleted-projects/{id}/restore` | Restore a deleted project within 7 days: its volumes, databases, file storage, variables and images are the old ones; its apps start again. A paid project stays paid if its paid period has not ended, otherwise it returns to the free plan if it fits, or stays stopped. Custom domains, app e-mail domains and SMTP credentials are added again (domains_to_reattach). |
| `POST` | `/v1/deleted-projects/{id}/erase` | Erase a deleted project permanently at once, without waiting for the end of the 7-day restore period (Data Processing Agreement 9.2): namespace, volumes and databases within minutes, file storage and backups at the next clean-up, images within a day. Cannot be undone. |

## Legal documents

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/legal` | The legal documents (public): version, status (draft until it is final), and the versions to accept at checkout (terms, dpa, aup) |
| `GET` | `/v1/legal/{id}` | A legal document in Markdown (public); the version and the status in the x-figala-document-* headers. The contract documents (terms, aup, dpa, withdrawal) are also in the contract language of consumers in Germany, Spain, France, Italy, Poland and Romania |

## Agency

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/agency` | The agency workspace of the organization: settings, the own site and until when it runs with the Pro limits, paying clients, limits. 404 agency.not_registered when the organization has none |
| `POST` | `/v1/agency` | Register an agency workspace: free, no card. In an organization you own or administer, or in a new one. One workspace per owner; the email address must be confirmed |
| `PATCH` | `/v1/agency` | Change the settings of the workspace (owner or admin): name, contact address, the legal details and signer used in documents |
| `DELETE` | `/v1/agency` | Close the workspace (owner, signed in). Not possible while a client connection is live; the data stays and comes back when you register again |
| `PUT` | `/v1/agency/own-site` | Choose the agency's own site: that project runs with the Pro limits free of charge for 30 days, then as long as at least one client pays |
| `GET` | `/v1/agency/overview` | Everything for the first page of the workspace in one call: what waits for the agency, the board in numbers, projects by phase, the revenue (null unless you are an owner, admin or billing member; with a token: admin scope), a 30-day series and the newest events |
| `GET` | `/v1/agency/revenue` | The agency's share: the rate, the expected monthly part per client, this quarter, twelve months and the entries. Statements, the invoice and the bank account are under /v1/orgs/{id}/partner |
| `GET` | `/v1/agency/events` | The timeline of the workspace, a client or a project, newest first |
| `GET` | `/v1/agency/export` | The whole workspace in one ZIP: JSON files, the documents as PDF and the uploaded files. Private links are not in it |
| `GET` | `/v1/agency/links` | The connections with clients' organizations, live and ended |
| `DELETE` | `/v1/agency/links/{org}` | End the connection with a client's organization: the access and the share stop at once, the client gets an email, repositories of the agency are disconnected. What runs keeps running |
| `GET` | `/v1/agency/clients` | Leads and clients: the cards of the board with their projects and open items |
| `POST` | `/v1/agency/clients` | Add a lead or client. The answer carries the private link of the client room |
| `GET` | `/v1/agency/clients/{id}` | A client with everything about it: projects (project_cards), documents, tasks, files, launches, reports and the newest events |
| `PATCH` | `/v1/agency/clients/{id}` | Change the card: contact, legal details for documents, the column on the board, values, the next step; room_enabled closes or opens the client room |
| `DELETE` | `/v1/agency/clients/{id}` | Delete the card: it can be restored for 30 days, then its data is erased (signed documents stay). Not possible while the connection with its organization is live |
| `POST` | `/v1/agency/clients/{id}/restore` | Restore a deleted card |
| `POST` | `/v1/agency/clients/{id}/notes` | An internal note on the timeline; the client never sees it |
| `POST` | `/v1/agency/clients/{id}/room-link` | A new private link for the client room; the old one stops working at once |
| `GET` | `/v1/agency/projects` | The projects of clients, in the agency's organization and in the clients' own, with the newest version, deployment and launch |
| `POST` | `/v1/agency/projects` | A project for a client: a new one in the agency's organization on the free limits (up to 5 at once, one more for each paying client, 25 at most), or an existing one (project_id) |
| `GET` | `/v1/agency/projects/{id}` | A project with its versions, comments, launch checklist and invitation, tasks, documents, reports and newest events. The id is the agency project's or the Figala project's |
| `PATCH` | `/v1/agency/projects/{id}` | The phase before launch (building, review, approved) and the deadline |
| `DELETE` | `/v1/agency/projects/{id}` | Take the project off the client's card. The project itself stays where it is |
| `GET` | `/v1/agency/projects/{id}/versions` | The versions shown to the client, newest first |
| `POST` | `/v1/agency/projects/{id}/versions` | Name what is live now as a new version (figala share): the client sees it in the room, comments, approves or asks for changes. No email goes out; hand over room_url |
| `GET` | `/v1/agency/projects/{id}/comments` | Comments of the client and the agency |
| `POST` | `/v1/agency/projects/{id}/comments` | Comment or reply (parent_id); the client sees it in the room |
| `GET` | `/v1/agency/projects/{id}/checklist` | The launch checklist, measured by the platform: live deployment, domain, certificate, mail records, database backup, approved version, signed contract, payment method |
| `GET` | `/v1/agency/projects/{id}/launch` | The checklist and the state of the launch invitation |
| `POST` | `/v1/agency/projects/{id}/launch` | Invite the client to take the project over (owner or admin): the client opens the link, chooses Pro or Business and pays; the project moves to the client's organization without downtime, and the agency keeps working on it |
| `DELETE` | `/v1/agency/projects/{id}/launch` | Withdraw the open launch invitation |
| `GET` | `/v1/agency/projects/{id}/reports` | The monthly reports of a project |
| `POST` | `/v1/agency/projects/{id}/reports` | Make or refresh the report of a month from measured data; a report already sent does not change |
| `POST` | `/v1/agency/versions/{id}/present` | Put an earlier version back live from the same image, without a build. migration_between: a migration ran since, and the database does not go back |
| `PATCH` | `/v1/agency/comments/{id}` | Close or reopen a comment |
| `GET` | `/v1/agency/tasks` | Tasks of the team and requests of clients |
| `POST` | `/v1/agency/tasks` | Add a task, or note a request the client made by phone or email |
| `GET` | `/v1/agency/tasks/{id}` | A task or request |
| `PATCH` | `/v1/agency/tasks/{id}` | Change it, move it on, or answer the client (reply) |
| `DELETE` | `/v1/agency/tasks/{id}` | Delete a task |
| `GET` | `/v1/agency/documents` | Proposals, contracts and other documents |
| `POST` | `/v1/agency/documents` | A draft from a template, your own Markdown or an uploaded PDF. preview.missing lists the variables without a value; nothing goes out until you send it |
| `GET` | `/v1/agency/documents/{id}` | A document with its text, items, preview and chained record |
| `PATCH` | `/v1/agency/documents/{id}` | Change a draft |
| `DELETE` | `/v1/agency/documents/{id}` | Delete a draft; a finished document only a signed-in person deletes |
| `POST` | `/v1/agency/documents/{id}/send` | Send it to the signers: the text is frozen and gets a SHA-256 fingerprint. mails says for each address whether the email went out; url is the private page |
| `POST` | `/v1/agency/documents/{id}/remind` | Remind those who have not signed yet, at most once a day |
| `POST` | `/v1/agency/documents/{id}/void` | Withdraw a document that is out for signature; its link closes |
| `POST` | `/v1/agency/documents/{id}/duplicate` | A new draft with the same text and items |
| `POST` | `/v1/agency/documents/{id}/sign` | The agency's own signature: only a signed-in person (owner or admin) in the dashboard; tokens and agents cannot sign |
| `GET` | `/v1/agency/documents/{id}/pdf` | The document as PDF: a preview of a draft, or the frozen text with the signatures and the record |
| `GET` | `/v1/agency/documents/{id}/record` | Check the chained record: whether every link matches and the text still has the frozen fingerprint |
| `GET` | `/v1/agency/templates` | The six built-in templates and your own; variables lists what the text may use |
| `POST` | `/v1/agency/templates` | Save your own template |
| `GET` | `/v1/agency/templates/{id}` | A template with its text |
| `PATCH` | `/v1/agency/templates/{id}` | Change your own template |
| `DELETE` | `/v1/agency/templates/{id}` | Delete your own template; documents made from it stay |
| `GET` | `/v1/agency/files` | Uploaded files |
| `POST` | `/v1/agency/files` | Upload a file: the raw bytes in the body. PDF, PNG, JPEG or WebP, 5 MB at most, 500 MB for the workspace |
| `GET` | `/v1/agency/files/{id}` | Download a file |
| `DELETE` | `/v1/agency/files/{id}` | Delete a file; one that a document uses stays |
| `GET` | `/v1/agency/forms` | The contact forms: url is a ready page, html is the form for your own site |
| `POST` | `/v1/agency/forms` | Add a contact form; each message becomes a lead on the board |
| `PATCH` | `/v1/agency/forms/{id}` | Change a form or turn it off (enabled: false) |
| `DELETE` | `/v1/agency/forms/{id}` | Delete a form; its leads stay |
| `GET` | `/v1/agency/reports` | The monthly reports of every client |
| `GET` | `/v1/agency/reports/{id}` | A monthly report |
| `PATCH` | `/v1/agency/reports/{id}` | The agency's sentence, and approving (approved) or skipping (skipped) the report |
| `POST` | `/v1/agency/reports/{id}/send` | Email the report to the client; from then on the room shows it too |

## Public

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/public/agency/logos/{sha}` | The logo of an agency, by the SHA-256 the public pages carry |
| `GET` | `/v1/public/agency/rooms/{token}` | The client room behind a private link: the client's sites with their versions and comments, documents to sign, requests and sent reports |
| `POST` | `/v1/public/agency/rooms/{token}/wake` | Wake the sleeping free projects of the room, so that the frame shows the running site |
| `POST` | `/v1/public/agency/rooms/{token}/comments` | The client's comment on a project, a version, a page or a point of a page |
| `POST` | `/v1/public/agency/rooms/{token}/versions/{vid}/decision` | The client approves a version or asks for changes |
| `POST` | `/v1/public/agency/rooms/{token}/requests` | The client asks for something; it lands among the agency's tasks |
| `GET` | `/v1/public/agency/documents/{token}` | The signing page: before the emailed code only the title and masked addresses (access: false), after it the full text |
| `POST` | `/v1/public/agency/documents/{token}/code` | Email a six-digit code to a signer: valid for 10 minutes, five an hour |
| `POST` | `/v1/public/agency/documents/{token}/verify` | Check the code (five tries). An HttpOnly cookie then opens the document for 12 hours |
| `POST` | `/v1/public/agency/documents/{token}/sign` | Sign the document, or accept the proposal, with a typed or drawn signature and explicit consent |
| `POST` | `/v1/public/agency/documents/{token}/decline` | Decline the document, with a reason if you like |
| `GET` | `/v1/public/agency/documents/{token}/pdf` | The document as PDF for the signer |
| `GET` | `/v1/public/agency/launch/{token}` | The launch invitation: the project, the agency, the offered plan and until when it is open |
| `POST` | `/v1/public/agency/launch/{token}/accept` | Accept the invitation, signed in on figala.dev: into an organization where you are an owner or billing member, or a new one. 202 with checkout_url when a payment comes first; the project moves with it |
| `GET` | `/v1/public/agency/forms/{id}` | A contact form of an agency |
| `POST` | `/v1/public/agency/forms/{id}` | Send the form: JSON answers 201; a plain HTML form (form-encoded) is sent back to the form's page with ?sent=1 or ?error= |

## Reference

| Method | Path | What it does |
|---|---|---|
| `GET` | `/v1/openapi.json` | This document |
