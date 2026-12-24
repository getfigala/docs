---
description: Migrer un site ou une application de Netlify vers Figala : netlify.toml, Netlify Functions et Forms, variables d'environnement, fonctions planifiées, base de données, domaine, et ce qui est différent.
nav: Depuis Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Migrer depuis Netlify

Un site statique passe sur Figala avec deux lignes de configuration. Une application avec une partie serveur s'exécute comme un seul serveur de longue durée au lieu de
fonctions. Les fonctions, les formulaires et les fonctions planifiées demandent une petite modification du code.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape, vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Netlify a été lu dans la documentation de Netlify le 24 décembre 2026 ([sources](#sources)).

## 1. Vérifier le code

Lancez un [rapport de compatibilité](../migrate.md#the-compatibility-report) : il lit le dépôt et liste chacun de ces éléments avec les fichiers concernés.

| Sur Netlify | Sur Figala |
|---|---|
| `[build] command` | `build`, seulement si la commande détectée n'est pas la bonne |
| `[build] publish` d'un site statique | un service avec `type = "static"` ; le dossier de sortie du build est reconnu |
| `[build] base` | `root` |
| `netlify/functions/` | des routes de l'application (route handlers Next.js, Express, Hono), ou un service séparé |
| `schedule` d'une fonction | un service avec `type = "cron"`, `schedule` (UTC des deux côtés) et une `command` ; la limite de 30 secondes disparaît |
| `netlify/edge-functions/` | un middleware ou des routes sur Node |
| `[[redirects]]`, `[[headers]]` | ceux du framework |
| Netlify Forms (`data-netlify="true"`) | une route qui reçoit le formulaire et l'envoie par [e-mail applicatif](../email.md) |
| Netlify Blobs | [stockage de fichiers](../storage.md) avec n'importe quel client S3 |
| `URL`, `DEPLOY_PRIME_URL` | une variable que vous définissez vous-même |

`figala.toml` pour un site statique :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Pour une application avec un serveur et une tâche planifiée :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ensuite, `npx figala deploy`. Retirez l'adaptateur Netlify du framework (`@netlify/plugin-nextjs`, `@astrojs/netlify` et similaires) et utilisez son adaptateur
Node ; les [guides des frameworks](../frameworks/README.md) le montrent.

## 2. Transférer les variables

```bash
netlify env:list --plain --context production > .env
```

Netlify ne restitue pas la valeur d'une variable marquée comme secrète : récupérez ces valeurs à leur source d'origine, ou créez-en de nouvelles. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée comme secret ; avec un agent, c'est `set_env`. Sans `--context production`, Netlify écrit les valeurs du développement local. Supprimez le fichier `.env` quand vous avez terminé.

## 3. Copier la base de données Postgres

Si vos données sont chez un autre fournisseur (Neon, Supabase), vous pouvez les y laisser et ne transférer que la variable. Pour une Netlify Database, cette commande affiche la
chaîne de connexion avec le mot de passe :

```bash
netlify database status --branch production --show-credentials
```

La documentation de Netlify ne précise pas si cette adresse répond depuis l'extérieur de Netlify. Essayez-la d'abord avec `psql`. Si elle répond :

Figala copie la base de données pour vous et compare le nombre de lignes de chaque table des deux côtés. Dans le panneau, il s'agit de la page
**Migration** ; avec l'API :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` est celui du rapport de compatibilité ([comment en lancer un](../migrate.md#the-compatibility-report)). La chaîne de connexion est
stockée chiffrée et supprimée à la fin de la copie.

La copie est un instantané : les lignes écrites dans l'ancienne base de données après celle-ci ne sont pas reprises. Mettez l'ancienne application en lecture seule ou en mode maintenance
pour la copie finale, ou copiez une fois pour tester puis de nouveau juste avant la bascule, dans une base de données neuve. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), listez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

## 4. Vérifier, puis basculer le domaine

L'application s'exécute d'abord sur `<project>.figala.app`. Quand tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant que le trafic ne soit déplacé ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, remplacez le `CNAME` vers `….netlify.app` par celui que Figala affiche ; pour un domaine racine, supprimez l'enregistrement `A` `75.2.60.5`
et suivez [le domaine racine (apex)](../domains.md#the-apex-domain-examplecom). Si les serveurs de noms sont ceux de Netlify, déplacez d'abord la zone vers un fournisseur DNS : Figala
ne gère pas de zones DNS.

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui est différent

- **Un serveur, pas des fonctions :** les WebSockets fonctionnent, la mémoire est conservée entre les requêtes, et une requête n'est pas coupée à la limite de temps d'une fonction ; le
  premier octet doit arriver dans les 125 secondes.
- **Un prix fixe, sans crédits.** Netlify compte la bande passante, le calcul et les requêtes en crédits. Sur Figala, Pro coûte 12 € par mois hors TVA par projet, avec
  la base de données, 2 500 e-mails et 500 GB de trafic inclus, et sans frais de dépassement ([tarifs](https://figala.dev/pricing.md)).
- **Si vous n'avez qu'un site statique**, l'offre gratuite de Netlify peut suffire à vos besoins : elle s'arrête à 300 crédits par mois et sert depuis un réseau mondial.
  Figala sert les fichiers statiques depuis Nuremberg à travers l'edge de Cloudflare.
- **Pas de split testing, pas d'éditeur visuel, pas de service d'identité.**

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migrez cette application de Netlify vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/netlify.md. Écrivez
> figala.toml, déployez, et prévenez-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Lues le 24 décembre 2026 :

- [Configuration par fichier](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Variables d'environnement](https://docs.netlify.com/build/environment-variables/get-started)
- [Valeurs secrètes](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Fonctions planifiées](https://docs.netlify.com/build/functions/scheduled-functions)
- [CLI de Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [DNS externe](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Mise à jour des tarifs, avril 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
