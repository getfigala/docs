---
description: Deploy a SvelteKit app with server rendering on servers in the EU: adapter-node, the tested figala.toml, form actions behind the proxy, a PostgreSQL database, limits and what to do when it fails.
updated: 2026-12-30
---

# Deploy SvelteKit on Figala

Figala runs your SvelteKit app as a Node server in the EU, with an optional PostgreSQL database, custom domains and email.
This guide was checked with SvelteKit 3.3 and adapter-node 6 on Node 24 on 2026-11-19.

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
- **From the template:** `figala templates deploy sveltekit --repo my-app`.

Figala builds with Railpack: it detects npm, pnpm, yarn or bun from the lockfile, the Node version from `engines.node`,
and runs `install` and `build` from `package.json`.

## Configuration

This `figala.toml` in the repository root is the one the template uses:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.
## SvelteKit on Figala

- **The adapter:** `npm i -D @sveltejs/adapter-node`, then pass it to the plugin in `vite.config.ts` (SvelteKit 3; in
  SvelteKit 2 it goes into `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  A new project comes with `adapter-auto`: Figala builds it with adapter-node, so it runs without a change.
- **Port and address:** the built server reads `PORT` and listens on `0.0.0.0` by default; nothing to set.
- **Form actions:** adapter-node takes the address from the `host` header and assumes `https`, which is right behind Figala's
  proxy. If you see "Cross-site POST form submissions are forbidden", set `ORIGIN` to the full address of the app.
- **The health path:** a route that answers 200, for example `src/routes/health/+server.ts` with
  `export const GET = () => new Response("ok");`.
- **A database:** add `[databases.db]` with `engine = "postgres"`, set `DATABASE_URL = "${{db.DATABASE_URL}}"` under
  `[services.web.env]`, and read it on the server. Migrations go into `predeploy`.
- **A static site** (adapter-static) needs no server: Figala finds the built folder and serves it, with your `fallback` page if there is one.

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources. More: [Variables and secrets](../variables.md).
- A new variable is a secret (masked, never shown again) unless its name has a public prefix.
- `PUBLIC_` variables are given to the build as well, so changing one needs a rebuild (the result says so).

## How long it takes

The template went live from a folder in under 5 minutes on a cold build (287 seconds, 2026-11-19); later builds reuse the cache.

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: the adapter is for another platform (`adapter-vercel`, `adapter-cloudflare`), or the health path does not exist.
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
- The numbers every app has to fit (request size, build memory, the sandbox): [Limits](../limits.md).
