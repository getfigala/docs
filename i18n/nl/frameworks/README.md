---
description: Deploy apps die zijn gebouwd met Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel of Go op Figala; elke handleiding is gecontroleerd met de actuele versie van het framework.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Frameworks

Hoe je een app op Figala deployt, per framework. Elke handleiding is op Figala gecontroleerd met de actuele versie van het framework, en de
`figala.toml` in de handleiding is het bestand dat we zelf hebben gebruikt.

## JavaScript en TypeScript

| Framework | Handleiding | Template |
|---|---|---|
| Next.js | [Handleiding](nextjs.md) | `nextjs` (met Drizzle en PostgreSQL) |
| Nuxt | [Handleiding](nuxt.md) | `nuxt` |
| React Router (framework mode) | [Handleiding](react-router.md) | `react-router` |
| Nitro | [Handleiding](nitro.md) | `nitro` |
| Astro (server-rendering) | [Handleiding](astro.md) | `astro` |
| SvelteKit | [Handleiding](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Handleiding](express.md) | `express` (met PostgreSQL) |

## Python, PHP en Go

| Framework | Handleiding | Template |
|---|---|---|
| FastAPI | [Handleiding](fastapi.md) | `fastapi` (met PostgreSQL) |
| Django | [Handleiding](django.md) | `django` (met PostgreSQL) |
| Flask | [Handleiding](flask.md) | `flask` (met PostgreSQL) |
| Laravel | [Handleiding](laravel.md) | `laravel` (met PostgreSQL) |
| Go (`net/http`) | [Handleiding](go.md) | `go` (met PostgreSQL) |

## Een andere taal of een ander framework

Figala bouwt met Railpack, dat ook andere PHP-apps en projecten in Ruby, Java, Rust, Elixir en Deno herkent, en het bouwt elke `Dockerfile`. De
app moet luisteren op de poort in `PORT`, op `0.0.0.0`.

## Deployen

Deploy een app vanuit de map van de app met `npx figala deploy`, of begin vanuit de template met
`figala templates deploy <template> --repo <name>`: dit maakt een repository aan in je GitHub-account en deployt die.

Een AI-agent met niets anders dan `https://figala.dev/agents.md` heeft op 2026-11-19 een Next.js-, een Nuxt-, een React Router-, een Nitro- en een Astro-app gedeployd in 4 tot 9
minuten per app (286 tot 508 seconden); de persoon opende alleen de inloglink en beantwoordde bij twee van
de apps een of twee vragen.
