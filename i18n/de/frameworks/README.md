---
description: Stellen Sie Apps mit Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel oder Go auf Figala bereit; jede Anleitung wurde mit der aktuellen Version des Frameworks geprüft.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Frameworks

Wie Sie eine App auf Figala bereitstellen, nach Framework geordnet. Jede Anleitung wurde auf Figala mit der aktuellen Version des Frameworks geprüft, und die
`figala.toml` darin ist die, die wir ausgeführt haben.

## JavaScript und TypeScript

| Framework | Anleitung | Vorlage |
|---|---|---|
| Next.js | [Anleitung](nextjs.md) | `nextjs` (mit Drizzle und PostgreSQL) |
| Nuxt | [Anleitung](nuxt.md) | `nuxt` |
| React Router (Framework-Modus) | [Anleitung](react-router.md) | `react-router` |
| Nitro | [Anleitung](nitro.md) | `nitro` |
| Astro (serverseitiges Rendering) | [Anleitung](astro.md) | `astro` |
| SvelteKit | [Anleitung](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Anleitung](express.md) | `express` (mit PostgreSQL) |

## Python, PHP und Go

| Framework | Anleitung | Vorlage |
|---|---|---|
| FastAPI | [Anleitung](fastapi.md) | `fastapi` (mit PostgreSQL) |
| Django | [Anleitung](django.md) | `django` (mit PostgreSQL) |
| Flask | [Anleitung](flask.md) | `flask` (mit PostgreSQL) |
| Laravel | [Anleitung](laravel.md) | `laravel` (mit PostgreSQL) |
| Go (`net/http`) | [Anleitung](go.md) | `go` (mit PostgreSQL) |

## Eine andere Sprache oder ein anderes Framework

Figala erstellt Builds mit Railpack, das auch andere PHP-Apps sowie Projekte in Ruby, Java, Rust, Elixir und Deno erkennt, und baut jedes `Dockerfile`. Die
App muss auf dem in `PORT` angegebenen Port lauschen, und zwar auf `0.0.0.0`.

## Bereitstellen

Stellen Sie eine App aus ihrem Ordner mit `npx figala deploy` bereit, oder beginnen Sie mit der Vorlage über
`figala templates deploy <template> --repo <name>`: Der Befehl erstellt ein Repository in Ihrem GitHub-Konto und stellt es bereit.

Ein KI-Agent, der nichts als `https://figala.dev/agents.md` hatte, hat am 2026-11-19 je eine App mit Next.js, Nuxt, React Router, Nitro und Astro in jeweils 4 bis 9
Minuten bereitgestellt (286 bis 508 Sekunden); die Person öffnete nur den Anmeldelink und beantwortete bei zwei der Apps
eine oder zwei Fragen.
