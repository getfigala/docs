---
description: Deploy apps die zijn gebouwd met Next.js, Nuxt, React Router, Nitro of Astro op Figala; elke handleiding is gecontroleerd met de huidige versie van het framework.
updated: 2026-11-19
source: frameworks/README.md
source_hash: b37d278f5113eb08
translation: machine
---
# Frameworks

Zo deploy je een app die is gebouwd met een JavaScript-framework op Figala. Elke handleiding is op Figala gecontroleerd met de
huidige versie van het framework, en de configuratie is dezelfde als die van de template.

| Framework | Handleiding | Template |
|---|---|---|
| Next.js | [Handleiding](nextjs.md) | `nextjs` (met Drizzle en PostgreSQL) |
| Nuxt | [Handleiding](nuxt.md) | `nuxt` |
| React Router (framework mode) | [Handleiding](react-router.md) | `react-router` |
| Nitro | [Handleiding](nitro.md) | `nitro` |
| Astro (server rendering) | [Handleiding](astro.md) | `astro` |

Je deployt elk ervan vanuit een map met `npx figala deploy`, of je begint met de template via
`figala templates deploy <template> --repo <name>`: dat maakt een repository aan in je GitHub-account en deployt die.

Een AI-agent met alleen `https://figala.dev/agents.md` deployde elk van deze apps op 2026-11-19 in 4 tot 9 minuten
(286 tot 508 seconden); de gebruiker opende alleen de inloglink en beantwoordde bij twee van de apps
een of twee vragen.
