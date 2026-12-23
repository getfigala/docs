---
description: "Déplacer une application vers Figala depuis Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt ou Val Town : le rapport de compatibilité avec le remplacement pour chaque constat, les variables, la base de données Postgres avec une vérification du nombre de lignes, l'adresse figala.app et le basculement du domaine."
nav: Migrer depuis une autre plateforme
updated: 2026-12-23
source: migrate.md
source_hash: 1c3519169a3d260d
translation: machine
---
# Migrer depuis une autre plateforme

Une migration comporte six étapes. L'ancienne plateforme continue de servir vos utilisateurs jusqu'à la dernière :

1. Choisissez la plateforme source et le dépôt.
2. Lisez le **rapport de compatibilité** : ce qui, dans le code, est lié à l'ancienne plateforme, avec le remplacement sur Figala.
3. Collez les variables.
4. Copiez la base de données Postgres. Figala compare le nombre de lignes de chaque table.
5. Vérifiez l'application à son adresse Figala.
6. Basculez le domaine, uniquement après votre approbation.

Dans le tableau de bord, il s'agit de la page **Migration** de votre organisation (Commencer → En migrant). Tout ce qui
suit fonctionne aussi avec l'[API](/docs/api), de sorte qu'un agent peut faire la même chose.

## Le rapport de compatibilité

Figala lit le dépôt et liste ce qui ne fonctionnera pas de la même façon en dehors de l'ancienne plateforme. Chaque constat
indique le motif, les fichiers et le remplacement :

| Constat | Remplacement sur Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Le paquet `pg` avec `DATABASE_URL`, une base de données Valkey avec `REDIS_URL`, le stockage de fichiers avec n'importe quel client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Ils ne mesurent que sur Vercel : supprimez-les, ou déployez le modèle Umami |
| `export const runtime = 'edge'` | Supprimez la ligne : Figala exécute Node, la route fonctionne de la même façon |
| Redirections, réécritures et en-têtes de `vercel.json` | Ceux du framework lui-même (Next.js : `redirects()`, `rewrites()`, `headers()`) |
| Tâches cron de `vercel.json` | Un service cron dans `figala.toml` |
| Fonctions `api/` (Vercel, sans Next.js), `netlify/functions/` | Des routes de l'application, ou un service séparé |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml` ; le formulaire traité par l'application, le message envoyé avec l'[e-mail applicatif](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Des services et des bases de données dans [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Converti pour vous en `figala.toml` : [Déployer à partir d'un fichier Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` et les autres variables de la plateforme | Votre propre variable, ou l'adresse du service |

Lancez un rapport à partir d'un dépôt de l'installation GitHub de votre organisation (Figala ne fait que le lire) :

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Ou envoyez les fichiers eux-mêmes (`files` : chemin → contenu, au plus 300 fichiers et 2 Mo), par exemple depuis un dossier
local qui n'est pas sur GitHub. Vous pouvez relire le rapport à tout moment avec `GET /v1/imports/{id}/report` ; les constats se trouvent dans
`findings`, chacun avec `id`, `rule`, `severity` (`warning` ou `info`), `pattern`, `files` et `replacement` (en anglais ;
le tableau de bord l'affiche dans votre langue).

## Variables

Collez le `.env` de l'ancienne plateforme sur un service avec `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Chaque valeur est stockée comme secret. Les variables propres à l'ancienne
plateforme sont ignorées : `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` et
`FIGALA_*`. La réponse liste les clés, jamais les valeurs. Le prochain déploiement démarre avec elles.

## Base de données

Figala copie une base de données Postgres dans une base de données Postgres du projet avec `pg_dump` et `pg_restore` :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- La cible doit être prête. Ses tables portant les mêmes noms sont remplacées ; copiez donc dans une base de données neuve.
- Le schéma, les données, les séquences, les index, les vues et les contraintes sont transférés. Les propriétaires et les droits ne le sont pas :
  tout appartient à l'utilisateur propre à la base de données.
- Si la source utilise des extensions, activez-les d'abord dans la cible ([Bases de données](/docs/databases)).
- L'ancienne base de données doit accepter les connexions depuis Internet avec un mot de passe (la plupart des fournisseurs ont une chaîne
  de connexion pour cela).
- L'importation s'exécute en arrière-plan. `GET /v1/imports/{id}` affiche `database.status` : `queued`, `running`, puis `done`
  avec le nombre de tables et de lignes des deux côtés, ou `failed` avec l'erreur. Une table dont le nombre de lignes diffère est
  listée, et l'importation est considérée comme ayant échoué.
