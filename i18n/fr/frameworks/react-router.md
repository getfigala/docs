---
description: Déployer une application React Router (mode framework) sur Figala : le figala.toml testé, une base de données, les variables, les limites et que faire en cas d'échec.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# Déployer React Router (mode framework) sur Figala

Figala exécute votre application React Router en tant que serveur dans l'UE, avec une base de données PostgreSQL facultative, des domaines
personnalisés et l'e-mail. Ce guide a été vérifié avec React Router 8.5 le 2026-11-19.

## Déployer

- **Depuis votre dossier :** `npx figala deploy` (le CLI empaquette le dossier sans `.env*`, `.git` et `node_modules`, lance le build
  et attend que l'application soit en ligne). Sans compte, il déploie quand même et affiche un lien de récupération de l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement, et avec l'offre Pro chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy react-router --repo my-app`.

Figala effectue le build avec Railpack : il détecte npm, pnpm, yarn ou bun à partir du fichier de verrouillage, la version de Node à partir de `engines.node`,
et exécute `install`, `build` et `start` depuis `package.json`. L'application doit écouter sur le port défini par la variable `PORT`.

## Configuration

Un `figala.toml` facultatif à la racine du dépôt décrit les services, la base de données et les variables. Celui
ci-dessous est la configuration testée du modèle :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (le script `start` par défaut) sert les routes rendues côté serveur et les assets client ; il lit `PORT` et `HOST`.

Le contrôle de santé (`health`) doit répondre 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.

## React Router sur Figala

- **Rendu serveur :** conservez `ssr: true` dans `react-router.config.ts` ; les loaders et les actions s'exécutent sur Figala.
- **Une route de santé :** une route de ressource sans interface (`app/routes/health.ts` qui exporte un `loader` renvoyant du JSON) constitue un
  bon contrôle de santé ; ajoutez-la à `app/routes.ts`.
- **Une base de données :** ajoutez `[databases.db]` et lisez `process.env.DATABASE_URL` dans les loaders et les actions (modules exclusivement serveur).

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de la forme `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet.
- Une nouvelle variable est un secret (masqué, jamais réaffiché) sauf si son nom porte un préfixe public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …) ; les variables à préfixe public sont aussi disponibles au moment du build, donc en modifier
  une nécessite un nouveau build (le résultat l'indique).

## Limites

- **Requêtes :** un corps de requête fait au plus 100 MB, et la réponse doit commencer dans un délai de 125 secondes (l'edge placé devant
  Figala). Diffusez les traitements longs en streaming, ou exécutez-les comme tâche ponctuelle (`figala job run`).
- **Build :** chaque build dispose de 2 vCPU et de 2 GiB de mémoire. Un très gros build (un gros bundle d'administration, un monorepo) peut en manquer ;
  l'échec indique `build.oom`. Allégez le build ou divisez-le.
- **Bac à sable :** les applications s'exécutent sous gVisor. L'ICMP brut (ping) et Docker dans l'application ne sont pas disponibles.
- **Mémoire :** la mémoire de l'offre est partagée entre les services d'un projet (offre gratuite : 512 MB pour une application). Définissez la taille d'un service dans
  `figala.toml` (`size = "1gb"`).

## Combien de temps cela prend

Le modèle a été mis en ligne depuis un dossier en 4 minutes environ, avec un build à froid (11-19).

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur `localhost` au lieu de `0.0.0.0`, le script `start` est absent, le
  chemin du contrôle de santé n'existe pas, ou une variable nécessaire au build est manquante.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
