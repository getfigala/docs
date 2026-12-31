---
description: Deploy an Astro site with server rendering on Figala: the Node adapter, HOST, the tested figala.toml, limits and what to do when it fails.
updated: 2026-11-19
---

# Deploy Astro (server rendering) on Figala

Figala runs your Astro app as a server in the EU, with an optional PostgreSQL database, custom
domains and email. This guide was checked with Astro 7.4 on 2026-11-19.

## Deploy

- **From your folder:** `npx figala@latest deploy` (the CLI packs the folder without `.env*`, `.git` and `node_modules`, builds
  and waits until the app is live). Without an account it deploys anyway and prints a link to claim the app.
- **From GitHub:** in the dashboard open **Deploy a repository** and pick it, or run `figala git connect owner/name` (an
  agent: `connect_git`, then `deploy`). It builds right away, and after that every push to the branch deploys. With the Pro
  plan every pull request gets a preview with its own address.
- **With your AI agent:** ask it to put the app online on Figala and give it `https://figala.dev/agents.md`.
- **From the template:** `figala templates deploy astro --repo my-app`.

Figala builds with Railpack: it detects npm, pnpm, yarn or bun from the lockfile, the Node version from `engines.node`,
and runs `install`, `build` and `start` from `package.json`. The app must listen on the `PORT` variable.

## Configuration

An optional `figala.toml` in the repository root describes the services, the database and the variables. The one
below is the tested configuration of the template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

With `output: 'server'` and `@astrojs/node` in `standalone` mode the server is `dist/server/entry.mjs`; it reads `PORT` and `HOST`. Set `HOST = "0.0.0.0"` (the standalone server otherwise listens on the host from `astro.config.mjs`, by default not reachable from outside the container).

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.

## Astro on Figala

- **The adapter:** `@astrojs/node` with `mode: 'standalone'` (see `astro.config.mjs`); this guide covers server
  rendering.
- **Variables:** `PUBLIC_` variables are given to the build; the rest are read at runtime on the server
  (`import.meta.env` / `process.env` in server code).
- **A database:** add `[databases.db]` and read `process.env.DATABASE_URL` in server endpoints and server islands.

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources.
- A new variable is a secret (masked, never shown again) unless its name has a public prefix (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); public-prefixed variables are also available at build time, so changing one
  needs a rebuild (the result says so).

## Limits

- **Requests:** one request body at most 100 MB, and the response must start within 125 seconds (the edge in front of
  Figala). Stream long work, or run it as a job (`figala job run`).
- **Build:** each build gets 2 vCPU and 2 GiB of memory. A very large build (a big admin bundle, a monorepo) can run out;
  the failure says `build.oom`. Make the build lighter or split it.
- **Sandbox:** apps run under gVisor. Raw ICMP (ping) and Docker inside the app are not available.
- **Memory:** the plan's memory is shared by the services of a project (free plan: 512 MB for one app). Set a service's size in
  `figala.toml` (`size = "1gb"`).

## How long it takes

The template went live from a folder in about 4.5 minutes on a cold build (11-19).

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: the app listens on `localhost` instead of `0.0.0.0`, the `start` script is missing, the
  health path does not exist, or a build-time variable is missing.
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
