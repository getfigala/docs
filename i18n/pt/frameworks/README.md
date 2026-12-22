---
description: Implemente na Figala aplicações criadas com Next.js, Nuxt, React Router, Nitro ou Astro; cada guia foi verificado com a versão atual da framework.
updated: 2026-11-19
source: frameworks/README.md
source_hash: b37d278f5113eb08
translation: machine
---
# Frameworks

Como implementar na Figala uma aplicação criada com uma framework JavaScript. Cada guia foi verificado na Figala com a
versão atual da framework, e a sua configuração é a que o modelo utiliza.

| Framework | Guia | Modelo |
|---|---|---|
| Next.js | [Guia](nextjs.md) | `nextjs` (com Drizzle e PostgreSQL) |
| Nuxt | [Guia](nuxt.md) | `nuxt` |
| React Router (modo framework) | [Guia](react-router.md) | `react-router` |
| Nitro | [Guia](nitro.md) | `nitro` |
| Astro (renderização no servidor) | [Guia](astro.md) | `astro` |

Implemente qualquer uma delas a partir de uma pasta com `npx figala deploy`, ou comece a partir do modelo com
`figala templates deploy <template> --repo <name>`: este comando cria um repositório na sua conta GitHub e implementa-o.

Um agente de IA, apenas com `https://figala.dev/agents.md`, implementou cada uma destas aplicações em 4 a 9 minutos no dia 2026-11-19
(286 a 508 segundos); a pessoa apenas abriu o link para iniciar sessão e, em duas das
aplicações, respondeu a uma ou duas perguntas.
