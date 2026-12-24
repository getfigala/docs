---
description: Migrer une application Heroku vers Figala étape par étape : le Procfile en figala.toml, les variables de configuration, Heroku Postgres avec une vérification du nombre de lignes, les tâches Scheduler, le domaine et ce qui est différent.
nav: Depuis Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Migrer depuis Heroku

Une application Heroku passe sur Figala telle quelle : le même code, démarré avec les mêmes commandes. Le `Procfile` devient `figala.toml`, les
variables de configuration sont transférées avec deux commandes et Figala copie la base de données Postgres.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape, vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Heroku a été lu dans la documentation de Heroku le 24 décembre 2026 ([sources](#sources)).

## 1. Transformer le Procfile en figala.toml

| Sur Heroku | Sur Figala |
|---|---|
| `web:` dans le `Procfile` | un service avec `primary = true` et `start` |
| `worker:` et les autres types de processus | un service avec `type = "worker"` (à partir de l'offre Pro) |
| `release:` | `predeploy` sur le service web : la commande s'exécute une fois avant la bascule et, si elle échoue, l'ancienne version reste en place |
| Heroku Scheduler | un service avec `type = "cron"`, `schedule` (UTC) et `command` |
| Heroku Postgres | `[databases.db]` avec `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"` si c'est la seule base de données, ou un conteneur Valkey à côté de Postgres |
| Buildpacks | détectés par [Railpack](https://railpack.com) à partir du lockfile, ou votre `Dockerfile` |
| `heroku-postbuild` dans `package.json` | déplacez la commande dans le script `build` |
| Taille du dyno | `size` du service ; la mémoire de l'offre est partagée par les services du projet |

Ce `Procfile` :

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

devient ce `figala.toml` à la racine du dépôt :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ensuite, `npx figala deploy`. Comme sur Heroku, l'application écoute sur `PORT` ; liez-la à `0.0.0.0`.

## 2. Transférer les variables

```bash
heroku config -a <app> -s > .env
```

Supprimez du fichier `DATABASE_URL`, `REDIS_URL` et les adresses des autres add-ons : sur Figala, elles proviennent des propres
ressources du projet. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée comme secret ; avec un agent, c'est `set_env`. Le code qui lit `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` ou `DYNO` a besoin d'une valeur que vous définissez vous-même. Supprimez le fichier `.env` lorsque vous avez terminé.

## 3. Copier la base de données Postgres

Heroku Postgres accepte les connexions depuis l'extérieur avec SSL, sauf dans les Private Spaces et sur les offres Shield. Obtenez l'adresse :

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala copie la base de données pour vous et compare le nombre de lignes de chaque table des deux côtés. Dans le panneau, c'est la page
**Migration** ; avec l'API :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` est celui du rapport de compatibilité ([comment en lancer un](../migrate.md#the-compatibility-report)). La chaîne de connexion est
stockée chiffrée et supprimée à la fin de la copie.

À la main, ou depuis un Private Space :

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` exécute le `psql` de votre ordinateur sur la base de données Figala à travers un tunnel ; rien ne doit être ouvert sur
internet.

La copie est un instantané : les lignes écrites dans l'ancienne base de données après celle-ci ne sont pas transférées. Mettez l'ancienne application en lecture seule ou en mode maintenance
pour la copie finale, ou copiez une première fois pour tester, puis de nouveau juste avant la bascule, dans une base de données vierge. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), listez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

## 4. Vérifier, puis basculer le domaine

L'application fonctionne d'abord sur `<project>.figala.app`. Lorsque tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant que le trafic ne bascule ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, remplacez le `CNAME` vers `….herokudns.com` par celui que Figala affiche. Heroku a besoin d'un `ALIAS` ou d'un `ANAME` pour un domaine
racine ; ce dont Figala a besoin est indiqué sous [le domaine racine (apex)](../domains.md#the-apex-domain-examplecom).

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui est différent

- **Le prix est fixe par projet.** Pro coûte 12 € par mois hors TVA pour un maximum de 3 services dans 1 Go de mémoire, base de données
  comprise. [Figala vs Heroku](https://figala.dev/compare/heroku) chiffre trois charges de travail ligne par ligne, y compris là où Heroku est moins cher.
- **L'offre gratuite** fait fonctionner un service web, une tâche cron et une base de données Postgres sans carte bancaire ; l'application se met en veille après 15 minutes
  sans requête.
- **Le disque :** le système de fichiers d'un dyno est effacé à chaque redémarrage. Sur Figala, un service peut avoir un `volume` persistant, et il existe
  un [stockage de fichiers](../storage.md) pour les fichiers téléversés.
- **L'e-mail** fait partie de la plateforme : l'[e-mail applicatif](../email.md) remplace un add-on d'e-mail pour les messages transactionnels.
- **Une seule région**, Nuremberg en Allemagne. Sur Heroku, vous choisissez entre les États-Unis et l'Europe.
- **Il n'y a pas de place de marché d'add-ons.** Un service que vous utilisez par l'intermédiaire d'un add-on continue de fonctionner avec sa propre adresse et sa propre clé.
- Heroku a annoncé en 2026 que les nouveaux contrats Enterprise Account ne sont disponibles que dans des cas limités ; pour les clients qui paient par
  carte, aucun changement de prix n'a été annoncé.

## Deux mois de crédit

Avec votre dernière facture Heroku, vous obtenez deux mois de frais Figala sous forme de crédit, une fois par organisation : [comment
l'envoyer](../migrate.md#migration-credit).

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migrez cette application de Heroku vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/heroku.md. Écrivez
> figala.toml, déployez, et prévenez-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Lues le 24 décembre 2026 :

- [Commandes de la CLI Heroku](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Se connecter à Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Importer et exporter des bases de données Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [Le Procfile](https://devcenter.heroku.com/articles/procfile)
- [Phase de release](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dynos : système de fichiers éphémère](https://devcenter.heroku.com/articles/dynos)
- [Noms de domaine personnalisés](https://devcenter.heroku.com/articles/custom-domains)
- [Une mise à jour sur Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
