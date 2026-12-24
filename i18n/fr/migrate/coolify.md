---
description: Déplacer des applications d'un serveur Coolify auto-hébergé vers Figala : ressources sous forme de services, Docker Compose, variables d'environnement, base de données Postgres, tâches planifiées, domaine, et quand rester sur Coolify.
nav: Depuis Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Migrer depuis Coolify

Coolify exécute vos applications sur un serveur dont vous assurez la maintenance. Passer à Figala signifie que le serveur, ses mises à jour, ses sauvegardes et sa supervision
ne sont plus à votre charge. Les applications elles-mêmes changent peu : Figala construit le même Dockerfile, le même fichier Compose et les mêmes projets Railpack.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape, vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Coolify a été lu dans la documentation de Coolify le 24 décembre 2026 ([sources](#sources)).

## 1. Écrire figala.toml

| Sur Coolify | Sur Figala |
|---|---|
| une application depuis Git, construite avec Nixpacks ou Railpack | un service ; Railpack la détecte, le plus souvent sans configuration |
| une application avec un Dockerfile | le même `Dockerfile` |
| une ressource Docker Compose | `figala init --from docker-compose.yml` écrit le `figala.toml` ([Docker Compose](../docker-compose.md)) |
| une image prête à l'emploi | `type = "image"` avec un tag exact |
| Ports Exposes | `port`, ou écoutez sur `PORT` |
| Commande de pré-déploiement | `predeploy` : elle s'exécute dans la nouvelle image avant la bascule ; Coolify l'exécute dans l'ancien conteneur |
| Commande de post-déploiement | une [tâche ponctuelle](../cli.md#figala-job) |
| Tâches planifiées | un service avec `type = "cron"`, `schedule` et `command` ; la planification de Figala est en UTC, celle de Coolify suit le fuseau horaire du serveur |
| Stockage persistant | `volume = { path = "/data", size = "1gb" }`, ou le [stockage de fichiers](../storage.md) |
| une ressource Postgres | `[databases.db]` avec `engine = "postgres"` |
| un service en un clic (n8n, Umami, …) | l'un des [modèles](https://figala.dev/templates), ou son image |

Un exemple complet :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ensuite, `npx figala deploy`. Un projet Figala correspond à une application avec ses services et une base de données ; créez un projet pour chaque application du serveur.

## 2. Déplacer les variables

Sur la page **Environment Variables** de la ressource, passez à la vue Developer : elle affiche toutes les valeurs au format `.env`. Copiez-les dans un
fichier `.env`. Une valeur verrouillée ne peut pas être relue : récupérez-la à sa source, ou créez-en une nouvelle. Supprimez l'adresse de la base de données, qui
provient, sur Figala, de la base de données propre au projet. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée comme secret ; avec un agent, c'est `set_env`. Le code qui lit `COOLIFY_URL`, `COOLIFY_FQDN` ou une variable `SERVICE_FQDN_…` a besoin d'une valeur que vous définissez vous-même. Supprimez le fichier `.env` lorsque vous avez terminé.

## 3. Copier la base de données Postgres

Vous avez accès au serveur, il n'y a donc rien à ouvrir. Par SSH, avec le nom du conteneur de la base de données :

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` exécute le `psql` de votre ordinateur sur la base de données Figala à travers un tunnel ; rien ne doit être ouvert sur
Internet.

Comparez ensuite le nombre de lignes de vos tables les plus importantes : `figala db query "select count(*) from users"`. Un fichier de sauvegarde
créé par Coolify est au format personnalisé de `pg_dump` ; `pg_restore --no-owner --no-acl -f dump.sql <file>` le convertit en SQL.

La copie est un instantané : les lignes écrites dans l'ancienne base de données après la copie ne sont pas transférées. Mettez l'ancienne application en lecture seule ou en mode maintenance
pour la copie finale, ou copiez une première fois pour tester, puis de nouveau juste avant la bascule, dans une base de données vierge. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), déclarez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

## 4. Vérifier, puis basculer le domaine

L'application s'exécute d'abord sur `<project>.figala.app`. Lorsque tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant le déplacement du trafic ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, supprimez l'enregistrement `A` qui pointe vers votre serveur, et créez le `CNAME` que Figala affiche. Pour le domaine racine, consultez
[le domaine racine (apex)](../domains.md#the-apex-domain-examplecom).

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Quand rester sur Coolify

- **De nombreuses petites applications sur un seul serveur :** le serveur coûte le même prix quel que soit le nombre d'applications qu'il exécute. Pour une agence qui a dix petits sites, Coolify est
  moins cher ; [Figala et Coolify comparés](https://figala.dev/compare/coolify) présente les chiffres.
- **Vous avez besoin d'un accès root**, de ports TCP ou UDP bruts, d'un GPU, ou d'un logiciel qui exige une machine entière.
- **Vous aimez gérer des serveurs**, et quelqu'un prend le relais lorsque vous êtes en vacances.

Ce que Figala fait à votre place : les mises à jour du système et de la base de données, les sauvegardes avec un test de restauration, les certificats, la supervision, l'isolation
entre applications avec gVisor, et la distribution des e-mails. Pro coûte 12 € par mois hors TVA par projet.

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migrez cette application de Coolify vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/coolify.md. Écrivez
> figala.toml, déployez, et prévenez-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Lues le 24 décembre 2026 :

- [Variables d'environnement](https://coolify.io/docs/applications/configuration/environment-variables)
- [Configuration générale : build packs, pré-déploiement et post-déploiement](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Sauvegardes](https://coolify.io/docs/databases/backups)
- [Tâches planifiées](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domaines](https://coolify.io/docs/core/networking/domains)
