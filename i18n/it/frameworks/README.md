---
description: Distribuisci su Figala app create con Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel o Go; ogni guida è stata verificata con la versione attuale del framework.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Framework

Come distribuire (deploy) un'app su Figala, framework per framework. Ogni guida è stata verificata su Figala con la versione attuale del framework, e il suo
`figala.toml` è quello che abbiamo eseguito.

## JavaScript e TypeScript

| Framework | Guida | Template |
|---|---|---|
| Next.js | [Guida](nextjs.md) | `nextjs` (con Drizzle e PostgreSQL) |
| Nuxt | [Guida](nuxt.md) | `nuxt` |
| React Router (modalità framework) | [Guida](react-router.md) | `react-router` |
| Nitro | [Guida](nitro.md) | `nitro` |
| Astro (rendering lato server) | [Guida](astro.md) | `astro` |
| SvelteKit | [Guida](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Guida](express.md) | `express` (con PostgreSQL) |

## Python, PHP e Go

| Framework | Guida | Template |
|---|---|---|
| FastAPI | [Guida](fastapi.md) | `fastapi` (con PostgreSQL) |
| Django | [Guida](django.md) | `django` (con PostgreSQL) |
| Flask | [Guida](flask.md) | `flask` (con PostgreSQL) |
| Laravel | [Guida](laravel.md) | `laravel` (con PostgreSQL) |
| Go (`net/http`) | [Guida](go.md) | `go` (con PostgreSQL) |

## Un altro linguaggio o framework

Figala esegue la build con Railpack, che rileva anche altre app PHP e progetti Ruby, Java, Rust, Elixir e Deno, ed esegue la build di qualsiasi `Dockerfile`. L'app
deve essere in ascolto sulla porta indicata in `PORT`, su `0.0.0.0`.

## Distribuire

Distribuisci un'app dalla sua cartella con `npx figala deploy`, oppure parti dal template con
`figala templates deploy <template> --repo <name>`: il comando crea un repository nel tuo account GitHub e lo distribuisce.

Un agente IA che aveva a disposizione soltanto `https://figala.dev/agents.md` ha distribuito un'app Next.js, una Nuxt, una React Router, una Nitro e una Astro in 4-9
minuti ciascuna il 2026-11-19 (da 286 a 508 secondi); la persona ha solo aperto il link di accesso e ha risposto a una o due domande per due
delle app.
