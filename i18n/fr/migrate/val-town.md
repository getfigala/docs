---
description: Migrer un val de Val Town vers Figala avant le 10 janvier 2027 : récupérer le code, servir le gestionnaire HTTP avec Deno ou Node, remplacer std/sqlite, std/blob et std/email, transformer les vals cron en services cron.
nav: Depuis Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Migrer depuis Val Town

Val Town cesse d'exécuter les vals le 10 janvier 2027 ; le code est en lecture seule depuis le 10 décembre 2026
([annonce](https://blog.val.town/winding-down), 10 novembre 2026). Un val migre vers Figala sous la forme d'une petite application Deno ou
Node. Le gestionnaire reste tel quel ; seule la ligne qui le sert est nouvelle.

## 1. Récupérer le code

Clonez chaque val avec la CLI `vt` de Val Town (`deno install -grAf jsr:@valtown/vt`, puis `vt clone <val>`),
ou utilisez sa synchronisation GitHub. Les imports depuis `https://esm.town/v/…` sont chargés depuis Val Town et cesseront de fonctionner avec lui : copiez ces fichiers
dans le projet.

## 2. Servir le gestionnaire HTTP

Le fichier HTTP d'un val exporte une fonction qui prend une `Request` et renvoie une `Response` (une application Hono exporte
`app.fetch`). Ajoutez `main.ts` à côté, ainsi qu'un `deno.json` avec une tâche de démarrage :

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Les imports `npm:` et `jsr:` fonctionnent comme sur Val Town. Déployez le dossier avec `figala deploy` (ou par l'envoi de fichiers du tableau de bord) ; le
build reconnaît le `deno.json`. Val Town recommande lui-même Node pour le long terme : l'équipe Deno maintient le runtime jusqu'en octobre 2027, puis
arrête son propre développement, tandis que Deno reste open source ([annonce](https://deno.com/blog/cloudflare)). Le même gestionnaire s'exécute sur Node avec
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Remplacer la bibliothèque standard de Val Town

| Sur Val Town | Sur Figala |
|---|---|
| `std/sqlite` (libSQL) | une [base de données Postgres](../databases.md), avec le schéma réécrit pour Postgres (un dump SQLite ne se charge pas tel quel dans Postgres) ; ou le paquet `@libsql/client` avec un fichier SQLite sur un [volume](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | le [stockage de fichiers](../storage.md) avec n'importe quel client S3 |
| `std/email` (envoi) | l'[e-mail applicatif](../email.md) via SMTP ; la réception d'e-mails à une adresse (`@valtown.email`) n'a pas d'équivalent sur Figala |
| Vals cron | un service `cron` dans [`figala.toml`](../figala-toml.md) : la planification est en UTC, comme sur Val Town ; appelez le gestionnaire depuis la commande et conservez vous-même `lastRunAt` si le val l'utilisait |
| Variables d'environnement | les [variables](../variables.md) (`figala env set KEY=value`) ; `Deno.env.get` les lit |

## 4. Migrer l'adresse

Une adresse `*.val.run` ne peut plus être dirigée ailleurs (les redirections de Val Town pouvaient être définies jusqu'au
10 décembre 2026). Les webhooks et les liens qui l'utilisent ont besoin de la nouvelle adresse ; un domaine personnalisé se migre comme le décrit
[Domaines personnalisés](../domains.md). Avec l'offre gratuite, l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante.

## Avec un agent IA

Collez ceci dans Claude Code, Codex, Cursor ou un autre agent, dans le dossier du val cloné :

<!-- prompt -->

> Migrez ce val de Val Town vers Figala. Lisez d'abord https://figala.dev/agents.md et https://figala.dev/docs/migrate/val-town.md. Conservez le
> gestionnaire, ajoutez le fichier qui le sert et figala.toml, déployez, puis indiquez-moi quelles adresses doivent changer.

<!-- /prompt -->

## Sources

Consultées le 24 décembre 2026 :

- [Val Town cesse progressivement son activité](https://blog.val.town/winding-down) (10 novembre 2026), avec les dates
- [SQLite dans la bibliothèque standard de Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [Deno rejoint Cloudflare](https://deno.com/blog/cloudflare) (9 octobre 2026), pour l'avenir du runtime
