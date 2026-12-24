---
description: Comment Figala stocke les secrets. Chiffrement des variables, qui peut lire une valeur, où elle est masquée et où elle ne l'est pas, builds, préversions (previews), agents, rotation après une fuite, export et suppression.
nav: Traitement des secrets
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Traitement des secrets

Un secret est une valeur dont votre application a besoin et que personne d'autre ne doit voir : une clé d'API, un mot de passe, une clé de signature. Sur Figala, c'est une
[variable](variables.md), et toute nouvelle variable est un secret, sauf si son nom porte un préfixe public. Cette page indique où la
valeur est stockée, qui peut la lire et que faire en cas de fuite.

## Où une valeur est stockée

| Emplacement | Comment |
|---|---|
| La base de données de la plateforme | Chiffrée avec AES-256-GCM. Chaque valeur a sa propre clé de données, et cette clé est elle-même chiffrée par une clé maîtresse (chiffrement d'enveloppe). La valeur chiffrée est liée à sa ligne : copiée dans une autre, elle ne peut pas être déchiffrée |
| Les sauvegardes de cette base de données | Les mêmes valeurs chiffrées. La clé maîtresse ne se trouve ni dans la base de données ni dans ses sauvegardes |
| Le cluster | Pendant que l'application s'exécute, ses variables se trouvent dans un Secret Kubernetes, dans le namespace propre au projet, et le cluster stocke les Secrets sous forme chiffrée |
| Votre application | Variables d'environnement du processus, en clair, comme toute application les attend |
| Les déploiements passés | Chaque déploiement conserve une copie chiffrée des valeurs avec lesquelles il s'est exécuté, afin qu'un rollback démarre l'application telle qu'elle était |

La clé maîtresse est détenue par Figala. Il n'existe pas de clé gérée par le client : pour les données que Figala ne doit pas pouvoir lire, chiffrez-les
dans le navigateur ou de votre côté, avec une clé que vous ne stockez jamais ici.
[Qui exploite Figala](https://figala.dev/trust) explique ce que cela signifie.

## Qui peut lire une valeur

| Qui | Ce qui est obtenu |
|---|---|
| Lister les variables : le tableau de bord, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | Les noms. La valeur d'un secret est `null` pour tout le monde, propriétaires compris |
| `figala run`, `figala db connect` | Les valeurs, pour une seule commande ou connexion locale. Il faut être propriétaire ou administrateur, ou disposer d'un jeton avec la portée `admin`, et chaque utilisation figure dans le journal d'audit |
| `figala export` | Les valeurs, dans `variables.json` et `env/`. Seuls les propriétaires et les administrateurs peuvent le lancer, et chaque téléchargement figure dans le journal d'audit |
| Votre agent via MCP | Jamais une valeur. Aucun outil n'en renvoie, elle ne peut donc pas se retrouver dans une conversation |
| Votre application | Ses propres variables. Un autre projet ne peut pas y accéder |
| Le personnel de Figala | L'administration interne ne comporte aucune vue des valeurs |

Les modifications figurent dans le journal d'audit avec les noms des variables, sans les valeurs.

## Où les valeurs sont masquées, et où elles ne le sont pas

Les valeurs de secrets connues sont remplacées par `[redacted]` dans :

- le journal de build,
- le journal d'une migration et d'une tâche ponctuelle (`figala job`),
- l'extrait transmis à l'explication par IA d'un déploiement en échec. Dans cet extrait, les formats de clés courants, les mots de passe contenus dans les URL et
  les adresses e-mail sont également supprimés, même s'ils n'ont jamais été définis comme variable.

**Le journal d'exécution n'est pas masqué.** Ce que votre application affiche pendant son exécution est stocké tel quel. N'affichez pas de jetons, d'en-têtes de requête
complets ni l'environnement.

Les valeurs de moins de 4 caractères ne sont masquées nulle part : les masquer rendrait le journal illisible.

## Les secrets dans un build

- Un build ne reçoit que les variables marquées pour le moment du build (`--build`) et celles qui portent un préfixe public.
- La valeur parvient au build sous forme de fichier secret monté, elle n'est donc pas écrite dans une couche de l'image. Une étape de build que vous avez
  vous-même définie peut toutefois la copier dans un fichier : ne le faites pas.
- `NEXT_PUBLIC_`, `VITE_` et les autres [préfixes publics](variables.md#public-prefixes-and-build-time) sont destinés aux valeurs que
  le navigateur reçoit. Tout ce qui porte un tel nom est public.

## Préversions (previews)

Une préversion (preview) reçoit les variables de l'organisation, du projet et de son propre environnement, jamais celles de la production. Une préversion
d'une pull request provenant d'un fork ne reçoit aucun secret de l'organisation ni du projet, et son build n'est pas lancé tant qu'un propriétaire ou un
administrateur ne l'a pas approuvée ([Préversions (previews)](previews.md)).

## Définir un secret en toute sécurité

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Pour une valeur que personne n'a besoin de connaître, laissez Figala la créer. Dans `figala.toml` :

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Ne committez pas de secrets : `figala deploy` exclut les fichiers `.env` de l'envoi.

## En cas de fuite d'un secret

1. **Créez la nouvelle clé** auprès du service qui l'a émise.
2. **Définissez-la :** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Redéployez :** `figala redeploy`. Les instances en cours d'exécution conservent l'ancienne valeur jusque-là.
4. **Révoquez l'ancienne clé** auprès du service qui l'a émise. Cette étape met fin à l'utilisation abusive. Un rollback vers un déploiement antérieur rétablit
   la valeur avec laquelle ce déploiement s'est exécuté, une ancienne clé ne doit donc plus fonctionner.
5. **Consultez le journal d'audit** dans le tableau de bord et recherchez-y `variables.reveal` et `variables.update`.

Ce qui peut être remplacé sur Figala :

| Identifiant | Comment |
|---|---|
| Jeton d'API (`fgl_…`) | Révoquez-le dans le tableau de bord et créez-en un nouveau. Les jetons expirent au plus tard après 365 jours, et seul un hachage en est stocké |
| Identifiant SMTP | `figala mail smtp revoke <id>`, puis `figala mail smtp create` |
| Clés d'un bucket | `POST /v1/buckets/{id}/keys`, ou la page du bucket dans le tableau de bord |
| Un secret généré | `figala env set SESSION_SECRET --stdin` avec une nouvelle valeur |
| Mot de passe d'une base de données | Pas encore disponible. L'accès depuis Internet est désactivé par défaut, et `figala db public off` le ferme immédiatement ; à l'intérieur du cluster, aucun autre projet ne peut accéder à la base de données |

## Export et suppression

Un export contient tous les secrets, car le projet vous appartient ; ses parties sont chiffrées au repos et téléchargées au moyen de liens
valables une heure ([Export et changement de fournisseur](export.md)).

Lorsqu'un projet est supprimé, ses variables sont conservées sous forme chiffrée pendant 7 jours, afin qu'il puisse être restauré, puis sont supprimées
définitivement.

## Signaler un problème

Si un secret apparaît là où cette page indique qu'il ne le peut pas, signalez-le-nous : [Sécurité](security.md).
