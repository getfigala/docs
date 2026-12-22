---
description: Déployer une application Next.js sur Figala avec PostgreSQL et Drizzle : le figala.toml testé, les migrations, les variables, les limites et que faire en cas d'échec.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Déployer Next.js sur Figala

Figala exécute votre application Next.js comme serveur dans l'UE, avec une base de données PostgreSQL facultative, des domaines
personnalisés et l'e-mail applicatif. Ce guide a été vérifié avec Next.js 16.4 le 2026-11-19.

## Déployer

- **Depuis votre dossier :** `npx figala deploy` (la CLI empaquette le dossier sans `.env*`, `.git` ni `node_modules`, lance le build
  et attend que l'application soit en ligne). Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  est déployé, et avec l'offre Pro chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy nextjs --repo my-app` crée votre dépôt à partir du modèle Next.js + Drizzle.

Figala effectue le build avec Railpack : il détecte npm, pnpm, yarn ou bun à partir du lockfile, la version de Node à partir de `engines.node`,
et exécute `install`, `build` et `start` depuis `package.json`. L'application doit écouter sur le port de la variable `PORT`.

## Configuration

Un `figala.toml` facultatif à la racine du dépôt décrit les services, la base de données et les variables. Le fichier
ci-dessous est la configuration testée du modèle :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`next start` (le script `start` par défaut) écoute sur `PORT` ; `output: "standalone"` n'est pas nécessaire.

Le contrôle de santé (`health`) doit répondre 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.

## Next.js sur Figala

- **Server Actions et déploiements :** Figala définit `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` une fois par service (la même dans
  chaque build) et `NEXT_DEPLOYMENT_ID` par build, de sorte que les Server Actions continuent de fonctionner d'un déploiement à l'autre et entre les instances.
- **Rendu dynamique :** Next.js 16 effectue un rendu statique par défaut. Une page qui lit la base de données au moment de la requête doit
  l'activer explicitement, par exemple avec `await connection()` de `next/server` avant la requête en base ; sinon le build lit la
  base de données une seule fois.
- **Images :** `next/image` optimise sur le serveur (avec sharp) ; les images optimisées sont comptées dans la mémoire et le
  stockage temporaire de l'application.
- **ISR avec plus d'une instance :** le cache par défaut est propre à chaque instance. Avec `replicas > 1` (avec l'offre Business, la valeur par défaut
  est 2), utilisez un cache partagé (un service Valkey et un gestionnaire de cache), ou définissez `replicas = 1`.
- **Migrations :** placez-les dans `predeploy` (`npm run db:migrate` avec Drizzle, `npx prisma migrate deploy` avec Prisma) :
  elles s'exécutent une fois par déploiement, avec la nouvelle image, avant le basculement du trafic ; si elles échouent, l'ancienne version reste
  en service.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de la forme `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet.
- Une nouvelle variable est un secret (masqué, plus jamais affiché) sauf si son nom porte un préfixe public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …) ; les variables à préfixe public sont aussi disponibles au moment du build, donc en modifier une
  nécessite un nouveau build (le résultat l'indique).

## Limites

- **Requêtes :** un corps de requête fait au plus 100 MB, et la réponse doit commencer dans les 125 secondes (l'edge situé devant
  Figala). Diffusez les traitements longs en streaming, ou exécutez-les comme tâche ponctuelle (`figala job run`).
- **Build :** chaque build dispose de 2 vCPU et de 2 GiB de mémoire. Un très gros build (un gros bundle d'administration, un monorepo) peut en manquer ;
  l'échec indique `build.oom`. Allégez le build ou divisez-le.
- **Bac à sable :** les applications s'exécutent sous gVisor. ICMP brut (ping) et Docker dans l'application ne sont pas disponibles.
- **Mémoire :** la mémoire de l'offre est partagée entre les services d'un projet (offre gratuite : 512 MB pour une application). Définissez la taille d'un service dans
  `figala.toml` (`size = "1gb"`).

## Combien de temps cela prend

Le modèle (Next.js 16 + Drizzle + PostgreSQL) a été mis en ligne depuis un dossier en 6 minutes avec un build à froid (11-19) ; les builds suivants réutilisent le cache.

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur `localhost` au lieu de `0.0.0.0`, le script `start` est absent, le
  chemin du contrôle de santé n'existe pas, ou une variable nécessaire au build est manquante.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
