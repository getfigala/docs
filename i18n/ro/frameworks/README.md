---
description: Implementați (deploy) aplicații create cu Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel sau Go pe Figala; fiecare ghid a fost verificat cu versiunea curentă a frameworkului.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Frameworkuri

Cum implementați (deploy) o aplicație pe Figala, în funcție de framework. Fiecare ghid a fost verificat pe Figala cu versiunea curentă a frameworkului, iar
fișierul `figala.toml` din ghid este cel pe care l-am rulat noi.

## JavaScript și TypeScript

| Framework | Ghid | Șablon |
|---|---|---|
| Next.js | [Ghid](nextjs.md) | `nextjs` (cu Drizzle și PostgreSQL) |
| Nuxt | [Ghid](nuxt.md) | `nuxt` |
| React Router (modul framework) | [Ghid](react-router.md) | `react-router` |
| Nitro | [Ghid](nitro.md) | `nitro` |
| Astro (randare pe server) | [Ghid](astro.md) | `astro` |
| SvelteKit | [Ghid](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Ghid](express.md) | `express` (cu PostgreSQL) |

## Python, PHP și Go

| Framework | Ghid | Șablon |
|---|---|---|
| FastAPI | [Ghid](fastapi.md) | `fastapi` (cu PostgreSQL) |
| Django | [Ghid](django.md) | `django` (cu PostgreSQL) |
| Flask | [Ghid](flask.md) | `flask` (cu PostgreSQL) |
| Laravel | [Ghid](laravel.md) | `laravel` (cu PostgreSQL) |
| Go (`net/http`) | [Ghid](go.md) | `go` (cu PostgreSQL) |

## Alt limbaj sau framework

Figala realizează buildul cu Railpack, care detectează și alte aplicații PHP, precum și proiecte Ruby, Java, Rust, Elixir și Deno, și realizează buildul oricărui `Dockerfile`. Aplicația
trebuie să asculte pe portul din `PORT`, pe `0.0.0.0`.

## Implementare (deployment)

Implementați (deploy) o aplicație din folderul ei cu `npx figala deploy` sau porniți de la șablon cu
`figala templates deploy <template> --repo <name>`: comanda creează un repository în contul dumneavoastră GitHub și îl implementează.

Un agent AI care avea la dispoziție doar `https://figala.dev/agents.md` a implementat câte o aplicație Next.js, Nuxt, React Router, Nitro și Astro în 4 până la 9
minute fiecare, pe 2026-11-19 (286 până la 508 secunde); persoana a deschis doar linkul de autentificare și a răspuns la una sau două întrebări pentru două dintre
aplicații.
