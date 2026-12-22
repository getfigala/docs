---
description: Déployer un serveur Nitro sur Figala : le figala.toml testé, une base de données, les variables, les limites et que faire en cas d'échec.
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Déployer Nitro sur Figala

Figala exécute votre application Nitro comme un serveur dans l'UE, avec une base de données PostgreSQL facultative, des domaines
personnalisés et l'e-mail applicatif. Ce guide a été vérifié avec Nitro 2.13 le 2026-11-19.

## Déployer

- **Depuis votre dossier :** `npx figala deploy` (la CLI empaquette le dossier sans `.env*`, `.git` et `node_modules`, lance le build
  et attend que l'application soit en ligne). Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement, et avec l'offre Pro chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy nitro --repo my-app`.

Figala effectue le build avec Railpack : il détecte npm, pnpm, yarn ou bun à partir du fichier de verrouillage, la version de Node à partir de `engines.node`,
et exécute `install`, `build` et `start` depuis `package.json`. L'application doit écouter sur le port donné par la variable `PORT`.

## Configuration

Un fichier `figala.toml` facultatif à la racine du dépôt décrit les services, la base de données et les variables. Le fichier
ci-dessous est la configuration testée du modèle :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Sans preset, Nitro effectue le build pour `node-server` ; le serveur est `.output/server/index.mjs`. Il lit `PORT` et écoute sur toutes les interfaces ; `HOST` est facultatif (mesuré le 2026-11-19).

Le contrôle de santé (`health`) doit répondre par un code 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.

## Nitro sur Figala

- **Aucun preset Figala n'est nécessaire :** la sortie `node-server` par défaut est ce que Figala exécute.
- **Stockage :** `useStorage()` de Nitro avec le driver mémoire par défaut est propre à chaque instance et perdu au redémarrage. Pour les données qui
  doivent durer, utilisez la base de données du projet (`DATABASE_URL`), le stockage de fichiers (`[buckets.<name>]` dans `figala.toml`, les variables
  `S3_*`), ou un service Valkey.
- **Tâches planifiées :** préférez un service cron Figala (`type = "cron"`, `schedule`, `command`) au planificateur intégré au processus de Nitro
  lorsque plus d'une instance tourne (avec l'offre Business, un service web tourne sur 2 instances par défaut).

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références du type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet.
- Une nouvelle variable est un secret (masqué, jamais réaffiché) sauf si son nom porte un préfixe public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …) ; les variables à préfixe public sont aussi disponibles au moment du build, donc en modifier une
  nécessite un nouveau build (le résultat l'indique).

## Limites

- **Requêtes :** un corps de requête fait au maximum 100 MB, et la réponse doit commencer dans les 125 secondes (l'edge devant
  Figala). Diffusez les traitements longs en streaming, ou exécutez-les comme tâche ponctuelle (`figala job run`).
- **Build :** chaque build dispose de 2 vCPU et de 2 GiB de mémoire. Un build très volumineux (un gros bundle d'administration, un monorepo) peut en manquer ;
  l'échec indique `build.oom`. Allégez le build ou découpez-le.
- **Bac à sable :** les applications s'exécutent sous gVisor. L'ICMP brut (ping) et Docker à l'intérieur de l'application ne sont pas disponibles.
- **Mémoire :** la mémoire de l'offre est partagée entre les services d'un projet (offre gratuite : 512 MB pour une application). Définissez la taille d'un service dans
  `figala.toml` (`size = "1gb"`).

## Temps nécessaire

Le modèle a été mis en ligne depuis un dossier en environ 4.5 minutes avec un build à froid (11-19).

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur `localhost` au lieu de `0.0.0.0`, le script `start` est absent, le
  chemin du contrôle de santé n'existe pas, ou une variable nécessaire au build manque.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
