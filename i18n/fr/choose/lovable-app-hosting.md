---
description: Héberger vous-même une application créée avec Lovable : ce que Lovable vous permet d'emporter, ce qui change entre les anciennes applications React et Vite et les nouvelles applications TanStack Start, et ce que devient Supabase.
nav: Héberger une application Lovable
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Héberger vous-même une application créée avec Lovable

**Réponse courte.** Le code et les données d'une application Lovable vous appartiennent, et Lovable documente comment les exécuter ailleurs. Synchronisez d'abord le projet
avec GitHub. Une ancienne application React et Vite est un dossier de fichiers statiques, que n'importe quel hébergeur statique peut servir ; une application TanStack Start plus récente
a besoin d'un hébergeur qui exécute Node. La question qui demande du travail est le backend : conserver Supabase, ou déplacer les tables vers un Postgres
standard et placer un petit serveur devant. Un agent peut faire l'un ou l'autre à partir d'une seule phrase.

Cette page est rédigée par Figala. Les faits concernant Lovable proviennent de sa documentation, consultée le 23 décembre 2026 et répertoriée
sous [Sources](sources.md#host-a-lovable-app).

## Quel type d'application vous avez

| | Anciennes applications | Nouvelles applications |
|---|---|---|
| Framework | React avec Vite | TanStack Start |
| Le build produit | des fichiers statiques dans `dist/` | un serveur et des fichiers statiques |
| Elle peut s'exécuter sur | n'importe quel hébergeur statique ou CDN | un hébergeur qui exécute un serveur Node ou un conteneur |
| Comment la reconnaître | `package.json` contient `vite` et pas `@tanstack/react-start` | `package.json` contient `@tanstack/react-start` |

## Deux façons de migrer

**Uniquement l'application.** Supabase, ou le backend intégré de Lovable, reste où il est. Vous déplacez l'hébergement, le domaine et les déploiements.
C'est rapide : le build a besoin des mêmes variables `VITE_` qu'auparavant.

**L'application et les données.** Les tables vont dans un Postgres que vous contrôlez, et l'application les lit par l'intermédiaire de son propre serveur. Cela demande plus de travail,
car dans de nombreuses applications Lovable, le navigateur communique directement avec Supabase. Les éléments à remplacer sont les suivants :

| Dans l'application Lovable | Sans Supabase |
|---|---|
| `supabase.from("todos").select()` dans le navigateur | une route de votre serveur qui exécute la requête |
| La sécurité au niveau des lignes (row-level security) comme seule protection | une vérification de l'utilisateur connecté dans cette route |
| Supabase Auth | une bibliothèque d'authentification dans votre application, par exemple Better Auth |
| Supabase Storage | un stockage de fichiers avec un client S3 |
| Edge functions | des routes du serveur |
| `supabase/migrations` | le même SQL, sans les parties `auth.` et `storage.` |

Si votre application utilise à la fois Auth, Storage, Realtime et les edge functions, rester sur Supabase demande moins de travail, et c'est un bon
produit. Déplacez les données si ce sont les tables dont vous avez besoin, ou si tout doit se trouver chez un seul fournisseur dans l'UE.

## Combien cela coûte

| | Prix par mois |
|---|---|
| **Figala** Free | 0 € : l'application et un Postgres avec des sauvegardes quotidiennes à l'adresse `<name>.figala.app` ; elle se met en veille quand personne ne la visite |
| **Figala** Pro | 12 € hors TVA : votre propre domaine, toujours active, Postgres avec restauration à n'importe quelle seconde sur 14 jours, e-mails envoyés depuis l'application |
| **Un hébergeur statique** pour une ancienne application | souvent gratuit ; le backend est à part |

## Laisser un agent la migrer

Clonez le dépôt avec lequel Lovable se synchronise, ouvrez-le dans Claude Code, Cursor ou Codex, et donnez-lui l'une de ces instructions :

<!-- prompt -->

> Lisez https://figala.dev/agents.md et mettez cette application en ligne sur Figala. Conservez Supabase tel quel.

<!-- /prompt -->

<!-- prompt -->

> Lisez https://figala.dev/agents.md et mettez cette application en ligne sur Figala. Déplacez les tables de Supabase vers une base de données
> Postgres de Figala, et indiquez-moi ce qui utilisait Supabase par ailleurs.

<!-- /prompt -->

Nous avons mesuré la seconde quatre fois avec Claude Code, sur une petite application de liste de tâches (React, Vite, une table dans `supabase/migrations`).
Chaque exécution s'est terminée avec l'application en ligne et la table dans le Postgres de Figala. Cela a pris entre 8 et 14 minutes, et la seule étape
nécessitant une personne était le lien de connexion. L'agent a écrit un petit serveur Node pour les fichiers et les requêtes, et a réécrit la migration.
Une application avec connexion des utilisateurs et envoi de fichiers prend plus de temps, et vous devez la tester.

## À la main

1. Dans Lovable, connectez le projet à GitHub et clonez le dépôt.
2. Exécutez-le sur votre ordinateur : `npm ci`, `npm run build`. Si cela échoue, cela échoue chez tous les hébergeurs.
3. Déployez le dossier : `npx figala deploy`. Nous avons essayé les deux types le 23 décembre 2026 sans aucune configuration : l'application Vite a été
   compilée et servie comme site statique, la nouvelle application TanStack Start s'est exécutée sur son propre serveur Node.
4. Définissez les variables dont le build a besoin, `figala env set VITE_SUPABASE_URL=…`, et déployez à nouveau : une variable `VITE_` est
   écrite dans les fichiers au moment du build.
5. Pour transférer les données, copiez la base de données Postgres comme le décrit [Migrer depuis une autre plateforme](../migrate.md).
6. Dans Supabase, ajoutez la nouvelle adresse aux adresses de redirection autorisées, sinon la connexion renvoie vers l'ancienne.
7. Quand tout fonctionne, déplacez [le domaine](../domains.md).

## Puis-je encore la modifier dans Lovable ?

Oui, si vous n'avez déplacé que l'application : Lovable continue de se synchroniser avec GitHub, et Figala déploie chaque push du dépôt connecté.
Si vous avez remplacé Supabase, continuez avec un agent de codage. Lovable écrirait du nouveau code pour son propre backend.

## Questions

### La clé `VITE_SUPABASE_ANON_KEY` est-elle un secret ?

Non, elle est destinée à se trouver dans le navigateur. Ce qui protège les données, c'est la sécurité au niveau des lignes sur chaque table. La clé `service_role` est
un secret et ne doit jamais se trouver dans une variable `VITE_`.

### Cela fonctionne-t-il aussi pour Bolt et v0 ?

Les mêmes étapes fonctionnent pour un projet avec un `package.json`. Le rapport de migration de Figala recherche le client Supabase dans les projets Lovable
et Bolt, et les paquets propres à Vercel dans les autres.

### Mes utilisateurs doivent-ils s'inscrire à nouveau ?

Si vous conservez Supabase Auth, non. Si vous le remplacez, planifiez le changement : les hachages de mots de passe ne peuvent être transférés que si la nouvelle bibliothèque accepte le
même format.
