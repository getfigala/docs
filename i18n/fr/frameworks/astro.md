---
description: Déployer un site Astro avec rendu serveur sur Figala : l'adaptateur Node, HOST, le figala.toml testé, les limites et que faire en cas d'échec.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Déployer Astro (rendu serveur) sur Figala

Figala exécute votre application Astro en tant que serveur dans l'UE, avec une base de données PostgreSQL facultative, des domaines
personnalisés et l'e-mail. Ce guide a été vérifié avec Astro 7.4 le 2026-11-19.

## Déployer

- **Depuis votre dossier :** `npx figala deploy` (la CLI empaquette le dossier sans `.env*`, `.git` et `node_modules`, lance le build
  et attend que l'application soit en ligne). Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`). Chaque push sur la branche
  déclenche un déploiement, et avec l'offre Pro chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy astro --repo my-app`.

Figala effectue le build avec Railpack : il détecte npm, pnpm, yarn ou bun à partir du fichier de verrouillage, la version de Node à partir de `engines.node`,
et exécute `install`, `build` et `start` depuis `package.json`. L'application doit écouter sur le port indiqué par la variable `PORT`.

## Configuration

Un `figala.toml` facultatif à la racine du dépôt décrit les services, la base de données et les variables. Celui
ci-dessous est la configuration testée du modèle :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Avec `output: 'server'` et `@astrojs/node` en mode `standalone`, le serveur est `dist/server/entry.mjs`. Il lit `PORT` et `HOST`. Définissez `HOST = "0.0.0.0"` (sinon, le serveur standalone écoute sur l'hôte défini dans `astro.config.mjs`, qui par défaut n'est pas joignable depuis l'extérieur du conteneur).

Le contrôle de santé (`health`) doit renvoyer un code 2xx lorsque l'application est prête. D'ici là, aucun trafic n'est basculé vers la nouvelle version.

## Astro sur Figala

- **L'adaptateur :** `@astrojs/node` avec `mode: 'standalone'` (voir `astro.config.mjs`). Ce guide couvre le rendu
  serveur.
- **Variables :** les variables `PUBLIC_` sont transmises au build. Les autres sont lues à l'exécution sur le serveur
  (`import.meta.env` / `process.env` dans le code serveur).
- **Une base de données :** ajoutez `[databases.db]` et lisez `process.env.DATABASE_URL` dans les points de terminaison serveur et les îlots de serveur.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP). Les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet.
- Une nouvelle variable est un secret (masqué, jamais réaffiché), sauf si son nom porte un préfixe public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …). Les variables à préfixe public sont aussi disponibles au moment du build, donc en modifier une
  nécessite un nouveau build (le résultat l'indique).

## Limites

- **Requêtes :** un corps de requête fait au plus 100 MB, et la réponse doit commencer dans les 125 secondes (l'edge placé devant
  Figala). Diffusez les traitements longs en streaming, ou exécutez-les sous forme de tâche ponctuelle (`figala job run`).
- **Build :** chaque build dispose de 2 vCPU et de 2 GiB de mémoire. Un très gros build (un gros bundle d'administration, un monorepo) peut en manquer.
  L'échec indique alors `build.oom`. Allégez le build ou découpez-le.
- **Bac à sable :** les applications s'exécutent sous gVisor. L'ICMP brut (ping) et Docker à l'intérieur de l'application ne sont pas disponibles.
- **Mémoire :** la mémoire de l'offre est partagée entre les services d'un projet (offre gratuite : 512 MB pour une application). Définissez la taille d'un service dans
  `figala.toml` (`size = "1gb"`).

## Combien de temps cela prend

Le modèle a été mis en ligne depuis un dossier en environ 4.5 minutes avec un build à froid (11-19).

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif. Un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur `localhost` au lieu de `0.0.0.0`, le script `start` est absent, le
  chemin du contrôle de santé n'existe pas, ou une variable nécessaire au build est manquante.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
