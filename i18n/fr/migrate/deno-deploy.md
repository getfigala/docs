---
description: Migrer une application de Deno Deploy vers Figala avant sa fermeture en avril 2027 : Deno.serve tel quel, Deno KV vers Postgres avec un script de copie testé, Deno.cron en service cron, les variables, une base de données Prisma Postgres et le domaine.
nav: Depuis Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Migrer depuis Deno Deploy

Deno Deploy ferme en avril 2027 : le 9 octobre 2026, l'équipe Deno a annoncé qu'elle rejoignait Cloudflare et que Deno Deploy
fonctionnerait encore six mois. Les clients payants reçoivent son aide pour passer à Cloudflare Workers. Si vous préférez garder un processus
serveur et `Deno.serve`, voici comment passer à Figala : l'application s'exécute dans un conteneur avec le même runtime Deno.

L'ancienne application continue de servir vos utilisateurs jusqu'à la dernière étape, vous pouvez donc vous arrêter à tout moment. Cette page est rédigée par Figala ; ce qu'elle dit
de Deno Deploy a été lu dans la documentation de Deno le 24 décembre 2026 ([sources](#sources)). Le même jour, nous avons déployé l'application d'exemple de cette page avec sa base de données,
et exécuté la commande de sa tâche nocturne dans le conteneur.

## 1. Écrire figala.toml

Le code qui répond aux requêtes reste tel quel. Un appel `Deno.serve(handler)` écoute sur le port 8000 : indiquez donc ce port à Figala. Les paramètres
proviennent de la clé `deploy` de votre `deno.json`, ou de la configuration de l'application dans le tableau de bord :

| Sur Deno Deploy | Dans `figala.toml` |
|---|---|
| Point d'entrée | `start`, avec les permissions écrites explicitement |
| Arguments | à la fin de `start` |
| Commande d'installation, commande de build | `build` ; omettez-la si celle qui est détectée convient |
| Commande de pré-déploiement | `predeploy` |
| Répertoire de l'application | `root` |
| `Deno.cron()` | un service avec `type = "cron"` |
| Prisma Postgres | `[databases.db]` avec `engine = "postgres"` |
| Deno KV | une table dans la même base de données Postgres ([étape 3](#3-replace-deno-kv)) |
| Secrets, variables d'environnement | `figala env set KEY=value` |
| Timelines (production, branche, préversion) | l'environnement de production, et des [préversions (previews)](../previews.md) sur les pull requests (offre Pro et supérieures) |

Un exemple complet, une application avec une base de données, une migration et une tâche nocturne :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "deno run --allow-net --allow-env main.ts"
predeploy = "deno run --allow-net --allow-env migrate.ts"
port = 8000
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "0 3 * * *"
command = "deno run --allow-net --allow-env cleanup.ts"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Ensuite, `npx figala deploy`. Sur Deno Deploy, le runtime a un ensemble fixe d'options ; ici, la commande est la vôtre : accordez donc ce dont l'application a besoin
(`--allow-read` pour les fichiers, par exemple) et rien d'autre.

## 2. Déplacer les variables

Copiez les valeurs en clair de la section **Environment Variables** de l'application dans un fichier `.env`. Deno Deploy n'affiche plus un secret
après sa création : reprenez ces valeurs à leur source d'origine, ou créez-en de nouvelles. Omettez `DATABASE_URL` et les valeurs `PG*`, qui proviennent de la
base de données propre au projet sur Figala. Ensuite :

```bash
figala env push .env
```

Chaque valeur est stockée comme secret ; avec un agent, c'est `set_env`. `Deno.env.get` les lit comme avant. Le code qui lit `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` ou `DENO_TIMELINE` a besoin d'une valeur que vous définissez vous-même. Supprimez le fichier `.env` quand vous avez terminé.

## 3. Remplacer Deno KV

Passez cette étape si l'application n'appelle pas `Deno.openKv`. Les entrées vont dans une seule table Postgres, et un petit module fournit au code les
appels qu'il utilise déjà : `get`, `set` avec `expireIn`, `delete` et `list` par préfixe.

`migrate.ts`, la commande de pré-déploiement, crée la table :

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
await sql`
  create table if not exists kv (
    key text collate "C" primary key,
    value jsonb not null,
    expires_at timestamptz
  )`;
await sql.end();
```

`kv.ts` remplace la ligne `const kv = await Deno.openKv()` ; importez `kv` depuis ce fichier :

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
type Key = (string | number | boolean)[];
const live = sql`(expires_at is null or expires_at > now())`;

export const kv = {
  async get<T>(key: Key) {
    const [row] = await sql`select value from kv where key = ${JSON.stringify(key)} and ${live}`;
    return { key, value: (row?.value ?? null) as T | null };
  },
  async set(key: Key, value: unknown, options?: { expireIn?: number }) {
    const expires = options?.expireIn ? new Date(Date.now() + options.expireIn) : null;
    await sql`
      insert into kv values (${JSON.stringify(key)}, ${sql.json(value as never)}, ${expires})
      on conflict (key) do update set value = excluded.value, expires_at = excluded.expires_at`;
  },
  async delete(key: Key) {
    await sql`delete from kv where key = ${JSON.stringify(key)}`;
  },
  async *list<T>({ prefix }: { prefix: Key }) {
    const start = JSON.stringify(prefix).slice(0, -1) + (prefix.length ? "," : "");
    for (const row of await sql`select key, value from kv where starts_with(key, ${start}) and ${live} order by key`) {
      yield { key: JSON.parse(row.key) as Key, value: row.value as T };
    }
  },
};
```

Les deux importent `postgres`, ajoutez-le donc à `deno.json` : `"imports": { "postgres": "npm:postgres@^3" }`.

Ce que ce module ne couvre pas : une transaction `atomic()` devient une transaction SQL (`sql.begin`), un compteur devient une seule instruction `update`, et
`watch` et les files d'attente demandent une conception à part. `list` trie les clés comme du texte, le nombre 10 vient donc avant 9.

Les lignes expirées sont masquées pour le code, et la tâche nocturne de l'exemple les supprime. `cleanup.ts` :

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Copier les entrées

Déployez l'application une première fois, afin que la table existe. Exécutez ensuite ce script sur votre ordinateur. `kv-to-postgres.ts` :

```ts
// Copies every entry of a Deno KV database into the kv table.
import postgres from "npm:postgres@3";

const kv = await Deno.openKv(Deno.env.get("KV_URL"));
const sql = postgres(Deno.env.get("DATABASE_URL")!);

// JSON has no bigint, no counter and no bytes: numbers become strings, bytes become base64.
const plain = (x: unknown) =>
  JSON.stringify(x, (_, v) =>
    typeof v === "bigint" ? v.toString()
    : v instanceof Deno.KvU64 ? v.value.toString()
    : v instanceof Uint8Array ? v.toBase64()
    : v);

let copied = 0;
for await (const { key, value } of kv.list({ prefix: [] })) {
  await sql`
    insert into kv (key, value) values (${plain(key)}, ${plain(value)}::text::jsonb)
    on conflict (key) do update set value = excluded.value`;
  copied++;
}
const [{ rows }] = await sql`select count(*)::int as rows from kv`;
console.log(`${copied} entries copied, ${rows} rows in Postgres`);
await sql.end();
kv.close();
```

```bash
export KV_URL="https://api.deno.com/v2/databases/<Database ID>/connect"
read -rs DENO_KV_ACCESS_TOKEN && export DENO_KV_ACCESS_TOKEN
figala run -- deno run -A --unstable-kv kv-to-postgres.ts
```

Le jeton d'accès se crée dans les paramètres de l'organisation sur Deno Deploy ; `read` évite qu'il figure dans l'historique de votre shell. `figala run`
fournit au script le `DATABASE_URL` de l'application à travers un tunnel ; rien n'a besoin d'être exposé à Internet. Le script affiche le nombre d'entrées copiées, et vous pouvez l'exécuter
de nouveau : une entrée déjà présente est écrasée. Deno KV n'indique pas quand une entrée expire, celles qui sont copiées restent donc jusqu'à ce que vous les définissiez de nouveau ou les supprimiez.

Nous avons exécuté le script sur une base de données Deno KV locale de 305 entrées (chaînes, nombres, dates, compteurs, octets) ; l'adresse ci-dessus est celle
que Deno documente pour ses bases de données hébergées.

## 4. Copier la base de données Postgres

Sur la page de la base de données dans Deno Deploy, copiez la chaîne de connexion (`DATABASE_URL`) de la base de données de production. Puis, sur votre ordinateur :

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` exécute le `psql` de votre ordinateur sur la base de données Figala à travers un tunnel ; rien n'a besoin d'être exposé à
Internet. Comparez ensuite le nombre de lignes de vos tables les plus importantes : `figala db query "select count(*) from users"`.

La copie est un instantané : les lignes écrites ensuite dans l'ancienne base de données ne sont pas reprises. Copiez une fois pour tester, puis une nouvelle fois juste avant la bascule, dans une
base de données vierge.

## 5. Transformer Deno.cron en service cron

`Deno.cron()` a besoin d'un processus en cours d'exécution. Avec l'offre gratuite, l'application se met en veille quand personne ne la visite, une planification interne à l'application ne se déclencherait donc pas. Déplacez le
corps du handler dans son propre fichier, et donnez-lui un service, comme `cleanup` dans l'exemple. La planification est en UTC, avec les cinq mêmes champs. `backoffSchedule` n'a pas
d'équivalent : une exécution en échec n'est pas répétée avant sa prochaine échéance, effectuez donc les nouvelles tentatives dans le script si c'est important. Une exécution peut durer jusqu'à une heure.

L'offre gratuite comprend une tâche cron. Au-delà, les tâches partagent un même script, ou nécessitent l'offre Pro.

## 6. Vérifier, puis basculer le domaine

L'application fonctionne d'abord sur `<project>.figala.app`. Quand tout y fonctionne :

```bash
figala domains add www.example.com --migration
```

`--migration` prépare le certificat avant le déplacement du trafic ([déplacer un domaine en ligne](../domains.md#moving-a-live-domain-without-downtime)). Chez votre fournisseur DNS, remplacez les
enregistrements de Deno Deploy par ceux que Figala affiche, et supprimez l'ancien enregistrement `_acme-challenge`. Les liens vers une adresse `*.deno.net` doivent être remplacés par la nouvelle adresse.

Gardez l'ancienne application pendant quelques jours. Pour revenir en arrière, faites de nouveau pointer l'enregistrement vers l'ancienne adresse.

## Ce qui est différent

- **Le runtime Deno lui-même.** L'équipe Deno a promis un an de versions mensuelles avec des corrections de bugs et des mises à jour de sécurité à partir d'octobre 2026 ; après
  cela, elle arrête son développement, et il reste open source. Si vous voulez le quitter plus tard, une application Hono s'exécute sur Node avec `@hono/node-server`, sur
  le même service.
- **Une seule région**, Nuremberg en Allemagne. Les données y sont stockées ; Deno KV conserve sa copie principale en Virginie du Nord.
- **Un prix fixe par projet.** L'offre Pro coûte 12 € par mois hors TVA pour jusqu'à 3 services dans 1 GB de mémoire, base de données comprise
  ([tarifs](https://figala.dev/pricing.md)).
- **L'offre gratuite** fait fonctionner un service web, une tâche cron et une base de données Postgres sans carte bancaire, y compris pour un usage commercial ; l'application se met en veille après 15
  minutes sans requêtes.
- **L'e-mail** fait partie de la plateforme : [e-mail applicatif](../email.md) par SMTP.

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dépôt de l'application :

<!-- prompt -->

> Migrez cette application de Deno Deploy vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/deno-deploy.md. Écrivez
> figala.toml, remplacez Deno KV et Deno.cron si l'application les utilise, déployez, et prévenez-moi avant de copier des données ou de modifier le DNS.

<!-- /prompt -->

## Sources

Lues le 24 décembre 2026 :

- [Deno rejoint Cloudflare](https://deno.com/blog/cloudflare) (9 octobre 2026), et l'avis dans la [documentation de Deno Deploy](https://docs.deno.com/deploy/)
- [Builds et configuration de l'application](https://docs.deno.com/deploy/reference/builds/)
- [Variables d'environnement et contextes](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), avec les régions et l'accès depuis l'extérieur
- [Bases de données](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domaines](https://docs.deno.com/deploy/reference/domains/)