- La chaîne de connexion est stockée chiffrée et supprimée à la fin de l'importation.

MariaDB, Valkey et les autres bases de données ne sont pas copiées de cette façon : exportez depuis l'ancien fournisseur et importez avec les
outils propres à la base de données.

## L'adresse figala.app d'abord, le domaine ensuite

L'application fonctionne à son adresse Figala (`<service>--<project>.figala.app`) pendant que l'ancienne plateforme continue de servir le domaine.
Lorsque tout y fonctionne, ajoutez le domaine au service et modifiez les enregistrements comme le décrit
[Domaines personnalisés](/docs/domains). Tant que vous ne le faites pas, rien ne bouge.

## Depuis Val Town

Val Town cesse d'exécuter les vals le 10 janvier 2027 ; le code est en lecture seule depuis le 10 décembre 2026
([annonce](https://blog.val.town/winding-down), 10 novembre 2026). Un val se déplace vers Figala sous la forme d'une petite application Deno ou Node.
Le gestionnaire reste tel quel ; seule la ligne qui le sert est nouvelle.

**1. Récupérer le code.** Clonez chaque val avec la CLI `vt` de Val Town (`deno install -grAf jsr:@valtown/vt`, puis `vt clone <val>`),
ou utilisez sa synchronisation GitHub. Les importations depuis `https://esm.town/v/…` se chargent depuis Val Town et cesseront de fonctionner avec lui : copiez ces fichiers
dans le projet.

**2. Servir le gestionnaire HTTP.** Le fichier HTTP d'un val exporte une fonction de `Request` vers `Response` (une application Hono exporte
`app.fetch`). Ajoutez `main.ts` à côté, ainsi qu'un `deno.json` avec une tâche de démarrage :

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Les importations `npm:` et `jsr:` fonctionnent comme sur Val Town. Déployez le dossier avec `figala deploy` (ou le téléversement du tableau de bord) ; le
build reconnaît le `deno.json`. Val Town recommande lui-même Node à long terme, car l'hébergement propre à Deno est également en cours
d'arrêt : le même gestionnaire fonctionne sur Node avec `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Ce qui remplace la bibliothèque standard de Val Town :**

| Sur Val Town | Sur Figala |
|---|---|
| `std/sqlite` (libSQL) | une [base de données Postgres](/docs/databases), avec le schéma réécrit pour Postgres (un dump SQLite ne se charge pas tel quel dans Postgres) ; ou le paquet `@libsql/client` avec un fichier SQLite sur un [volume](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | le [stockage de fichiers](/docs/storage) avec n'importe quel client S3 |
| `std/email` (envoi) | l'[e-mail applicatif](/docs/email) via SMTP ; la réception d'e-mails à une adresse (`@valtown.email`) n'a pas d'équivalent sur Figala |
| Vals cron | un service `cron` dans [`figala.toml`](/docs/figala-toml) : la planification est en UTC, comme sur Val Town ; appelez le gestionnaire depuis la commande et conservez vous-même `lastRunAt` si le val l'utilisait |
| Variables d'environnement | les [variables](/docs/variables) (`figala env set KEY=value`) ; `Deno.env.get` les lit |

**4. L'adresse.** Une adresse `*.val.run` ne peut plus être redirigée ailleurs (les redirections de Val Town pouvaient être définies jusqu'au
10 décembre 2026). Les webhooks et les liens qui l'utilisent ont besoin de la nouvelle adresse ; un domaine personnalisé se déplace comme le décrit
[Domaines personnalisés](/docs/domains). Avec l'offre gratuite, l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante.

## Crédit de migration

Téléversez la dernière facture de l'ancien fournisseur (PDF, au plus 5 Mo) avec `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rôle propriétaire ou facturation). Après l'approbation d'un administrateur Figala, vous recevez deux mois de frais sous forme de
crédit : avec une offre mensuelle, 100 % de réduction pendant deux mois ; avec une offre annuelle, deux mois de frais sur le solde. Ce crédit est accordé une seule fois par
organisation.

## Avec un agent

Donnez à votre agent le rapport et cette page, par exemple : « Lisez figala.dev/docs/migrate et effectuez dans ce dépôt les modifications du rapport de
compatibilité Figala ; le rapport est `GET /v1/imports/<id>/report`. » Le tableau de bord propose cette phrase
prête à copier. Le basculement du domaine reste entre vos mains.
