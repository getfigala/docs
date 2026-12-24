---
description: Migrer une application vers Figala depuis Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable ou Bolt : un guide par plateforme, le rapport de compatibilité, les variables, la base de données Postgres avec vérification du nombre de lignes, et la bascule du domaine.
nav: Migrer depuis une autre plateforme
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Migrer depuis une autre plateforme

Une migration comporte six étapes. L'ancienne plateforme continue de servir vos utilisateurs jusqu'à la dernière :

1. Choisissez la plateforme source et le dépôt.
2. Lisez le **rapport de compatibilité** : ce qui, dans le code, est lié à l'ancienne plateforme, avec son remplacement sur Figala.
3. Collez les variables.
4. Copiez la base de données Postgres. Figala compare le nombre de lignes de chaque table.
5. Vérifiez l'application à son adresse Figala.
6. Basculez le domaine, uniquement après votre approbation.

Dans le tableau de bord, il s'agit de la page **Migration** de votre organisation (Démarrer → Par migration). Tout ce qui
suit fonctionne aussi avec l'[API](/docs/api), un agent peut donc faire la même chose.

## Un guide par plateforme

Chaque guide fait correspondre ligne par ligne la configuration de l'ancienne plateforme à `figala.toml`, indique comment en extraire les variables et la base de données,
et énumère ce qui est différent ou absent sur Figala :

| Depuis | Ce qui est migré |
|---|---|
| [Heroku](migrate/heroku.md) | le `Procfile`, les variables de configuration, Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, les variables d'environnement, Render Postgres, les tâches cron, les disques |
| [Railway](migrate/railway.md) | `railway.json` ou `railway.toml`, les variables, Postgres, les volumes, les planifications cron |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, les secrets, Managed Postgres, les volumes, les tâches planifiées |
| [Vercel](migrate/vercel.md) | les fonctions, `vercel.json`, les crons, les variables d'environnement, une base de données du Marketplace |
| [Netlify](migrate/netlify.md) | `netlify.toml`, les fonctions, les formulaires, les fonctions planifiées, les variables d'environnement |
| [Coolify](migrate/coolify.md) | les applications, les ressources Docker Compose, les bases de données, les tâches planifiées |
| [Koyeb](migrate/koyeb.md) | les services, les variables d'environnement, un Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | les applications `Deno.serve`, Deno KV, `Deno.cron`, une base de données Prisma Postgres |
| [Val Town](migrate/val-town.md) | les vals HTTP et cron, `std/sqlite`, `std/blob` |
| Lovable ou Bolt | [Héberger une application Lovable](choose/lovable-app-hosting.md) |
| un fichier Docker Compose sur n'importe quel serveur | [Déployer à partir d'un fichier Docker Compose](/docs/docker-compose) |

Depuis une plateforme qui ne figure pas dans la liste, les trois mêmes commandes fonctionnent : `npx figala deploy` dans le dossier, `figala env push .env` pour les
variables, et `figala db shell -- -f dump.sql` pour un dump Postgres.

## Le rapport de compatibilité

Figala lit le dépôt et énumère ce qui ne fonctionnera pas de la même façon en dehors de l'ancienne plateforme. Chaque constat comporte le
motif, les fichiers et le remplacement :

| Constat | Remplacement sur Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Le paquet `pg` avec `DATABASE_URL`, une base de données Valkey avec `REDIS_URL`, le stockage de fichiers avec n'importe quel client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Ils ne mesurent que sur Vercel : supprimez-les, ou déployez le modèle Umami |
| `export const runtime = 'edge'` | Supprimez la ligne : Figala exécute Node, la route fonctionne de la même façon |
| Redirections, réécritures et en-têtes de `vercel.json` | Ceux du framework (Next.js : `redirects()`, `rewrites()`, `headers()`) |
| Crons de `vercel.json` | Un service cron dans `figala.toml` |
| Fonctions `api/` (Vercel, sans Next.js), `netlify/functions/` | Des routes de l'application, ou un service séparé |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml` ; le formulaire traité par l'application, le message envoyé avec l'[e-mail applicatif](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Des services et des bases de données dans [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Converti pour vous en `figala.toml` : [Déployer à partir d'un fichier Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` et autres variables de la plateforme | Votre propre variable, ou l'adresse du service |

Lancez un rapport à partir d'un dépôt de l'installation GitHub de votre organisation (Figala ne fait que le lire) :

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Ou envoyez les fichiers eux-mêmes (`files` : chemin → contenu, au maximum 300 fichiers et 2 MB), par exemple depuis un dossier local
qui n'est pas sur GitHub. Vous pouvez relire le rapport à tout moment avec `GET /v1/imports/{id}/report` ; les constats se trouvent dans
`findings`, chacun avec `id`, `rule`, `severity` (`warning` ou `info`), `pattern`, `files` et `replacement` (en anglais ;
le tableau de bord l'affiche dans votre langue).

## Variables

Collez le `.env` de l'ancienne plateforme sur un service avec `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Chaque valeur est stockée comme secret. Les variables propres à l'ancienne plateforme
sont ignorées : `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` et
`FIGALA_*`. La réponse énumère les clés, jamais les valeurs. Le prochain déploiement démarre avec elles.

