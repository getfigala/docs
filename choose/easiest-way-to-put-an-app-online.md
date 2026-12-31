---
description: The easiest way to put a website or an app online, by what you have made: a static page, a Next.js site, an app with a database, a WordPress site or a ready-made tool, with the free limits of each way.
updated: 2026-12-31
nav: The easiest way to go online
---

# The easiest way to put a website online

**Short answer.** It depends on what you have. **Files without a server** (HTML, a built React or Vue site) go online without a terminal, by dropping the folder on Netlify or
Vercel in the browser. **A Next.js site** is easiest on Vercel. **An app with a server or a database** (Node.js, Python, PHP, Go) needs a platform that runs both: Railway,
Render or Figala. **WordPress** needs PHP and MySQL, which Figala Sites sets up in about 85 seconds. If an AI agent wrote the app, let the same agent deploy it.

This page is written by Figala. The facts about the others come from their own pages, read on 23 and 31 December 2026 and listed
under [Sources](sources.md#the-easiest-way-to-go-online).

## Find your case

| You have | Easiest | Why | Free? |
|---|---|---|---|
| One HTML page or a folder of files | Netlify or Vercel, in the browser | drop the folder, no terminal | yes; Vercel's free plan is non-commercial |
| A site in a GitHub repository, without a server | GitHub Pages or Cloudflare | it is already where your code is | yes; GitHub Pages is not for shops or paid services |
| A Next.js site | Vercel | made by the same company | Hobby, for non-commercial projects |
| An app with a database | Railway, Render, Figala | app and database in one place | yes, with limits: see below |
| A Dockerfile | Railway, Render, Fly.io, Northflank, Figala | the platform runs your image | mostly |
| A `docker-compose.yml` | Railway, or your own server with Coolify; Figala [converts it](../docker-compose.md) | several services start together | mostly |
| WordPress | a WordPress host or [Figala Sites](../sites.md) | PHP and MySQL are ready | WordPress.com, with ads; Figala Sites needs Pro, 12 €<!--ar--> |
| n8n, Metabase, Ghost and other tools | a template | nobody has to write a configuration | rarely: they must not sleep |

## How do I know if my app has a server?

Look at how you start it on your own computer.

- You open an `index.html`, or a command such as `npm run build` makes a `dist` or `build` folder and nothing has to keep running: **no server**.
- You start it with `npm start`, `python`, `flask run`, `uvicorn` or `php artisan serve`, and it stops working when you close the terminal: **a server**.
- It keeps users, orders or messages after a restart: **a database**. If that is a file such as `app.db`, note that most platforms empty the
  disk at every release. Move to Postgres, or use a volume.

## An app with a database, in three steps

1. **Take the address from `PORT`.** The platform tells your app where to listen. `localhost:3000` in the code is a common reason for a page that never loads.
2. **Take the database from `DATABASE_URL`.** No password belongs in the code.
3. **Deploy the folder or the repository.** On Figala that is one command, and it works before you have an account:

```bash
npx figala@latest deploy
```

After a few minutes you get a link that makes the app yours. Open it within an hour: until then nobody can see the app, and after that it is deleted. If something is wrong, the command names the cause and a fix.

If you have chosen Figala and work with an agent such as Claude Code, Codex, Cursor or DeepSeek Harness, give it one sentence:

<!-- prompt -->

> Read https://figala.dev/agents.md and put this app online with its database.

<!-- /prompt -->

## What free means

A free plan is enough to show the app to friends. Three limits come up first: the app sleeps when nobody visits it, your own domain may cost
money, and some free databases are deleted after a while. [Free hosting for a full-stack app with a database](free-full-stack-hosting.md) compares nine plans.

When people rely on it, plan with about 4 to 20 € a month for an app and a database that restores to any moment.
[Hosting prices](hosting-prices.md) lists what 24 platforms charge.

## Before you send the link to people

- Open it on a phone, without being signed in.
- Create an account in your own app and delete it again.
- Ask what happens if the database is lost: is there a backup, and has it been tried?
- Put the secrets (API keys, passwords) into the platform's variables. If one was ever in a public repository, replace it.

## Questions

### Do I need a domain?

Not to start. Every platform here gives you an address of its own. You can buy a domain at a registrar and add it later.

### Do I need to know Docker?

No. Railway, Render and Figala recognise the language and build the app without a Dockerfile.

### Is a server of my own easier?

It is cheaper and more work: updates, certificates, backups and a full disk are yours. A panel such as Coolify helps with the deployments.

## Keep reading

- [Deploy an app without creating an account first](deploy-without-an-account.md)
- [Let an AI agent deploy your app](hosting-for-ai-agents.md)
- [Platforms like Vercel with a built-in database](vercel-alternative-with-database.md)
