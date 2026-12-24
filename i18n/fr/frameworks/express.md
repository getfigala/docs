---
description: Déployer une application Express avec PostgreSQL sur des serveurs dans l'UE : le figala.toml testé, les migrations avant chaque mise en production, le réglage du proxy, les limites et que faire en cas d'échec.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Déployer Express (Node.js) sur Figala

Figala exécute votre application Express comme un serveur Node permanent dans l'UE, avec une base de données PostgreSQL managée, des domaines personnalisés
et l'e-mail. Ce guide a été vérifié avec Express 5.3 et pg 8.23 sur Node 24 le 2026-12-24. Les mêmes étapes fonctionnent pour Fastify,
Hono ou un simple serveur `node:http`.

L'offre gratuite fait tourner une application avec sa propre base PostgreSQL, sans carte bancaire ; l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante. Pro coûte 12 € par mois et par projet hors TVA : pas de mise en veille, un domaine personnalisé, une restauration à n'importe quelle seconde des 14 derniers jours
([tarifs](https://figala.dev/pricing.md)).

## Déployer

- **Depuis votre dossier :** `npx figala deploy`. La CLI empaquette le dossier sans `.env*`, `.git` ni les paquets installés, effectue le build et
  attend que l'application soit en ligne. Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement et, avec l'offre Pro, chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy express --repo my-app`.

Figala effectue le build avec Railpack : il détecte npm, pnpm, yarn ou bun d'après le fichier de verrouillage, la version de Node d'après `engines.node`,
et exécute `install`, `build` (s'il existe) et `start` depuis `package.json`.

## Configuration

Ce `figala.toml` à la racine du dépôt est celui que nous avons exécuté :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` s'exécute une fois par déploiement avec la nouvelle image, avant la bascule du trafic ; en cas d'échec, l'ancienne version continue
  de servir le trafic. Placez ici votre outil de migration : `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

Le contrôle de santé (`health`) doit répondre par un code 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.
## Express sur Figala

- **Écoutez sur le port que Figala vous attribue**, sur toutes les interfaces :

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Pas de fonctions, pas de démarrage à froid avec Pro :** le processus reste actif, donc les WebSockets, les server-sent events, les minuteurs et les caches en mémoire
  fonctionnent comme sur votre machine. Avec l'offre gratuite, l'application se met en veille après 15 minutes sans requête.
- **TypeScript :** ajoutez un script `build` (`tsc`) et démarrez le résultat (`node dist/server.js`).
- **Tâches en arrière-plan :** un deuxième service avec son propre `start` (par exemple `node worker.js`) dans le même `figala.toml` (à partir de l'offre
  Pro), ou un service `cron`.
- **L'adresse du visiteur** se trouve dans l'en-tête `cf-connecting-ip` ; la première entrée de `x-forwarded-for` peut être falsifiée.
- **Les fichiers téléversés** ne restent pas sur le disque de l'application après un déploiement : utilisez le [stockage de fichiers](../storage.md) ou un volume.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet. En savoir plus : [Variables et secrets](../variables.md).
- Une nouvelle variable est un secret (masqué, jamais réaffiché), sauf si son nom porte un préfixe public.

## Combien de temps cela prend

Notre application de test est passée de `figala deploy` à une adresse en ligne en 4 minutes 26 secondes le 2026-12-24, pour le premier build Node du projet.
Les builds suivants réutilisent les paquets installés.

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur `localhost` ou sur un port fixe au lieu de `PORT`, le script `start` est absent, ou un paquet dont le
  serveur a besoin figure uniquement dans `devDependencies`.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
- Les valeurs que chaque application doit respecter (taille des requêtes, mémoire de build, sandbox) : [Limites](../limits.md).
