---
description: Distribuisci su Figala app create con Next.js, Nuxt, React Router, Nitro o Astro; ogni guida è stata verificata con la versione attuale del framework.
updated: 2026-11-19
source: frameworks/README.md
source_hash: b37d278f5113eb08
translation: machine
---
# Framework

Come distribuire su Figala un'app creata con un framework JavaScript. Ogni guida è stata verificata su Figala con la versione
attuale del framework, e la sua configurazione è quella usata dal template.

| Framework | Guida | Template |
|---|---|---|
| Next.js | [Guida](nextjs.md) | `nextjs` (con Drizzle e PostgreSQL) |
| Nuxt | [Guida](nuxt.md) | `nuxt` |
| React Router (modalità framework) | [Guida](react-router.md) | `react-router` |
| Nitro | [Guida](nitro.md) | `nitro` |
| Astro (rendering lato server) | [Guida](astro.md) | `astro` |

Puoi distribuire ognuna di queste app da una cartella con `npx figala deploy`, oppure partire dal template con
`figala templates deploy <template> --repo <name>`: il comando crea un repository nel tuo account GitHub e lo distribuisce.

Un agente AI che aveva a disposizione soltanto `https://figala.dev/agents.md` ha distribuito ciascuna di queste app in 4-9 minuti il 2026-11-19
(da 286 a 508 secondi); la persona ha solo aperto il link di accesso e, per due delle app, ha risposto a una o due
domande.
