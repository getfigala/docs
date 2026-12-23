---
description: Deploy a folder before you have a Figala account, then take the app over with a claim link; the limits of a deployment before sign-in.
updated: 2026-12-23
nav: Deploy before sign-in
---

# Deploy before sign-in

You can deploy a folder before you have an account. The app builds and runs at once, but only the person who claims it
can open it. This is how an agent shows you a live app first and asks you to sign up after.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

The local MCP server's `deploy` tool returns the claim link (`claim_url`) directly.

## What you can do before sign-in

| Yes | No |
|---|---|
| deploy the folder, again and again | a custom domain |
| set variables | app email |
| a database | a volume |
| read the logs | making the app public |

A `figala.toml` in the folder applies here too, within these limits: the settings of one service, one Postgres and the
variables. What waits until you sign in (further services, volumes, file storage, email, custom domains) is left out, and
`config.warnings` in the result names each part. The CLI does this from 0.3.0; earlier versions ignore the file before
sign-in.

The app's address works from the start, but everyone except the claimer sees a neutral page until it is claimed.

## The rules

- **One hour.** An app that nobody claims is deleted after one hour.
- **A claim link works for 15 minutes.** Asking for a new one (`figala claim`) cancels the previous one, so an agent
  creates it when you are ready to open it.
- **Whoever accepts the link gets the app.** Do not forward it; an agent gives it to you unchanged and never opens it
  itself.
- **After the claim** the app is a free project in your personal organization, at the address you choose
  (`<name>.figala.app`); after a short content check anyone can open it. No card is needed. The agent's temporary
  access ends: to continue, it signs in (`figala login`).
- **A daily limit** applies per network address, and the platform may refuse deployments before sign-in when it is
  busy (`sandbox.daily_limit`, `sandbox.no_capacity`). Signed-in deployments have no such limit.

## For an agent

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

The API behind it: `POST https://api.figala.dev/v1/sandbox/deployments` without authentication returns the deployment
and a temporary `agent_token`; `PUT /v1/projects/{project_id}/config` with that token applies the text of a
`figala.toml`; `POST /v1/sandbox/deployments/{id}/claim` returns `claim_url`, `user_code`, `expires_in`
and `interval`. Poll `GET /v1/sandbox/deployments/{id}` every `interval` seconds until `status` is `claimed`. The full
sign-in guide for agents: `https://figala.dev/auth.md`.
