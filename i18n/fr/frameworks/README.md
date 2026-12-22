---
description: Déployez sur Figala des applications construites avec Next.js, Nuxt, React Router, Nitro ou Astro ; chaque guide a été vérifié avec la version actuelle du framework.
updated: 2026-11-19
source: frameworks/README.md
source_hash: b37d278f5113eb08
translation: machine
---
# Frameworks

Comment déployer sur Figala une application construite avec un framework JavaScript. Chaque guide a été vérifié sur Figala avec la version
actuelle du framework, et sa configuration est celle qu'utilise le modèle.

| Framework | Guide | Modèle |
|---|---|---|
| Next.js | [Guide](nextjs.md) | `nextjs` (avec Drizzle et PostgreSQL) |
| Nuxt | [Guide](nuxt.md) | `nuxt` |
| React Router (mode framework) | [Guide](react-router.md) | `react-router` |
| Nitro | [Guide](nitro.md) | `nitro` |
| Astro (rendu côté serveur) | [Guide](astro.md) | `astro` |

Déployez n'importe laquelle d'entre elles depuis un dossier avec `npx figala deploy`, ou partez du modèle avec
`figala templates deploy <template> --repo <name>` : la commande crée un dépôt dans votre compte GitHub et le déploie.

Un agent IA ne disposant que de `https://figala.dev/agents.md` a déployé chacune de ces applications en 4 à 9 minutes le 2026-11-19
(286 à 508 secondes) ; la personne n'a fait qu'ouvrir le lien de connexion, et a répondu à une ou deux questions pour deux
des applications.
