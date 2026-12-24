---
description: Telepíts Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel vagy Go alapú alkalmazásokat a Figalán; minden útmutatót a keretrendszer aktuális verziójával ellenőriztünk.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Keretrendszerek

Így telepíthetsz alkalmazást a Figalán, keretrendszerek szerint. Minden útmutatót a Figalán ellenőriztünk a keretrendszer aktuális verziójával, és a benne szereplő
`figala.toml` az, amelyet mi is futtattunk.

## JavaScript és TypeScript

| Keretrendszer | Útmutató | Sablon |
|---|---|---|
| Next.js | [Útmutató](nextjs.md) | `nextjs` (Drizzle-lel és PostgreSQL-lel) |
| Nuxt | [Útmutató](nuxt.md) | `nuxt` |
| React Router (framework mód) | [Útmutató](react-router.md) | `react-router` |
| Nitro | [Útmutató](nitro.md) | `nitro` |
| Astro (szerveroldali renderelés) | [Útmutató](astro.md) | `astro` |
| SvelteKit | [Útmutató](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Útmutató](express.md) | `express` (PostgreSQL-lel) |

## Python, PHP és Go

| Keretrendszer | Útmutató | Sablon |
|---|---|---|
| FastAPI | [Útmutató](fastapi.md) | `fastapi` (PostgreSQL-lel) |
| Django | [Útmutató](django.md) | `django` (PostgreSQL-lel) |
| Flask | [Útmutató](flask.md) | `flask` (PostgreSQL-lel) |
| Laravel | [Útmutató](laravel.md) | `laravel` (PostgreSQL-lel) |
| Go (`net/http`) | [Útmutató](go.md) | `go` (PostgreSQL-lel) |

## Más nyelv vagy keretrendszer

A Figala Railpackkel buildel, amely az egyéb PHP-alkalmazásokat, valamint a Ruby-, Java-, Rust-, Elixir- és Deno-projekteket is felismeri, és bármilyen `Dockerfile` alapján is tud buildelni. Az
alkalmazásnak a `PORT` változóban megadott porton kell figyelnie, a `0.0.0.0` címen.

## Telepítés

Telepíts egy alkalmazást a saját mappájából az `npx figala deploy` paranccsal, vagy indulj ki a sablonból a
`figala templates deploy <template> --repo <name>` paranccsal: ez létrehoz egy repository-t a GitHub-fiókodban, és telepíti.

Egy AI-ügynök, amely csak a `https://figala.dev/agents.md` címet kapta meg, 2026-11-19-én egy Next.js-, egy Nuxt-, egy React Router-, egy Nitro- és egy Astro-alkalmazást telepített, egyenként 4 és 9
perc közötti idő alatt (286 és 508 másodperc között); az ember csak a belépési linket nyitotta meg, és két alkalmazásnál
válaszolt egy-két kérdésre.
