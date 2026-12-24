---
description: Déplacer une application Next.js ou autre de Vercel vers Figala : ce qui change dans le code, les variables d'environnement, la base de données Postgres, les tâches cron, le domaine, et ce qui est différent sur un serveur qui fonctionne en continu.
nav: Depuis Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Migrer depuis Vercel

Sur Vercel, vos routes s'exécutent sous forme de fonctions ; sur Figala, l'application est un seul serveur Node qui fonctionne en continu. La plupart des applications Next.js se déplacent sans modification du code. Ce qui
demande du travail, c'est ce qui a été construit sur les services propres à Vercel.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape, vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Vercel a été lu dans la documentation de Vercel le 24 décembre 2026 ([sources](#sources)).

## 1. Vérifier le code

Lancez un [rapport de compatibilité](../migrate.md#the-compatibility-report) : il lit le dépôt et liste chacun de ces éléments avec les fichiers concernés.

| Sur Vercel | Sur Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | le serveur propre au framework ; voir les [guides des frameworks](../frameworks/README.md) |
| `export const runtime = "edge"` | supprimez la ligne : la route s'exécute sur Node |
| fonctions `api/` sans framework | routes d'un petit serveur (Express, Hono) |
| `crons` dans `vercel.json` | un service avec `type = "cron"`, `schedule` (UTC des deux côtés) et une `command` ; Vercel appelle un chemin, Figala exécute une commande |
| `redirects`, `rewrites`, `headers` dans `vercel.json` | ceux du framework (`next.config`) |
| `maxDuration` | inutile : le premier octet doit arriver dans les 125 secondes, une tâche peut s'exécuter pendant une heure |
| `@vercel/postgres` | le paquet `pg` avec `DATABASE_URL` |
| `@vercel/kv` | Valkey avec `REDIS_URL` |
| `@vercel/blob` | le [stockage de fichiers](../storage.md) avec n'importe quel client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | supprimez-les, ou déployez le modèle Umami |
| `VERCEL_URL`, `VERCEL_ENV` | une variable que vous définissez vous-même |
| déploiements de préversion (preview) | [préversions (previews)](../previews.md) par pull request, à partir de l'offre Pro |

`figala.toml` pour une application Next.js avec une tâche quotidienne :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ensuite, `npx figala deploy`. Le [guide Next.js](../frameworks/nextjs.md) donne les détails : images, mise en cache, sortie standalone.

## 2. Déplacer les variables

```bash
vercel env pull .env --environment=production
```

Vercel ne restitue pas la valeur d'un **Secret** : le fichier contient une valeur de substitution à cet endroit. Récupérez ces valeurs là d'où elles proviennent (Stripe, votre
fournisseur d'e-mail), ou créez-en de nouvelles, ce qui est une bonne occasion de les renouveler. Supprimez aussi `DATABASE_URL` ou `POSTGRES_URL` si la base de données est déplacée. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée en tant que secret ; avec un agent, il s'agit de `set_env`. Les valeurs `NEXT_PUBLIC_*` sont intégrées au code du navigateur : elles nécessitent un build, et `figala deploy` en effectue un. Supprimez le fichier `.env` lorsque vous avez terminé.

## 3. Copier la base de données Postgres

Vercel n'a plus de Postgres propre depuis décembre 2024 : votre base de données se trouve chez Neon, Supabase ou un autre fournisseur de la Marketplace. Vous pouvez la laisser
là-bas et déplacer uniquement la variable. Si vous la voulez à côté de l'application, utilisez l'adresse **directe** du fournisseur, et non celle qui passe par un pool de connexions :

Figala copie la base de données pour vous et compare le nombre de lignes de chaque table des deux côtés. Dans le panneau, il s'agit de la
page **Migration** ; avec l'API :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` est celui du rapport de compatibilité ([comment en lancer un](../migrate.md#the-compatibility-report)). La chaîne de connexion est
stockée chiffrée et supprimée à la fin de la copie.

La copie est un instantané : les lignes écrites dans l'ancienne base de données après la copie ne sont pas transférées. Mettez l'ancienne application en mode lecture seule ou maintenance
pour la copie finale, ou copiez une première fois pour tester, puis de nouveau juste avant la bascule, dans une base de données vierge. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), déclarez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

## 4. Vérifier, puis basculer le domaine

L'application fonctionne d'abord sur `<project>.figala.app`. Lorsque tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant le déplacement du trafic ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, remplacez le `CNAME` de Vercel, ou son enregistrement `A` pour un domaine racine, par ce que Figala affiche. Si les serveurs de noms du domaine sont
ceux de Vercel, déplacez d'abord la zone chez un fournisseur DNS : Figala n'héberge pas de zones DNS.

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui est différent

- **Un serveur, pas des fonctions.** La mémoire est conservée entre les requêtes, les WebSockets fonctionnent, et il n'y a pas de démarrage à froid avec une offre payante. Un processus qui
  a une fuite de mémoire se remarque aussi : lorsqu'il atteint la limite, il redémarre.
- **Pas de réseau edge pour votre code.** Les requêtes arrivent par l'edge de Cloudflare ; le code s'exécute à un seul endroit, Nuremberg, en Allemagne.
- **Un prix fixe par projet, pas par utilisateur.** L'offre Pro coûte 12 € par mois hors TVA, base de données comprise.
  [Figala vs Vercel](https://figala.dev/compare/vercel) chiffre trois charges de travail ligne par ligne, y compris là où Vercel est moins cher.
- **L'offre gratuite autorise l'usage commercial.** L'offre Hobby de Vercel est destinée à un usage personnel et non commercial.

## Deux mois de crédit

Avec votre dernière facture Vercel, vous obtenez deux mois de frais Figala sous forme de crédit, une fois par organisation : [comment
l'envoyer](../migrate.md#migration-credit).

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Déplace cette application de Vercel vers Figala. Lis d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/vercel.md. Écris
> figala.toml, déploie, et préviens-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Consultées le 24 décembre 2026 :

- [vercel env](https://vercel.com/docs/cli/env)
- [Variables d'environnement sensibles](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres sur Vercel](https://vercel.com/docs/postgres)
- [Tâches cron](https://vercel.com/docs/cron-jobs)
- [Durée des fonctions](https://vercel.com/docs/functions/configuring-functions/duration)
- [Variables d'environnement système](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Ajouter un domaine](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Conditions d'utilisation : l'offre Hobby](https://vercel.com/legal/terms)
