---
description: Which platforms let you or your AI agent deploy an app before anyone signs up: what can be deployed, for how long it stays online, the limits, the exact command, and how the app becomes yours.
updated: 2026-12-23
nav: Deploy without an account
---

# Deploy an app without creating an account first

**Short answer.** Cloudflare, Vercel, Netlify, Railway and Figala let you put something online before you sign up, and give
you a link to take it over. What they accept is different: Cloudflare takes Workers, Vercel and Netlify take sites, Railway
gives a Linux machine in the browser or over SSH, Figala builds the folder as a container and adds a Postgres database. You
have about an hour to claim it; Railway gives an hour to build and another day to claim.

This page is written by Figala. The facts about the others come from their own pages, read on 23 December 2026 and listed
under [Sources](sources.md#deploy-without-an-account).

## The table

| Platform | Command | What you can deploy |
|---|---|---|
| **Figala** | `npx figala@latest deploy` | a folder with a web app in any language Railpack or your Dockerfile builds |
| **Cloudflare** | `npx wrangler deploy --temporary` | a Worker with static files, KV, D1, Durable Objects, Hyperdrive, Queues; static sites in the browser |
| **Vercel** | `vercel deploy --temporary` | static and framework projects, built on your computer; static sites in the browser |
| **Netlify** | `netlify deploy --allow-anonymous` | a site from the CLI; in the browser the files as they are, without a build |
| **Railway** | `ssh railway.new` | a Linux virtual machine; in the browser sites and databases |

What happens to it until somebody claims it:

| Platform | Stays online unclaimed | Database without an account | Who can open it before the claim |
|---|---|---|---|
| **Figala** | 1 hour | Postgres | only the person who claims it |
| **Cloudflare** | 60 minutes | D1 (SQLite), 100 MB | not documented |
| **Vercel** | 1 hour | not documented | not documented |
| **Netlify** | 1 hour | not documented | password-protected until claimed |
| **Railway** | 60 minutes to build, then 24 hours to claim | yes, in the browser | only the IP address that created it |

For Render, Heroku, Fly.io, Zeabur, Pethost and Nodion we found no way to deploy without an account in their
documentation. Their guides start with a sign-up or name an account as a prerequisite.

### Only a database or a backend

| Service | What you get | Unclaimed lifetime | Command |
|---|---|---|---|
| **Neon** | Postgres, 100 MB of storage, 1 GB of transfer | 72 hours | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | 72 hours by default | `npx create-db@latest` |
| **Convex** | a backend with its database | stops after 1 day, deleted after 5 | the agent follows `convex.dev/auth.md` |
| **Appwrite Zero** | tables, functions and sites | a 60-minute build window, then 24 hours to claim | `npx appwrite-cli@latest zero` |

There are smaller services too, among them OpenPouch (static sites and some Node.js apps, normally 72 hours), here.now
(static files, 24 hours) and ZeroDeploy (static files, 72 hours).

## How it works on Figala

```bash
cd my-app
npx figala@latest deploy     # packs the folder, builds it, waits until it runs, prints the address and the claim link
npx figala@latest claim      # a new claim link; each works for 15 minutes
```

- **What is packed:** the folder without `.env*`, `.git` and `node_modules`, up to 100 MB.
- **What you can use before the claim:** variables, a Postgres database, new deployments, the logs. A custom domain, email
  from the app and a volume come after it.
- **After the claim** the app is a free project at `<name>.figala.app`. No card is asked for. If nobody claims it, it is
  deleted after an hour, the database too.
- **An agent does the same.** Give it this sentence:

<!-- prompt -->

> Read https://figala.dev/agents.md and deploy this app to Figala.

<!-- /prompt -->

It deploys first, then gives you the claim link. It never asks for a password or a token. The details are on
[Deploy before sign-in](../claim.md).

## What to watch for

- **Whoever opens the claim link gets the app.** Send it to nobody else, on any platform.
- **Do not put real customer data in it.** An unclaimed deployment is temporary: the data goes with it.
- **There is a limit per IP address** at Netlify, Railway, Appwrite and Figala, so it does not work as a CI step.
  Vercel says so about its own command. In CI use a token.
- **Check who can see it.** On some platforms the address is public at once.

## When another platform fits better

- **A static page to show to somebody within a minute:** Netlify Drop or Vercel Drop, in the browser, without a terminal.
- **Code written for Workers:** Cloudflare.
- **Only a Postgres for a test on your own computer:** Neon or Prisma Postgres. They keep it for three days.
- **A machine to look around in:** Railway's virtual machine.

## Questions

### Is it really free?

On Figala the hour before the claim and the free plan after it cost nothing. The free plan has no time limit: the app sleeps
after 15 minutes without a visitor and wakes on the next request. The limits are on the
[pricing page](https://figala.dev/pricing.md).

### Can I deploy a Docker Compose project this way?

Convert it first: [Deploy from a Docker Compose file](../docker-compose.md). A project that needs more than a web
service, a cron job and a database needs a paid plan.

### Why do platforms do this?

Agents write and run code by themselves, and a sign-up form is where they stop. With a claim link the person decides at
the end, with the running app in front of them.
