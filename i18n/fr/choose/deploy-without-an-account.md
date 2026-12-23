---
description: Quelles plateformes permettent, à vous ou à votre agent IA, de déployer une application avant toute inscription : ce qui peut être déployé, combien de temps l'application reste en ligne, les limites, la commande exacte et comment l'application devient la vôtre.
nav: Déployer sans compte
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Déployer une application sans créer de compte au préalable

**Réponse courte.** Cloudflare, Vercel, Netlify, Railway et Figala vous permettent de mettre quelque chose en ligne avant de vous inscrire, et vous
donnent un lien pour en prendre possession. Ce qu'elles acceptent diffère : Cloudflare accepte des Workers, Vercel et Netlify acceptent des sites, Railway
fournit une machine Linux dans le navigateur ou via SSH, Figala construit le dossier sous forme de conteneur et ajoute une base de données Postgres. Vous
avez environ une heure pour récupérer le déploiement ; Railway donne une heure pour construire et un jour de plus pour récupérer.

Cette page est rédigée par Figala. Les informations sur les autres plateformes proviennent de leurs propres pages, lues le 23 décembre 2026 et listées
sous [Sources](sources.md#deploy-without-an-account).

## Le tableau

| Plateforme | Commande | Ce que vous pouvez déployer |
|---|---|---|
| **Figala** | `npx figala deploy` | un dossier contenant une application web dans n'importe quel langage que Railpack ou votre Dockerfile peut construire |
| **Cloudflare** | `npx wrangler deploy --temporary` | un Worker avec fichiers statiques, KV, D1, Durable Objects, Hyperdrive, Queues ; des sites statiques dans le navigateur |
| **Vercel** | `vercel deploy --temporary` | des projets statiques et des projets basés sur un framework, construits sur votre ordinateur ; des sites statiques dans le navigateur |
| **Netlify** | `netlify deploy --allow-anonymous` | un site depuis la CLI ; dans le navigateur, les fichiers tels quels, sans build |
| **Railway** | `ssh railway.new` | une machine virtuelle Linux ; dans le navigateur, des sites et des bases de données |

Ce qu'il advient du déploiement jusqu'à ce que quelqu'un le récupère :

| Plateforme | Durée en ligne sans récupération | Base de données sans compte | Qui peut l'ouvrir avant la récupération |
|---|---|---|---|
| **Figala** | 1 heure | Postgres | uniquement la personne qui le récupère |
| **Cloudflare** | 60 minutes | D1 (SQLite), 100 Mo | non documenté |
| **Vercel** | 1 heure | non documenté | non documenté |
| **Netlify** | 1 heure | non documenté | protégé par mot de passe jusqu'à la récupération |
| **Railway** | 60 minutes pour construire, puis 24 heures pour récupérer | oui, dans le navigateur | uniquement l'adresse IP qui l'a créé |

Pour Render, Heroku, Fly.io, Zeabur, Pethost et Nodion, nous n'avons trouvé dans leur documentation aucun moyen de déployer sans
compte. Leurs guides commencent par une inscription ou mentionnent un compte comme prérequis.

### Uniquement une base de données ou un backend

| Service | Ce que vous obtenez | Durée de vie sans récupération | Commande |
|---|---|---|---|
| **Neon** | Postgres, 100 Mo de stockage, 1 Go de transfert | 72 heures | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | 72 heures par défaut | `npx create-db@latest` |
| **Convex** | un backend avec sa base de données | arrêté après 1 jour, supprimé après 5 | l'agent suit `convex.dev/auth.md` |
| **Appwrite Zero** | des tables, des fonctions et des sites | une fenêtre de build de 60 minutes, puis 24 heures pour récupérer | `npx appwrite-cli@latest zero` |

Il existe aussi des services plus petits, parmi lesquels OpenPouch (sites statiques et certaines applications Node.js, normalement 72 heures), here.now
(fichiers statiques, 24 heures) et ZeroDeploy (fichiers statiques, 72 heures).

## Fonctionnement sur Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Ce qui est empaqueté :** le dossier sans `.env*`, `.git` ni `node_modules`, jusqu'à 100 Mo.
- **Ce que vous pouvez utiliser avant la récupération :** les variables, une base de données Postgres, de nouveaux déploiements, les journaux. Un domaine personnalisé, l'envoi d'e-mails
  depuis l'application et un volume sont disponibles ensuite.
- **Après la récupération**, l'application est un projet gratuit à l'adresse `<name>.figala.app`. Aucune carte bancaire n'est demandée. Si personne ne la récupère, elle est
  supprimée au bout d'une heure, la base de données aussi.
- **Un agent fait la même chose.** Donnez-lui cette phrase :

<!-- prompt -->

> Lisez https://figala.dev/agents.md et déployez cette application sur Figala.

<!-- /prompt -->

Il déploie d'abord, puis vous donne le lien de récupération. Il ne demande jamais de mot de passe ni de jeton. Les détails se trouvent sur
[Déployer avant de se connecter](../claim.md).

## Points à surveiller

- **Quiconque ouvre le lien de récupération obtient l'application.** Ne l'envoyez à personne d'autre, quelle que soit la plateforme.
- **N'y mettez pas de vraies données client.** Un déploiement non récupéré est temporaire : les données disparaissent avec lui.
- **Il existe une limite par adresse IP** chez Netlify, Railway, Appwrite et Figala, cela ne fonctionne donc pas comme étape de CI.
  Vercel le précise au sujet de sa propre commande. En CI, utilisez un jeton.
- **Vérifiez qui peut voir l'application.** Sur certaines plateformes, l'adresse est immédiatement publique.

## Quand une autre plateforme convient mieux

- **Une page statique à montrer à quelqu'un en moins d'une minute :** Netlify Drop ou Vercel Drop, dans le navigateur, sans terminal.
- **Du code écrit pour Workers :** Cloudflare.
- **Uniquement un Postgres pour un test sur votre propre ordinateur :** Neon ou Prisma Postgres. Ils le conservent pendant trois jours.
- **Une machine à explorer :** la machine virtuelle de Railway.

## Questions

### Est-ce vraiment gratuit ?

Sur Figala, l'heure qui précède la récupération et l'offre gratuite qui la suit ne coûtent rien. L'offre gratuite n'a pas de limite de durée : l'application se met en veille
après 15 minutes sans visiteur et se réveille à la requête suivante. Les limites figurent sur la
[page des tarifs](https://figala.dev/pricing.md).

### Puis-je déployer un projet Docker Compose de cette façon ?

Convertissez-le d'abord : [Déployer à partir d'un fichier Docker Compose](../docker-compose.md). Un projet qui nécessite plus qu'un service
web, une tâche cron et une base de données requiert une offre payante.

### Pourquoi les plateformes font-elles cela ?

Les agents écrivent et exécutent du code par eux-mêmes, et un formulaire d'inscription est l'endroit où ils s'arrêtent. Avec un lien de récupération, la personne décide à
la fin, avec l'application en fonctionnement sous les yeux.
