---
description: Despliega en Figala aplicaciones creadas con Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel o Go; cada guía se ha comprobado con la versión actual del framework.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Frameworks

Cómo desplegar una aplicación en Figala, por framework. Cada guía se ha comprobado en Figala con la versión actual del framework, y su
`figala.toml` es el que hemos ejecutado.

## JavaScript y TypeScript

| Framework | Guía | Plantilla |
|---|---|---|
| Next.js | [Guía](nextjs.md) | `nextjs` (con Drizzle y PostgreSQL) |
| Nuxt | [Guía](nuxt.md) | `nuxt` |
| React Router (modo framework) | [Guía](react-router.md) | `react-router` |
| Nitro | [Guía](nitro.md) | `nitro` |
| Astro (renderizado en el servidor) | [Guía](astro.md) | `astro` |
| SvelteKit | [Guía](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Guía](express.md) | `express` (con PostgreSQL) |

## Python, PHP y Go

| Framework | Guía | Plantilla |
|---|---|---|
| FastAPI | [Guía](fastapi.md) | `fastapi` (con PostgreSQL) |
| Django | [Guía](django.md) | `django` (con PostgreSQL) |
| Flask | [Guía](flask.md) | `flask` (con PostgreSQL) |
| Laravel | [Guía](laravel.md) | `laravel` (con PostgreSQL) |
| Go (`net/http`) | [Guía](go.md) | `go` (con PostgreSQL) |

## Otro lenguaje o framework

Figala hace el build con Railpack, que también detecta otras aplicaciones PHP y proyectos de Ruby, Java, Rust, Elixir y Deno, y también hace el build de cualquier `Dockerfile`. La
aplicación tiene que escuchar en el puerto indicado en `PORT`, en `0.0.0.0`.

## Desplegar

Despliega una aplicación desde su carpeta con `npx figala deploy`, o empieza a partir de la plantilla con
`figala templates deploy <template> --repo <name>`: crea un repositorio en tu cuenta de GitHub y lo despliega.

Un agente de IA que solo disponía de `https://figala.dev/agents.md` desplegó una aplicación de Next.js, una de Nuxt, una de React Router, una de Nitro y una de Astro en entre 4 y 9
minutos cada una el 2026-11-19 (de 286 a 508 segundos); la persona solo abrió el enlace de inicio de sesión y respondió a una o dos preguntas en dos de
las aplicaciones.
