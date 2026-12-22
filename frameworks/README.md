---
description: Deploy apps built with Next.js, Nuxt, React Router, Nitro or Astro on Figala; each guide was checked with the framework's current version.
updated: 2026-11-19
---

# Frameworks

How to deploy an app built with a JavaScript framework on Figala. Every guide was checked on Figala with the framework's
current version, and its configuration is the one the template uses.

| Framework | Guide | Template |
|---|---|---|
| Next.js | [Guide](nextjs.md) | `nextjs` (with Drizzle and PostgreSQL) |
| Nuxt | [Guide](nuxt.md) | `nuxt` |
| React Router (framework mode) | [Guide](react-router.md) | `react-router` |
| Nitro | [Guide](nitro.md) | `nitro` |
| Astro (server rendering) | [Guide](astro.md) | `astro` |

Deploy any of them from a folder with `npx figala deploy`, or start from the template with
`figala templates deploy <template> --repo <name>`: it creates a repository in your GitHub account and deploys it.

An AI agent with nothing but `https://figala.dev/agents.md` deployed each of these apps in 4 to 9 minutes on 2026-11-19
(286 to 508 seconds); the person only opened the sign-in link, and answered one or two questions for two of
the apps.
