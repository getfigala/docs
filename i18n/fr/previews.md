---
description: Préversions (previews) de pull request sur Figala : un environnement avec sa propre adresse et sa propre base de données pour chaque pull request, la protection, les forks, la mise en veille et les limites.
nav: Préversions
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Préversions

Avec un dépôt GitHub connecté, chaque pull request obtient son propre environnement : une préversion (preview) avec les services construits à partir
de la tête (head) de la pull request, leur propre adresse et, si la production a une base de données, une base de données vide qui leur est propre. Lorsque la pull
request est fermée, la préversion et sa base de données sont supprimées. Les préversions sont incluses dans les offres Pro, Business, Studio et Agency.

| Élément | Valeur |
|---|---|
| Nom de l'environnement | `pr-<number>` |
| Adresse | `<service>--<project>--pr-<number>.figala.app` |
| Taille | 384 Mo de mémoire pour l'application, 128 Mo pour la base de données |
| Actives en même temps | Pro 1 par projet, Business 3 ; Studio 2 et Agency 5 sur l'ensemble de l'organisation |
| Mise en veille | après 24 heures sans requête ; la première requête la réveille |

La pull request reçoit un seul commentaire, mis à jour avec l'adresse et l'état, ainsi qu'un check et un déploiement GitHub.

## Configuration

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database` : la base de données de la préversion démarre vide (`empty`) ; exécutez vos migrations et votre seed dans `predeploy`. La copie
  des données de production dans une préversion n'est pas encore disponible.
- `protection` : qui peut ouvrir une préversion. `none` (toute personne disposant de l'adresse), `figala-login` (les membres de l'organisation,
  après connexion), ou `password` (définissez le mot de passe avec `figala previews protect <pr> password --stdin`, jamais dans le
  fichier).

## Variables

Une préversion reçoit les variables de l'organisation, du projet et de son propre environnement, jamais celles de la production.
Définissez les valeurs propres à une préversion avec `--scope environment --env pr-12`, ou au niveau du projet pour toutes les préversions.

## Pull requests provenant de forks

Rien ne se build depuis un fork tant qu'un propriétaire ou un administrateur ne l'a pas approuvé : `figala previews approve <pr>`, l'outil `approve_preview`
(une personne confirme), ou un commentaire `/figala approve` provenant d'un compte GitHub lié à un tel utilisateur. Chaque nouveau commit
nécessite une nouvelle approbation. La préversion d'un fork ne reçoit aucun secret de l'organisation ni du projet.

## Commandes

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Avec MCP : `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Les bases de données des préversions ne sont pas
sauvegardées.
