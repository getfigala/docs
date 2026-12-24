---
description: Migrer une application Fly.io vers Figala : fly.toml converti en figala.toml, secrets, Managed Postgres via fly mpg proxy, volumes, tâches planifiées, domaine, et ce qui diffère.
nav: Depuis Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Migrer depuis Fly.io

Une application Fly.io se compose généralement d'un Dockerfile et d'un `fly.toml`. Figala construit le même Dockerfile ; `fly.toml` devient `figala.toml`, et la
base de données est transférée via le proxy de Fly.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape : vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Fly.io a été lu dans la documentation de Fly.io le 24 décembre 2026 ([sources](#sources)).

## 1. Convertir fly.toml en figala.toml

Si le fichier n'est pas dans le dépôt, `fly config save -a <app>` l'écrit.

| Dans `fly.toml` | Dans `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile` ; un fichier nommé `Dockerfile` à la racine est trouvé sans cette clé |
| `[http_service] internal_port` | `port`, ou omettez-le et écoutez sur `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | un service pour chacun : le processus web avec `primary = true`, les autres avec `type = "worker"` (offre Pro et supérieures) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, Machines planifiées | un service avec `type = "cron"`, `schedule` (UTC) et `command` |
| Managed Postgres | `[databases.db]` avec `engine = "postgres"` |
| `<app>.internal` | le nom du service comme nom d'hôte, à l'intérieur du projet |
| `primary_region`, `fly scale count` dans plusieurs régions | non disponible : une seule région, `replicas` pour davantage d'instances |

Un exemple complet :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ensuite, `npx figala deploy`.

## 2. Transférer les variables

Fly affiche le nom d'un secret, jamais sa valeur. Votre application en cours d'exécution les a dans son environnement :

```bash
fly ssh console -a <app> -C printenv > .env
```

Ne gardez dans le fichier que vos propres variables : supprimez `FLY_*`, `PATH`, `HOME` et les variables similaires, ainsi que `DATABASE_URL`, qui provient de la
base de données propre au projet sur Figala. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée comme secret ; avec un agent, c'est `set_env`. Le code qui lit `FLY_REGION`, `FLY_APP_NAME` ou `PRIMARY_REGION` a besoin d'une valeur que vous définissez vous-même, ou la ligne peut être supprimée. Supprimez le fichier `.env` lorsque vous avez terminé.

## 3. Copier la base de données Postgres

Managed Postgres de Fly n'est pas accessible depuis Internet : effectuez donc la copie depuis votre propre ordinateur. Dans un terminal :

```bash
fly mpg proxy <cluster id>
```

Il écoute sur `localhost:16380`. Dans un autre, avec l'utilisateur, le mot de passe et le nom de la base de données du cluster :

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` exécute le `psql` de votre ordinateur sur la base de données Figala à travers un tunnel ; rien n'a besoin d'être ouvert sur
Internet.

Pour l'ancien Fly Postgres non géré, c'est `fly proxy 5432 -a <database app>`.

Comparez ensuite le nombre de lignes de vos tables les plus importantes : `figala db query "select count(*) from users"`.

La copie est un instantané : les lignes écrites dans l'ancienne base de données après celle-ci ne sont pas reprises. Mettez l'ancienne application en mode lecture seule ou maintenance
pour la copie finale, ou copiez une première fois pour tester, puis de nouveau juste avant la bascule, dans une base de données vierge. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), listez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

## 4. Vérifier, puis basculer le domaine

L'application s'exécute d'abord sur `<project>.figala.app`. Lorsque tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant le déplacement du trafic ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, supprimez les enregistrements `A` et `AAAA` de Fly pour ce nom, et définissez le `CNAME` que Figala affiche. Pour le domaine racine, consultez
[le domaine racine (apex)](../domains.md#the-apex-domain-examplecom).

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui diffère

- **Une seule région.** Si votre application s'exécute à proximité d'utilisateurs sur plusieurs continents, c'est la force de Fly, et Figala ne la remplace pas. Figala
  fonctionne à Nuremberg, en Allemagne, derrière l'edge de Cloudflare.
- **Un prix fixe au lieu d'une facturation à l'usage.** Pro coûte 12 € par mois hors TVA par projet, base de données comprise.
  [Figala vs Fly.io](https://figala.dev/compare/fly) chiffre trois charges de travail ligne par ligne, y compris là où Fly.io est moins cher.
- **Pas de machine virtuelle :** les applications s'exécutent sous forme de conteneurs sous gVisor. Il n'y a pas de `ssh` dans l'application ; les [tâches ponctuelles](../cli.md#figala-job) exécutent une commande
  avec l'image et les variables de la version en ligne.
- **Seuls HTTP, WebSocket et SSE** entrent depuis Internet : un service TCP ou UDP brut ne peut pas être migré.
- **La base de données** dispose de la restauration à un instant précis avec l'offre Pro : n'importe quelle seconde des 14 derniers jours.

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migrez cette application de Fly.io vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/fly-io.md. Écrivez
> figala.toml, déployez, et prévenez-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Consultées le 24 décembre 2026 :

- [Référence de fly.toml](https://docs.fly.io/reference/configuration)
- [Secrets](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres : créer et se connecter](https://docs.fly.io/postgres/create-and-connect)
- [Planification des tâches](https://docs.fly.io/blueprints/task-scheduling)
- [Domaines personnalisés](https://docs.fly.io/networking/custom-domain)