## Base de données

Figala copie une base de données Postgres dans une base de données Postgres du projet avec `pg_dump` et `pg_restore` :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- La cible doit être prête. Ses tables portant les mêmes noms sont remplacées, copiez donc dans une base de données neuve.
- Le schéma, les données, les séquences, les index, les vues et les contraintes sont repris. Les propriétaires et les droits ne le sont pas :
  tout appartient à l'utilisateur propre de la base de données.
- Si la source utilise des extensions, activez-les d'abord dans la cible ([Bases de données](/docs/databases)).
- L'ancienne base de données doit accepter les connexions depuis Internet avec un mot de passe (la plupart des fournisseurs ont une chaîne de
  connexion pour cela).
- L'import s'exécute en arrière-plan. `GET /v1/imports/{id}` affiche `database.status` : `queued`, `running`, puis `done`
  avec le nombre de tables et de lignes des deux côtés, ou `failed` avec l'erreur. Une table dont le nombre de lignes diffère est
  signalée, et l'import est considéré comme échoué.
- La chaîne de connexion est stockée chiffrée et supprimée à la fin de l'import.

Si l'ancienne base de données n'est pas accessible depuis Internet, créez un dump là où elle est accessible
(`pg_dump --no-owner --no-acl -f dump.sql …`) et chargez-le par un tunnel : `figala db shell -- -f dump.sql`.

MariaDB, Valkey et les autres bases de données ne sont pas copiées de cette façon : exportez depuis l'ancien fournisseur et importez avec les
outils propres à la base de données.

## D'abord l'adresse figala.app, ensuite le domaine

L'application fonctionne à son adresse Figala (`<service>--<project>.figala.app`) pendant que l'ancienne plateforme continue de servir le domaine.
Lorsque tout y fonctionne, ajoutez le domaine au service et modifiez les enregistrements comme
le décrit [Domaines personnalisés](/docs/domains). Tant que vous ne le faites pas, rien ne bouge.

## Plateformes en cours de fermeture

- **Val Town** cesse d'exécuter les vals le 10 janvier 2027. Un val migre vers Figala sous forme de petite application Deno ou Node, et son gestionnaire reste tel quel :
  [Migrer depuis Val Town](migrate/val-town.md).
- **Deno Deploy** ferme en avril 2027. L'application conserve `Deno.serve` ; Deno KV est migré vers Postgres avec un script :
  [Migrer depuis Deno Deploy](migrate/deno-deploy.md).

## Crédit de migration

Téléversez la dernière facture de l'ancien fournisseur (PDF, 5 MB au maximum) avec `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rôle propriétaire ou facturation). Après l'approbation d'un administrateur Figala, vous recevez deux mois de frais sous forme de
crédit : avec une offre mensuelle, 100 % de remise pendant deux mois ; avec une offre annuelle, deux mois de frais sur le solde. Ce crédit est accordé une seule fois par
organisation.

## Avec un agent

Donnez à votre agent le rapport et cette page, par exemple : « Lis figala.dev/docs/migrate et effectue dans ce dépôt les modifications du rapport de
compatibilité Figala ; le rapport est `GET /v1/imports/<id>/report`. » Le tableau de bord propose cette phrase
prête à copier. La bascule du domaine reste entre vos mains.
