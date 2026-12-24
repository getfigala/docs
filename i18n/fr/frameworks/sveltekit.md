---
description: Déployer une application SvelteKit avec rendu côté serveur sur des serveurs situés dans l'UE : adapter-node, le figala.toml testé, les actions de formulaire derrière le proxy, une base de données PostgreSQL, les limites et que faire en cas d'échec.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# Déployer SvelteKit sur Figala

Figala exécute votre application SvelteKit en tant que serveur Node dans l'UE, avec, en option, une base de données PostgreSQL, des domaines personnalisés et l'e-mail.
Ce guide a été vérifié avec SvelteKit 3.3 et adapter-node 6 sur Node 24 le 2026-11-19.

L'offre gratuite exécute une application avec son propre PostgreSQL, sans carte bancaire ; l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante. Pro coûte 12 € par mois et par projet hors TVA : pas de mise en veille, un domaine personnalisé, une restauration à n'importe quelle seconde des 14 derniers jours
([tarifs](https://figala.dev/pricing.md)).

## Déployer

- **Depuis votre dossier :** `npx figala deploy`. La CLI empaquette le dossier sans `.env*`, `.git` ni les paquets installés, effectue le build et
  attend que l'application soit en ligne. Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement et, avec l'offre Pro, chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy sveltekit --repo my-app`.

Figala effectue le build avec Railpack : il détecte npm, pnpm, yarn ou bun à partir du fichier de verrouillage, la version de Node à partir de `engines.node`,
et exécute `install` et `build` depuis `package.json`.

## Configuration

Ce `figala.toml` à la racine du dépôt est celui qu'utilise le modèle :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

Le contrôle de santé (`health`) doit répondre 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.
## SvelteKit sur Figala

- **L'adaptateur :** `npm i -D @sveltejs/adapter-node`, puis passez-le au plugin dans `vite.config.ts` (SvelteKit 3 ; dans
  SvelteKit 2, il se place dans `svelte.config.js`) :

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  `adapter-auto` ne produit pas de serveur pour Figala : le build se termine donc sans rien à démarrer.
- **Port et adresse :** le serveur issu du build lit `PORT` et écoute sur `0.0.0.0` par défaut ; il n'y a rien à définir.
- **Actions de formulaire :** adapter-node tire l'adresse de l'en-tête `host` et suppose `https`, ce qui est correct derrière le proxy
  de Figala. Si vous voyez « Cross-site POST form submissions are forbidden », définissez `ORIGIN` avec l'adresse complète de l'application.
- **Le chemin du contrôle de santé :** une route qui répond 200, par exemple `src/routes/health/+server.ts` avec
  `export const GET = () => new Response("ok");`.
- **Une base de données :** ajoutez `[databases.db]` avec `engine = "postgres"`, définissez `DATABASE_URL = "${{db.DATABASE_URL}}"` sous
  `[services.web.env]`, et lisez-la côté serveur. Les migrations se placent dans `predeploy`.
- **Un site statique** (adapter-static) n'a pas besoin de serveur : déployez-le en tant que [service statique](../figala-toml.md).

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet. En savoir plus : [Variables et secrets](../variables.md).
- Une nouvelle variable est un secret (masqué, jamais réaffiché), sauf si son nom comporte un préfixe public.
- Les variables `PUBLIC_` sont également transmises au build ; en modifier une nécessite donc un nouveau build (le résultat l'indique).

## Combien de temps cela prend

Le modèle a été mis en ligne depuis un dossier en moins de 5 minutes avec un build à froid (287 secondes, 2026-11-19) ; les builds suivants réutilisent le cache.

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'adaptateur est toujours `adapter-auto`, la commande `start` est absente ou le chemin du contrôle de santé n'existe pas.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
- Les valeurs que chaque application doit respecter (taille des requêtes, mémoire de build, sandbox) : [Limites](../limits.md).
