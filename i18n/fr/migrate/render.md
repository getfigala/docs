---
description: Migrer une application Render vers Figala : render.yaml en figala.toml, variables d'environnement, Render Postgres avec vérification du nombre de lignes, tâches cron, disques, domaine, et ce qui diffère.
nav: Depuis Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Migrer depuis Render

Render et Figala décrivent une application de la même façon : des services web, des workers, des tâches cron et une base de données Postgres, avec une commande de build, une
commande de démarrage et une commande de pré-déploiement. La majeure partie de `render.yaml` se transpose ligne par ligne.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape : vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Render a été lu dans la documentation de Render le 24 décembre 2026 ([sources](#sources)).

## 1. Transformer render.yaml en figala.toml

| Dans `render.yaml` | Dans `figala.toml` |
|---|---|
| `type: web` | un service avec `primary = true` |
| `type: worker` | `type = "worker"` (offre Pro et supérieures) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) et `command` |
| `type: pserv` (service privé) | `type = "worker"` avec un `port` : les autres services y accèdent, pas Internet |
| site statique | `type = "static"` |
| `buildCommand` | `build`, uniquement si la commande détectée ne convient pas |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` avec `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` avec `engine = "postgres"` |
| `fromDatabase` | la référence `${{db.DATABASE_URL}}` |
| `envVars` avec `sync: false` | `figala env set KEY=value` |
| `autoscaling` | non disponible : `replicas` est un nombre fixe, de 0 à 10 |

Un exemple complet :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ensuite, exécutez `npx figala deploy`. Render attend le port 10000 sauf indication contraire ; Figala définit `PORT` : lisez donc cette variable au lieu d'un numéro
fixe, et écoutez sur `0.0.0.0`.

## 2. Transférer les variables

La documentation de Render décrit l'importation d'un fichier `.env`, mais aucune exportation : copiez les valeurs depuis la page **Environment** du service dans un
fichier `.env`. N'y mettez pas l'adresse de la base de données : sur Figala, elle provient de la base de données propre au projet. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée comme un secret ; avec un agent, c'est `set_env`. Le code qui lit `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` ou `RENDER_GIT_COMMIT` a besoin d'une valeur que vous définissez vous-même. Supprimez le fichier `.env` lorsque vous avez terminé.

## 3. Copier la base de données Postgres

L'**URL externe** se trouve sur la page Info de la base de données. Render accepte par défaut les connexions extérieures et les refuse sans SSL : conservez donc
`sslmode=require` à la fin ; si vous avez restreint les adresses, autorisez la copie pendant sa durée.

Figala copie la base de données pour vous et compare le nombre de lignes de chaque table des deux côtés. Dans le panneau, il s'agit de la page
**Migration** ; avec l'API :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` est celui du rapport de compatibilité ([comment en lancer un](../migrate.md#the-compatibility-report)). La chaîne de connexion est
stockée chiffrée et supprimée à la fin de la copie.

À la main :

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` exécute le `psql` de votre ordinateur sur la base de données Figala à travers un tunnel ; rien n'a besoin d'être ouvert sur
Internet.

La copie est un instantané : les lignes écrites dans l'ancienne base de données après la copie ne sont pas transférées. Mettez l'ancienne application en lecture seule ou en mode maintenance
pour la copie finale, ou copiez une première fois pour tester, puis de nouveau juste avant la bascule, dans une base de données neuve. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), déclarez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

Une base de données Render Postgres gratuite expire 30 jours après sa création : copiez-la avant cette échéance. La base de données gratuite de Figala n'a pas de
date d'expiration de ce type.

## 4. Vérifier, puis basculer le domaine

L'application s'exécute d'abord sur `<project>.figala.app`. Lorsque tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant le déplacement du trafic ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, remplacez le `CNAME` vers `….onrender.com` par celui que Figala affiche. Pour un domaine racine, supprimez l'enregistrement `A`
`216.24.57.1` et suivez [le domaine racine (apex)](../domains.md#the-apex-domain-examplecom).

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui diffère

- **Le prix est par projet, et non par service.** L'offre Pro coûte 12 € par mois hors TVA pour un maximum de 3 services dans 1 GB de mémoire, base de
  données comprise. Sur Render, les instances, la base de données et le trafic au-delà du quota de l'offre sont des postes distincts.
  [Figala et Render comparés](https://figala.dev/compare/render) chiffre trois charges de travail ligne par ligne, y compris là où Render est moins cher.
- **Le trafic n'est pas facturé.** L'espace de travail Hobby de Render inclut 5 GB, et le trafic supplémentaire coûte 0.15 $ par GB.
- **L'offre gratuite** exécute un service web, une tâche cron et une base de données Postgres sans carte bancaire ; l'application se met en veille après 15 minutes
  sans requête, comme un service web Render gratuit.
- **Pas d'autoscaling**, et **une seule région** : Nuremberg, en Allemagne. Render a aussi des régions aux États-Unis et en Asie.
- **L'e-mail** fait partie de la plateforme : [e-mail applicatif](../email.md) via SMTP, sur des ports ouverts.

## Deux mois de crédit

Avec votre dernière facture Render, vous obtenez deux mois de frais Figala sous forme de crédit, une fois par organisation : [comment
l'envoyer](../migrate.md#migration-credit).

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migrez cette application de Render vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/render.md. Écrivez
> figala.toml, déployez, et prévenez-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Consultées le 24 décembre 2026 :

- [Spécification Blueprint](https://render.com/docs/blueprint-spec)
- [Variables d'environnement](https://render.com/docs/configure-environment-variables)
- [Se connecter à Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Sauvegardes Render Postgres](https://render.com/docs/postgresql-backups)
- [Services web : le port](https://render.com/docs/web-services)
- [Instances gratuites](https://render.com/docs/free)
- [Domaines personnalisés](https://render.com/docs/custom-domains)
- [Nouvelles offres d'espace de travail](https://render.com/blog/better-pricing-for-fast-growing-teams)
