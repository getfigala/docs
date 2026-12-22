---
description: Stellen Sie mit Next.js, Nuxt, React Router, Nitro oder Astro erstellte Apps auf Figala bereit; jede Anleitung wurde mit der aktuellen Version des Frameworks geprüft.
updated: 2026-11-19
source: frameworks/README.md
source_hash: b37d278f5113eb08
translation: machine
---
# Frameworks

So stellen Sie eine mit einem JavaScript-Framework erstellte App auf Figala bereit. Jede Anleitung wurde auf Figala mit der
aktuellen Version des Frameworks geprüft, und ihre Konfiguration ist die, die auch die Vorlage verwendet.

| Framework | Anleitung | Vorlage |
|---|---|---|
| Next.js | [Anleitung](nextjs.md) | `nextjs` (mit Drizzle und PostgreSQL) |
| Nuxt | [Anleitung](nuxt.md) | `nuxt` |
| React Router (Framework-Modus) | [Anleitung](react-router.md) | `react-router` |
| Nitro | [Anleitung](nitro.md) | `nitro` |
| Astro (serverseitiges Rendering) | [Anleitung](astro.md) | `astro` |

Jede dieser Apps stellen Sie mit `npx figala deploy` aus einem Ordner bereit, oder Sie beginnen mit der Vorlage über
`figala templates deploy <template> --repo <name>`: Dieser Befehl erstellt ein Repository in Ihrem GitHub-Konto und stellt es bereit.

Ein KI-Agent, der nichts als `https://figala.dev/agents.md` zur Verfügung hatte, hat am 2026-11-19 jede dieser Apps in 4 bis 9 Minuten bereitgestellt
(286 bis 508 Sekunden); die Person hat nur den Anmeldelink geöffnet und bei zwei der Apps ein oder zwei Fragen
beantwortet.
