---
description: Despliega en Figala aplicaciones creadas con Next.js, Nuxt, React Router, Nitro o Astro; cada guía se ha comprobado con la versión actual del framework.
updated: 2026-11-19
source: frameworks/README.md
source_hash: b37d278f5113eb08
translation: machine
---
# Frameworks

Cómo desplegar en Figala una aplicación creada con un framework de JavaScript. Cada guía se ha comprobado en Figala con la versión
actual del framework, y su configuración es la que usa la plantilla.

| Framework | Guía | Plantilla |
|---|---|---|
| Next.js | [Guía](nextjs.md) | `nextjs` (con Drizzle y PostgreSQL) |
| Nuxt | [Guía](nuxt.md) | `nuxt` |
| React Router (modo framework) | [Guía](react-router.md) | `react-router` |
| Nitro | [Guía](nitro.md) | `nitro` |
| Astro (renderizado en el servidor) | [Guía](astro.md) | `astro` |

Despliega cualquiera de ellos desde una carpeta con `npx figala deploy`, o parte de la plantilla con
`figala templates deploy <template> --repo <name>`: crea un repositorio en tu cuenta de GitHub y lo despliega.

Un agente de IA que solo contaba con `https://figala.dev/agents.md` desplegó cada una de estas aplicaciones en entre 4 y 9 minutos el 2026-11-19
(entre 286 y 508 segundos); la persona solo abrió el enlace para iniciar sesión y respondió una o dos preguntas en dos de
las aplicaciones.
