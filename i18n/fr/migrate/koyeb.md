---
description: Migrer une application de Koyeb vers Figala : services et ports dans figala.toml, variables d'environnement, base de données Postgres, domaine, et ce qui a changé chez Koyeb en 2026.
nav: Depuis Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Migrer depuis Koyeb

Koyeb a rejoint Mistral AI en février 2026 et a annoncé que son offre Starter disparaît pour les nouveaux utilisateurs, tandis que les organisations existantes conservent
ce qu'elles ont. Si vous voulez migrer une application web et sa base de données Postgres, voici comment passer à Figala.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape, vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Koyeb a été lu dans la documentation de Koyeb le 24 décembre 2026 ([sources](#sources)).

## 1. Écrire figala.toml

Koyeb conserve les paramètres d'un service dans son tableau de bord, et non dans un fichier ; notez-les donc une fois :

| Chez Koyeb | Dans `figala.toml` |
|---|---|
| un Web Service | un service avec `primary = true` |
| un Worker | `type = "worker"` (à partir de l'offre Pro) |
| Build command, Run command | `build`, `start` ; omettez-les lorsque la commande détectée est correcte |
| `web:` dans un `Procfile` | `start` |
| le port exposé | `port`, ou écoutez sur `PORT` |
| contrôle de santé HTTP | `health` |
| un Volume | `volume = { path = "/data", size = "1gb" }` |
| un Database Service | `[databases.db]` avec `engine = "postgres"` |
| un Secret | `figala env set KEY=value` |
| mise à l'échelle automatique, plusieurs régions | non disponible : `replicas` est un nombre fixe, dans une seule région |
| instances GPU | non disponible |

Un exemple complet :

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

Ensuite, `npx figala deploy`. La documentation de Koyeb ne décrit ni commande de pré-déploiement ni cron ; sur Figala, ce sont `predeploy` et un service avec
`type = "cron"`.

## 2. Transférer les variables

Dans les Settings du service, sous **Environment variables and files**, ouvrez **Bulk Edit** : les variables y sont affichées sous forme de lignes `NAME=VALUE`. Copiez-les
dans un fichier `.env`. Pour une valeur qui provient d'un secret Koyeb, `koyeb secrets reveal <name>` l'affiche. Omettez l'adresse de la base de
données, qui provient de la base de données propre au projet sur Figala. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée en tant que secret ; avec un agent, c'est `set_env`. Le code qui lit `KOYEB_PUBLIC_DOMAIN` ou `KOYEB_APP_NAME` a besoin d'une valeur que vous définissez vous-même. Supprimez le fichier `.env` lorsque vous avez terminé.

## 3. Copier la base de données Postgres

La chaîne de connexion se trouve dans l'onglet **Connection Details** du Database Service ; l'icône en forme d'œil affiche le mot de passe. Conservez `sslmode=require` à la fin.

Figala copie la base de données pour vous et compare le nombre de lignes de chaque table des deux côtés. Dans le panneau, il s'agit de la
page **Migration** ; avec l'API :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` est celui du rapport de compatibilité ([comment en lancer un](../migrate.md#the-compatibility-report)). La chaîne de connexion est
stockée chiffrée et supprimée à la fin de la copie.

À la main :

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` exécute le `psql` de votre ordinateur sur la base de données Figala à travers un tunnel ; rien ne doit être ouvert sur
Internet.

La copie est un instantané : les lignes écrites ensuite dans l'ancienne base de données ne sont pas reprises. Mettez l'ancienne application en lecture seule ou en mode maintenance
pour la copie finale, ou copiez une première fois pour tester, puis de nouveau juste avant la bascule, dans une base de données vierge. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), listez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

## 4. Vérifier, puis basculer le domaine

L'application fonctionne d'abord sur `<project>.figala.app`. Lorsque tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant le transfert du trafic ([transférer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, remplacez le `CNAME` vers `….cname.koyeb.app` par celui que Figala affiche.

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui est différent

- **Un prix fixe par projet.** L'offre Pro coûte 12 € par mois hors TVA pour jusqu'à 3 services dans 1 GB de mémoire, base de données comprise
  ([tarifs](https://figala.dev/pricing.md)).
- **L'offre gratuite** permet d'exécuter un service web, une tâche cron et une base de données Postgres sans carte bancaire, y compris pour un usage commercial ; l'application se met en veille après 15
  minutes sans requêtes.
- **Une seule région**, Nuremberg en Allemagne, et pas de GPU. Pour servir des modèles d'IA, Koyeb reste la solution la plus adaptée.
- **L'e-mail** fait partie de la plateforme : [e-mail applicatif](../email.md) via SMTP.

## Deux mois de crédit

Avec votre dernière facture Koyeb, vous obtenez deux mois de frais Figala sous forme de crédit, une fois par organisation : [comment
l'envoyer](../migrate.md#migration-credit).

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migre cette application de Koyeb vers Figala. Lis d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/koyeb.md. Écris
> figala.toml, déploie, et préviens-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Consultées le 24 décembre 2026 :

- [Koyeb rejoint Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Variables d'environnement](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build depuis Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Bases de données](https://www.koyeb.com/docs/databases)
- [Référence de la CLI Koyeb](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domaines](https://www.koyeb.com/docs/run-and-scale/domains)
