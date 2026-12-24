---
description: Implemente (deploy) na Figala aplicações criadas com Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel ou Go; cada guia foi verificado com a versão atual da framework.
updated: 2026-12-24
source: frameworks/README.md
source_hash: 1a06b4e0672b9282
translation: machine
---
# Frameworks

Como implementar (deploy) uma aplicação na Figala, por framework. Todos os guias foram verificados na Figala com a versão atual da framework, e o
`figala.toml` de cada um é o que executámos.

## JavaScript e TypeScript

| Framework | Guia | Modelo |
|---|---|---|
| Next.js | [Guia](nextjs.md) | `nextjs` (com Drizzle e PostgreSQL) |
| Nuxt | [Guia](nuxt.md) | `nuxt` |
| React Router (modo framework) | [Guia](react-router.md) | `react-router` |
| Nitro | [Guia](nitro.md) | `nitro` |
| Astro (renderização no servidor) | [Guia](astro.md) | `astro` |
| SvelteKit | [Guia](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Guia](express.md) | `express` (com PostgreSQL) |

## Python, PHP e Go

| Framework | Guia | Modelo |
|---|---|---|
| FastAPI | [Guia](fastapi.md) | `fastapi` (com PostgreSQL) |
| Django | [Guia](django.md) | `django` (com PostgreSQL) |
| Flask | [Guia](flask.md) | `flask` (com PostgreSQL) |
| Laravel | [Guia](laravel.md) | `laravel` (com PostgreSQL) |
| Go (`net/http`) | [Guia](go.md) | `go` (com PostgreSQL) |

## Outra linguagem ou framework

A Figala faz o build com o Railpack, que também deteta outras aplicações PHP e projetos em Ruby, Java, Rust, Elixir e Deno, e faz o build de qualquer `Dockerfile`. A
aplicação tem de escutar na porta indicada em `PORT`, em `0.0.0.0`.

## Implementar (deploy)

Implemente uma aplicação a partir da respetiva pasta com `npx figala deploy`, ou comece a partir do modelo com
`figala templates deploy <template> --repo <name>`: este comando cria um repositório na sua conta do GitHub e implementa-o.

Um agente de IA que dispunha apenas de `https://figala.dev/agents.md` implementou uma aplicação Next.js, uma Nuxt, uma React Router, uma Nitro e uma Astro em 4 a 9
minutos cada, em 2026-11-19 (286 a 508 segundos); a pessoa apenas abriu o link de início de sessão e respondeu a uma ou duas perguntas em duas
das aplicações.
