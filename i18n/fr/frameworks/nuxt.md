---
description: Déployer une application Nuxt sur Figala : le figala.toml testé, la configuration d'exécution (runtime config), une base de données, les variables, les limites et que faire en cas d'échec.
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Déployer Nuxt sur Figala

Figala exécute votre application Nuxt en tant que serveur dans l'UE, avec une base de données PostgreSQL facultative, des
domaines personnalisés et l'e-mail. Ce guide a été vérifié avec Nuxt 4.6 le 2026-11-19.

## Déployer

- **Depuis votre dossier :** `npx figala deploy` (la CLI empaquette le dossier sans `.env*`, `.git` et `node_modules`, lance le build
  et attend que l'application soit en ligne). Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement, et avec l'offre Pro chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy nuxt --repo my-app`.

Figala effectue le build avec Railpack : il détecte npm, pnpm, yarn ou bun à partir du fichier de verrouillage, la version de Node à partir de `engines.node`,
et exécute `install`, `build` et `start` depuis `package.json`. L'application doit écouter sur le port donné par la variable `PORT`.

## Configuration

Un `figala.toml` facultatif à la racine du dépôt décrit les services, la base de données et les variables. Celui
ci-dessous est la configuration testée du modèle :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

Nuxt effectue le build avec le preset `node-server` par défaut de Nitro ; le serveur est `.output/server/index.mjs`. Il lit `PORT` et écoute sur toutes les interfaces ; `HOST` est facultatif (une application Nuxt sans cette variable a été mise en ligne le 2026-11-19, le modèle la définit tout de même).

Le contrôle de santé (`health`) doit répondre avec un code 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.

## Nuxt sur Figala

- **Configuration d'exécution (runtime config) :** les valeurs de `runtimeConfig` peuvent être remplacées à l'exécution par des variables `NUXT_*`
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`) ; une variable `NUXT_PUBLIC_` est aussi transmise au build.
- **Une base de données :** ajoutez `[databases.db]` (`engine = "postgres"`) et lisez `process.env.DATABASE_URL` dans les routes serveur
  (`server/api/*`), par exemple avec Drizzle ; les migrations vont dans `predeploy`.
- **Le script `postinstall`** (`nuxt prepare`) s'exécute pendant le build comme d'habitude.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références du type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet.
- Une nouvelle variable est un secret (masqué, jamais réaffiché) sauf si son nom a un préfixe public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …) ; les variables à préfixe public sont aussi disponibles au moment du build, donc en modifier une
  nécessite un nouveau build (le résultat l'indique).

## Limites

- **Requêtes :** un corps de requête fait au plus 100 MB, et la réponse doit commencer dans les 125 secondes (l'edge devant
  Figala). Diffusez les traitements longs en streaming, ou exécutez-les comme tâche ponctuelle (`figala job run`).
- **Build :** chaque build dispose de 2 vCPU et de 2 GiB de mémoire. Un très gros build (un gros bundle d'administration, un monorepo) peut en manquer ;
  l'échec indique `build.oom`. Allégez le build ou divisez-le.
- **Bac à sable :** les applications s'exécutent sous gVisor. L'ICMP brut (ping) et Docker à l'intérieur de l'application ne sont pas disponibles.
- **Mémoire :** la mémoire de l'offre est partagée par les services d'un projet (offre gratuite : 512 MB pour une application). Définissez la taille d'un service dans
  `figala.toml` (`size = "1gb"`).

## Durée

Le modèle a été mis en ligne depuis un dossier en 5.5 minutes environ lors d'un build à froid (11-19).

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur `localhost` au lieu de `0.0.0.0`, le script `start` est manquant, le
  chemin du contrôle de santé n'existe pas, ou une variable nécessaire au build est manquante.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
