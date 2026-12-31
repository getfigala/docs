---
description: Deploy a folder before you have a Figala account, then take the app over with a claim link; the limits of a deployment before sign-in.
updated: 2026-12-29
nav: Deploy before sign-in
---

# Deploy before sign-in

You can deploy a folder before you have an account. The app builds and runs at once, but only the person who claims it
can open it. This is how an agent shows you a live app first and asks you to sign up after.

```bash
npx figala@latest deploy        # nobody signed in: deploys anyway, and ends with the link to take the app over
npx figala@latest claim         # a new link, when that one has expired
```

From CLI 0.4.4 the claim link is the last line of `figala deploy`, and `claim_url` in its JSON; with earlier versions run
`figala claim`. The local MCP server's `deploy` and `deployment_status` tools return `claim_url` too.

## What you can do before sign-in

| Yes | No |
|---|---|
| deploy the folder, again and again | a custom domain |
| set variables, in `figala.toml` | app email |
| a database | a volume |
| read the logs | making the app public |

A `figala.toml` in the folder applies here too, within these limits: the settings of one service, one Postgres and the
variables. It is also the only way to set a variable before sign-in: `figala env set` needs an account. Write plain values, and
`{ generate = "secret" }` for a session secret; the key of another provider waits until you sign in. What waits until you sign in (further services, volumes, file storage, email, custom domains) is left out, and
`config.warnings` in the result names each part. The CLI does this from 0.3.0; earlier versions ignore the file before
sign-in.

The app's address works from the start, but nobody can open the app until it is claimed. The page there says when the app is
deleted, and has one line to copy for your agent: it asks for the claim link. A request without a browser gets `403` with the
same facts, so a `403` at the address is normal before the claim.

## The rules

- **One hour.** An app that nobody claims is deleted after one hour. Opening the claim link keeps the app and the link for
  another hour, so there is time to sign up and confirm your email. Three hours after the deploy is the limit.
- **A claim link works for 15 minutes** until someone opens it. The CLI asks for it when the app is live, and a second `figala deploy` gives the
  same link while it works. `figala claim` makes a new one and cancels the previous one. If the link has expired, its page
  has a line to copy for your agent.
- **Whoever accepts the link gets the app.** Do not forward it; an agent gives it to you unchanged and never opens it
  itself.
- **After the claim** the app is a free project in your personal organization, at the address you choose
  (`<name>.figala.app`); after a short content check anyone can open it. No card is needed. The agent's temporary
  access ends: to continue, it signs in (`figala login`), and the next `figala deploy` in the folder updates the same project.
- **Three new apps in 24 hours** from one network address (`sandbox.daily_limit`; with IPv6, one `/64` network). Everybody behind the
  same address counts together, for example an office. Deploying the same folder again does not count. The answer says when the next one
  is possible (`retry_after`), and signing in works at once: signed-in deployments have no such limit.
- **When the platform is busy** it may refuse deployments before sign-in (`sandbox.no_capacity`). Sign in, or try again later.

## For an agent

```bash
figala deploy --json           # result: url, claim_url, claim_expires_at, next_step
figala claim --json            # a new claim_url; the previous one stops working
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

The API behind it: `POST https://api.figala.dev/v1/sandbox/deployments` without authentication returns the deployment
and a temporary `agent_token`; `PUT /v1/projects/{project_id}/config` with that token applies the text of a
`figala.toml`; `POST /v1/sandbox/deployments/{id}/claim` returns `claim_url`, `user_code`, `expires_in`
and `interval`. Poll `GET /v1/sandbox/deployments/{id}` every `interval` seconds until `status` is `claimed`. The full
sign-in guide for agents: `https://figala.dev/auth.md`.
