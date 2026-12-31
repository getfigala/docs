---
description: Deploy an Express app with PostgreSQL on servers in the EU: the tested figala.toml, migrations before each release, the proxy setting, limits and what to do when it fails.
updated: 2026-12-26
---

# Deploy Express (Node.js) on Figala

Figala runs your Express app as a long-running Node server in the EU, with a managed PostgreSQL database, custom domains
and email. This guide was checked with Express 5.3 and pg 8.23 on Node 24 on 2026-12-24. The same steps work for Fastify,
Hono or a plain `node:http` server.

The free plan runs one app with its own PostgreSQL without a card; the app sleeps after 15 minutes without requests and wakes on
the next one. Pro is €12<!--ar--> a month per project: no sleep, a custom domain, restore to any minute of the last 14 days
([pricing](https://figala.dev/pricing.md)).

## Deploy

- **From your folder:** `npx figala@latest deploy`. The CLI packs the folder without `.env*`, `.git` and installed packages, builds it and
  waits until the app is live. Without an account it deploys anyway and prints a link to claim the app.
- **From GitHub:** in the dashboard open **Deploy a repository** and pick it, or run `figala git connect owner/name` (an
  agent: `connect_git`, then `deploy`). It builds right away, and after that every push to the branch deploys. With the Pro
  plan every pull request gets a preview with its own address.
- **With your AI agent:** ask it to put the app online on Figala and give it `https://figala.dev/agents.md`.
- **From the template:** `figala templates deploy express --repo my-app`.

Figala builds with Railpack: it detects npm, pnpm, yarn or bun from the lockfile, the Node version from `engines.node`,
and runs `install`, `build` (if there is one) and `start` from `package.json`.

## Configuration

This `figala.toml` in the repository root is the one we ran:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` runs once per deployment with the new image, before traffic switches; if it fails, the old version keeps
  serving. Put your migration tool here: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.
## Express on Figala

- **Listen on the port Figala gives you**, on every interface:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **No functions, no cold start on Pro:** the process stays up, so WebSockets, server-sent events, timers and in-memory caches
  work as on your machine. On the free plan the app sleeps after 15 minutes without requests.
- **TypeScript:** add a `build` script (`tsc`) and start the output (`node dist/server.js`).
- **Background work:** a second service with its own `start` (for example `node worker.js`) in the same `figala.toml` (from the Pro
  plan), or a `cron` service.
- **The visitor's address** is in the `cf-connecting-ip` header; the first entry of `x-forwarded-for` can be forged.
- **Uploaded files** do not stay on the app's disk after a deployment: use [file storage](../storage.md) or a volume.

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources. More: [Variables and secrets](../variables.md).
- A new variable is a secret (masked, never shown again) unless its name has a public prefix.

## How long it takes

Our test app went from `figala deploy` to a live address in 4 minutes 26 seconds on 2026-12-24, the first Node build of the project.
Later builds reuse the installed packages.

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: the app listens on `localhost` or on a fixed port instead of `PORT`, the `start` script is missing, or a package the
  server needs is in `devDependencies` only.
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
- The numbers every app has to fit (request size, build memory, the sandbox): [Limits](../limits.md).
