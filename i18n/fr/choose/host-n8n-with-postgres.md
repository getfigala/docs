---
description: Exécutez votre propre n8n avec PostgreSQL, HTTPS, webhooks, e-mail et sauvegardes : ce dont il a besoin, ce qu'il coûte sur plusieurs plateformes et la configuration qui le déploie sur Figala.
nav: Héberger n8n avec Postgres
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# Héberger n8n avec PostgreSQL

**Réponse courte.** Un n8n auto-hébergé a besoin d'un conteneur qui ne se met jamais en veille, d'environ 1 GB de mémoire, d'une base de données PostgreSQL, d'une adresse
HTTPS publique pour les webhooks et d'une clé de chiffrement fixe. Sur Figala, le modèle n8n met tout cela en place en deux minutes environ avec
Pro, à 12 € par mois, et Postgres peut revenir à n'importe quelle seconde des 14 derniers jours. Votre propre serveur ou une plateforme qui exécute n'importe quel
conteneur revient moins cher si vous vous occupez des sauvegardes. n8n Cloud est le bon choix si vous ne voulez pas mettre à jour n8n vous-même.

Cette page est rédigée par Figala. Les informations sur n8n proviennent de sa documentation, les prix des pages des fournisseurs eux-mêmes,
consultées le 23 décembre 2026 et répertoriées dans les [Sources](sources.md#host-n8n-with-postgres).

## Pourquoi PostgreSQL

n8n utilise SQLite par défaut : un seul fichier à côté du programme. Il prend également en charge PostgreSQL 16, 17 et 18. Avec PostgreSQL

- les workflows, les identifiants et l'historique des exécutions se trouvent dans une base de données dotée de vraies sauvegardes,
- le conteneur peut être remplacé ou mis à jour sans les perdre,
- vous pouvez passer plus tard au mode file d'attente avec plusieurs workers.

## Ce dont n8n a besoin

| Besoin | Raison |
|---|---|
| Un conteneur toujours actif | un workflow avec une planification ou un webhook ne démarre pas sur une application en veille |
| Environ 1 GB de mémoire | l'éditeur et les exécutions partagent un même processus |
| PostgreSQL | voir ci-dessus |
| Une `N8N_ENCRYPTION_KEY` fixe | n8n s'en sert pour chiffrer les identifiants enregistrés ; avec une nouvelle clé, ils sont illisibles |
| L'adresse publique dans `N8N_WEBHOOK_URL` | sinon, n8n affiche des adresses de webhook que personne ne peut atteindre |
| SMTP | invitations et réinitialisations de mot de passe |
| Un petit volume pour `/home/node/.n8n` | paramètres et fichiers écrits par les workflows |

## Ce que cela coûte

Par mois, hors TVA, pour un n8n et son PostgreSQL :

| Où | Prix | Qui met à jour et sauvegarde |
|---|---|---|
| **Figala** Pro | 12 € | Figala gère Postgres et ses sauvegardes ; vous changez la version de n8n |
| **Hostim.dev** | environ 3.50 € | sauvegardes quotidiennes de la base de données, 7 jours ; vous changez la version de n8n |
| **Sliplane** serveur Starter | 9 € | votre propre conteneur Postgres sur le même serveur, sans sauvegardes gérées ; avec Postgres géré, 28 € |
| **Pethost** Starter | 9.99 € | instantanés chaque nuit ; la machine a de la place pour d'autres applications |
| **n8n Cloud** Starter | 20 €, facturés à l'année | n8n s'occupe de tout ; 2,500 exécutions par mois |

Un n8n auto-hébergé n'a pas de limite du nombre d'exécutions. Sur Figala, il utilise toute la mémoire de Pro : prévoyez donc un projet qui lui soit propre.

## Le déployer sur Figala

Le modèle se trouve sur [figala.dev/templates](https://figala.dev/templates). Avec la CLI :

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Ou demandez-le à votre agent :

<!-- prompt -->

> Déployez le modèle n8n sur Figala avec une base de données Postgres, et donnez-moi l'adresse.

<!-- /prompt -->

Il nécessite une offre payante, car il ne se met jamais en veille et dispose d'un volume ; la commande vous donne le lien de paiement. Voici ce que
contient le modèle, si vous préférez le conserver dans votre propre dépôt :

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

La clé de chiffrement est générée une seule fois et reste la même à chaque déploiement. Lorsque nous avons mesuré le modèle, n8n a répondu sur son
adresse de contrôle de santé 130 secondes après le démarrage, avec les tables créées.

**Le premier visiteur devient le propriétaire de n8n.** L'adresse reste donc fermée à tout le monde sauf à vous jusqu'à ce que vous ayez créé le
compte propriétaire et que vous l'ayez ouverte.

## Déplacer un n8n existant

1. Définissez l'ancienne clé de chiffrement sur le nouveau n8n : `figala env set N8N_ENCRYPTION_KEY`, avec la valeur de l'ancien `.env` ou du
   fichier `config` de son dossier `.n8n`. Sans elle, les identifiants enregistrés sont illisibles.
2. Si l'ancien utilise PostgreSQL, copiez la base de données comme le décrit [Migrer depuis une autre plateforme](../migrate.md) ; les
   workflows, les utilisateurs et les identifiants sont copiés avec elle.
3. S'il utilise SQLite, téléchargez les workflows dans l'ancien éditeur, importez-les dans le nouveau et saisissez à nouveau les identifiants.
4. Ouvrez chaque workflow qui démarre par un webhook et changez l'adresse dans le service qui l'appelle.

Si vous avez un fichier Compose, [le convertisseur](../docker-compose.md) écrit la configuration à partir de celui-ci.

## Quand Figala n'est pas le bon endroit

- **Vous avez besoin du mode file d'attente avec plusieurs workers.** Cela représente un n8n principal, des workers et Valkey, soit plus que la mémoire de Pro : comptez
  Business, 49 €.
- **Vous proposez n8n à vos clients.** La licence de n8n autorise votre propre usage interne, chez n'importe quel hébergeur.
- **Vos workflows utilisent des heures de temps processeur chaque jour.** Votre propre serveur revient moins cher.

## Questions

### n8n peut-il fonctionner avec une offre gratuite ?

Pas de manière utile. Avec l'offre gratuite de Figala, l'application se met en veille après 15 minutes sans visiteur, et une planification dans n8n ne la
réveille pas.

### Comment mettre à jour n8n ?

Changez la version dans `image` et déployez. n8n s'arrête un instant, car deux copies ne peuvent pas utiliser le même volume. Avant une étape
importante, lisez les notes de n8n sur les changements incompatibles ; en cas de problème, restaurez la base de données à la minute précédant la mise à jour et
revenez à la version précédente.

### n8n peut-il accéder à ma base de données chez un autre fournisseur ?

Oui, les connexions sortantes sont ouvertes, sauf sur les ports SMTP 25, 465 et 587.
