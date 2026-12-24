---
description: Migrer un projet Railway vers Figala : railway.json ou railway.toml converti en figala.toml, variables, Postgres de Railway avec vérification du nombre de lignes, volumes, cron, domaine, et ce qui diffère.
nav: Depuis Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Migrer depuis Railway

Un projet Railway passe sur Figala service par service : la même commande de démarrage, le même outil de build (les deux utilisent Railpack), une base de données
Postgres et ses variables.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape, vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle
dit de Railway a été lu dans la documentation de Railway le 24 décembre 2026 ([sources](#sources)).

## 1. Écrire figala.toml

Railway lit `railway.json` et `railway.toml` jusqu'au 1er janvier 2027 ; ensuite, seul son nouveau fichier `.railway/railway.ts` est pris en compte. Si vous devez de toute façon
réécrire le fichier, voici ce que devient chaque clé sur Figala :

| Sur Railway | Dans `figala.toml` |
|---|---|
| un service du projet | `[services.<name>]` ; le service public reçoit `primary = true` |
| `build.buildCommand` | `build`, uniquement si la commande détectée ne convient pas |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | un service avec `type = "cron"`, `schedule` (UTC) et `command` |
| `deploy.numReplicas` | `replicas` |
| un volume | `volume = { path = "/data", size = "1gb" }` |
| le service Postgres | `[databases.db]` avec `engine = "postgres"` |
| le service Redis | `engine = "valkey"` si c'est la seule base de données, ou un conteneur Valkey à côté de Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}` : la même syntaxe, avec le nom que vous avez donné à la base de données |
| le réseau privé (`<service>.railway.internal`) | `<service>` comme nom d'hôte, à l'intérieur du projet |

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

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Exécutez ensuite `npx figala deploy`. Comme sur Railway, l'application écoute sur `PORT`. Un worker nécessite l'offre Pro ; l'offre gratuite exécute un service
web et une tâche cron.

## 2. Transférer les variables

```bash
railway variable list --kv -s <service> > .env
```

Supprimez du fichier `DATABASE_URL` et les autres adresses des services propres à Railway : sur Figala, elles proviennent des ressources
du projet lui-même. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée en tant que secret ; avec un agent, c'est `set_env`. Le code qui lit `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` ou `RAILWAY_GIT_COMMIT_SHA` a besoin d'une valeur que vous définissez vous-même. Supprimez le fichier `.env` lorsque vous avez terminé.

## 3. Copier la base de données Postgres

Les bases de données de Railway sont privées par défaut. Pour la copie, ajoutez **Public Access** dans les Settings du service Postgres, sous Networking ;
l'adresse se trouve alors dans la variable `DATABASE_PUBLIC_URL`. Railway facture le trafic qui en sort. Désactivez de nouveau cet accès après la
bascule.

Figala copie la base de données pour vous et compare le nombre de lignes de chaque table des deux côtés. Dans le panneau, c'est la page
**Migration** ; avec l'API :

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` est celui du rapport de compatibilité ([comment en lancer un](../migrate.md#the-compatibility-report)). La chaîne de connexion est
stockée chiffrée et supprimée à la fin de la copie.

À la main :

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` exécute le `psql` de votre ordinateur sur la base de données Figala à travers un tunnel ; rien ne doit être ouvert sur
Internet.

La copie est un instantané : les lignes écrites dans l'ancienne base de données après la copie ne sont pas transférées. Mettez l'ancienne application en lecture seule ou en mode maintenance
pour la copie finale, ou copiez une première fois pour tester, puis de nouveau juste avant la bascule, dans une base de données neuve. Si l'ancienne base de données utilise des extensions
(`pgvector`, `postgis`), indiquez-les d'abord dans `figala.toml` ([Bases de données](../databases.md#postgres-only)).

## 4. Vérifier, puis basculer le domaine

L'application fonctionne d'abord sur `<project>.figala.app`. Lorsque tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant le transfert du trafic ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, remplacez le `CNAME` vers Railway par celui que Figala affiche, et supprimez l'enregistrement `TXT` de vérification propre à Railway
après la bascule.

Conservez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui diffère

- **Un prix fixe au lieu d'une facturation à l'usage.** Railway facture la mémoire, le processeur, le volume et le trafic à l'usage. Sur Figala, l'offre Pro coûte 12 € par mois
  hors TVA par projet, base de données comprise, et ce prix n'augmente pas : à la limite, l'application ralentit ou redémarre, et vous recevez un avertissement à 80 %.
  [Figala vs Railway](https://figala.dev/compare/railway) chiffre trois charges de travail ligne par ligne, y compris là où Railway est moins cher.
- **La mémoire a un plafond.** Railway laisse un service croître avec la charge. Sur Figala, les services d'un projet se partagent la mémoire de l'offre : 1 GB sur Pro,
  4 GB sur Business. Une facturation à l'usage peut mieux convenir à une application qui a des pics courts et élevés.
- **Une seule région**, Nuremberg en Allemagne.
- **L'e-mail** fait partie de la plateforme : [e-mail applicatif](../email.md) via SMTP.
- **Agents :** Figala dispose d'un [serveur MCP hébergé](../mcp.md) et d'une CLI avec sortie JSON ; un agent peut déployer avant que quiconque se soit connecté, et vous
  [récupérez l'application](../claim.md) avec un lien.

## Deux mois de crédit

Avec votre dernière facture Railway, vous recevez deux mois de frais Figala sous forme de crédit, une fois par organisation : [comment
l'envoyer](../migrate.md#migration-credit).

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migrez cette application de Railway vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/railway.md. Écrivez
> figala.toml, déployez, et prévenez-moi avant de copier la base de données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Consultées le 24 décembre 2026 :

- [Infrastructure as Code, avec la fin de railway.json et railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Référence de Config as Code](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL sur Railway](https://docs.railway.com/databases/postgresql)
- [Contrôles de santé et variable PORT](https://docs.railway.com/deployments/healthchecks)
- [Utiliser des domaines](https://docs.railway.com/networking/domains/working-with-domains)
- [Référence des variables](https://docs.railway.com/variables/reference)
