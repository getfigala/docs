---
description: Wdrażaj na Figala aplikacje zbudowane w Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel lub Go; każdy przewodnik sprawdzono z aktualną wersją frameworka.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Frameworki

Jak wdrożyć aplikację na Figala, według frameworka. Każdy przewodnik sprawdzono na Figala z aktualną wersją frameworka, a zawarty w nim
`figala.toml` to ten, który uruchomiliśmy.

## JavaScript i TypeScript

| Framework | Przewodnik | Szablon |
|---|---|---|
| Next.js | [Przewodnik](nextjs.md) | `nextjs` (z Drizzle i PostgreSQL) |
| Nuxt | [Przewodnik](nuxt.md) | `nuxt` |
| React Router (tryb framework) | [Przewodnik](react-router.md) | `react-router` |
| Nitro | [Przewodnik](nitro.md) | `nitro` |
| Astro (renderowanie po stronie serwera) | [Przewodnik](astro.md) | `astro` |
| SvelteKit | [Przewodnik](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Przewodnik](express.md) | `express` (z PostgreSQL) |

## Python, PHP i Go

| Framework | Przewodnik | Szablon |
|---|---|---|
| FastAPI | [Przewodnik](fastapi.md) | `fastapi` (z PostgreSQL) |
| Django | [Przewodnik](django.md) | `django` (z PostgreSQL) |
| Flask | [Przewodnik](flask.md) | `flask` (z PostgreSQL) |
| Laravel | [Przewodnik](laravel.md) | `laravel` (z PostgreSQL) |
| Go (`net/http`) | [Przewodnik](go.md) | `go` (z PostgreSQL) |

## Inny język lub framework

Figala wykonuje buildy za pomocą Railpack, który wykrywa też inne aplikacje PHP oraz projekty w Ruby, Javie, Ruście, Elixirze i Deno, a także buduje dowolny `Dockerfile`.
Aplikacja musi nasłuchiwać na porcie podanym w `PORT`, na adresie `0.0.0.0`.

## Wdrożenie

Wdróż aplikację z jej folderu poleceniem `npx figala deploy` albo zacznij od szablonu poleceniem
`figala templates deploy <template> --repo <name>`: tworzy ono repozytorium na Twoim koncie GitHub i je wdraża.

Agent AI, mając do dyspozycji wyłącznie `https://figala.dev/agents.md`, wdrożył 2026-11-19 aplikacje Next.js, Nuxt, React Router, Nitro i Astro, każdą w czasie od 4 do 9
minut (od 286 do 508 sekund); człowiek tylko otworzył link do logowania, a przy dwóch z tych aplikacji odpowiedział na jedno lub dwa
pytania.
