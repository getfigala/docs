---
description: Postgres, MariaDB et Valkey sur Figala : création d'une base de données, variables que reçoit l'application, sauvegardes, restauration à un instant précis, tunnels, requêtes en lecture seule et accès public.
updated: 2026-12-24
source: databases.md
source_hash: 8aaa4fd5d23410f5
translation: machine
---
# Bases de données

Chaque environnement d'un projet peut avoir une base de données : **Postgres** (17 ou 18, 18 par défaut), **MariaDB** (12) ou
**Valkey** (9). Postgres est inclus dans toutes les offres ; MariaDB et Valkey sont inclus dans Pro, Studio et Agency ([tarifs](https://figala.dev/pricing.md)).
La base de données s'exécute à côté de l'application, dans le même projet, et sa taille dépend de l'offre.

## En créer une

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Ou dans `figala.toml`, auquel cas elle est créée au prochain déploiement :

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Avec MCP : `add_database`, puis `database_status` avec `wait_seconds: 50` jusqu'à ce qu'elle soit `ready`.

## Les variables que reçoit l'application

Lorsqu'une base de données est créée, l'environnement reçoit une variable qui pointe vers elle, s'il n'en a pas encore :
`DATABASE_URL` (Postgres, MariaDB) ou `REDIS_URL` (Valkey). Il s'agit d'une référence, `${{db.DATABASE_URL}}`, la valeur est donc
toujours la valeur actuelle. Les autres clés peuvent être référencées de la même manière :

| Moteur | Clés |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Toutes sont des [secrets](secrets.md) : lister les variables n'affiche pas leurs valeurs, et aucun outil MCP ne les renvoie.
L'adresse se trouve dans le réseau du projet ; la connexion est en TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrations

Placez la commande de migration dans `predeploy`. Elle s'exécute une fois avant que la nouvelle version ne reçoive du trafic ; si elle échoue, l'ancienne
version continue de fonctionner.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Sauvegardes et restauration

| Moteur | Sauvegarde | Restauration |
|---|---|---|
| Postgres | continue (le journal WAL, « write-ahead log », toutes les 60 secondes) et une sauvegarde de base quotidienne, dans un stockage de fichiers situé dans l'UE ; avec l'offre gratuite, une sauvegarde quotidienne conservée 3 jours | à n'importe quelle seconde dans la fenêtre de l'offre (Pro 14 jours, Business 30) ; avec l'offre gratuite, à la dernière sauvegarde quotidienne |
| MariaDB | un dump quotidien | au dernier dump (au plus un jour de données perdu) |
| Valkey | un instantané toutes les heures | au dernier instantané (au plus une heure) |

Une restauration n'écrase jamais la base de données en cours d'exécution. Elle en crée une nouvelle à côté ; vous la vérifiez, puis vous effectuez la permutation :

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

Les bases de données des préversions (previews) ne sont pas sauvegardées.

## Se connecter depuis votre ordinateur

Vous n'avez pas besoin d'un accès public pour atteindre la base de données : la CLI ouvre un tunnel (un WebSocket vers la plateforme) sur un port
local.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Requêtes

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

Une requête est en lecture seule, sauf si vous passez `--write` (administrateur, demande d'abord confirmation). Elle renvoie 200 lignes par défaut, au maximum 5000
(`--limit`), et s'arrête après 15 secondes. Avec MCP, il s'agit de `query_database`, toujours en lecture seule. Postgres uniquement.

## Postgres uniquement

- **Extensions** (`extensions` dans `figala.toml`, ou `--extension`) : `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  sélectionne l'image PostGIS, ce choix se fait donc à la création de la base de données.
- **Pooler de connexions :** `figala db pool on` place PgBouncer (mode transaction) devant la base de données ; `DATABASE_URL` pointe alors vers
  lui, `DATABASE_URL_DIRECT` toujours vers la base de données. Exécutez ensuite `figala redeploy`.
- **Accès public :** `figala db public on --allow 203.0.113.0/24` ouvre `<db>--<project>.db.figala.app` aux
  adresses que vous indiquez. Connectez-vous avec une vérification complète du certificat : `figala db ca` enregistre la CA de la base de données
  (`sslmode=verify-full`).
