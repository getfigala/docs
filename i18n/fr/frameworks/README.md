---
description: Déployez sur Figala des applications créées avec Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel ou Go ; chaque guide a été vérifié avec la version actuelle du framework.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Frameworks

Comment déployer une application sur Figala, par framework. Chaque guide a été vérifié sur Figala avec la version actuelle du framework, et son
`figala.toml` est celui que nous avons exécuté.

## JavaScript et TypeScript

| Framework | Guide | Modèle |
|---|---|---|
| Next.js | [Guide](nextjs.md) | `nextjs` (avec Drizzle et PostgreSQL) |
| Nuxt | [Guide](nuxt.md) | `nuxt` |
| React Router (mode framework) | [Guide](react-router.md) | `react-router` |
| Nitro | [Guide](nitro.md) | `nitro` |
| Astro (rendu côté serveur) | [Guide](astro.md) | `astro` |
| SvelteKit | [Guide](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Guide](express.md) | `express` (avec PostgreSQL) |

## Python, PHP et Go

| Framework | Guide | Modèle |
|---|---|---|
| FastAPI | [Guide](fastapi.md) | `fastapi` (avec PostgreSQL) |
| Django | [Guide](django.md) | `django` (avec PostgreSQL) |
| Flask | [Guide](flask.md) | `flask` (avec PostgreSQL) |
| Laravel | [Guide](laravel.md) | `laravel` (avec PostgreSQL) |
| Go (`net/http`) | [Guide](go.md) | `go` (avec PostgreSQL) |

## Autre langage ou framework

Figala effectue les builds avec Railpack, qui détecte aussi d'autres applications PHP ainsi que les projets Ruby, Java, Rust, Elixir et Deno, et construit n'importe quel `Dockerfile`.
L'application doit écouter sur le port indiqué dans `PORT`, sur `0.0.0.0`.

## Déployer

Déployez une application depuis son dossier avec `npx figala deploy`, ou partez du modèle avec
`figala templates deploy <template> --repo <name>` : cette commande crée un dépôt dans votre compte GitHub et le déploie.

Un agent IA disposant uniquement de `https://figala.dev/agents.md` a déployé une application Next.js, une Nuxt, une React Router, une Nitro et une Astro en 4 à 9
minutes chacune le 2026-11-19 (286 à 508 secondes) ; la personne a seulement ouvert le lien de connexion et répondu à une ou deux questions pour deux
des applications.
