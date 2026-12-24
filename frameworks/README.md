---
description: Deploy apps built with Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel or Go on Figala; each guide was checked with the framework's current version.
updated: 2026-12-24
---

# Frameworks

How to deploy an app on Figala, by framework. Every guide was checked on Figala with the framework's current version, and its
`figala.toml` is the one we ran.

## JavaScript and TypeScript

| Framework | Guide | Template |
|---|---|---|
| Next.js | [Guide](nextjs.md) | `nextjs` (with Drizzle and PostgreSQL) |
| Nuxt | [Guide](nuxt.md) | `nuxt` |
| React Router (framework mode) | [Guide](react-router.md) | `react-router` |
| Nitro | [Guide](nitro.md) | `nitro` |
| Astro (server rendering) | [Guide](astro.md) | `astro` |
| SvelteKit | [Guide](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Guide](express.md) | `express` (with PostgreSQL) |

## Python, PHP and Go

| Framework | Guide | Template |
|---|---|---|
| FastAPI | [Guide](fastapi.md) | `fastapi` (with PostgreSQL) |
| Django | [Guide](django.md) | `django` (with PostgreSQL) |
| Flask | [Guide](flask.md) | `flask` (with PostgreSQL) |
| Laravel | [Guide](laravel.md) | `laravel` (with PostgreSQL) |
| Go (`net/http`) | [Guide](go.md) | `go` (with PostgreSQL) |

## Another language or framework

Figala builds with Railpack, which also detects other PHP apps, Ruby, Java, Rust, Elixir and Deno projects, and it builds any `Dockerfile`. The
app has to listen on the port in `PORT`, on `0.0.0.0`.

## Deploy

Deploy an app from its folder with `npx figala deploy`, or start from the template with
`figala templates deploy <template> --repo <name>`: it creates a repository in your GitHub account and deploys it.

An AI agent with nothing but `https://figala.dev/agents.md` deployed a Next.js, a Nuxt, a React Router, a Nitro and an Astro app in 4 to 9
minutes each on 2026-11-19 (286 to 508 seconds); the person only opened the sign-in link, and answered one or two questions for two of
the apps.
