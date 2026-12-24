---
description: Verhuis een app naar Figala vanaf Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable of Bolt: een gids per platform, het compatibiliteitsrapport, de variabelen, de Postgres-database met een controle van het aantal rijen, en de domeinwissel.
nav: Migreren vanaf een ander platform
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Migreren vanaf een ander platform

Een migratie heeft zes stappen. Het oude platform blijft je gebruikers bedienen tot de laatste stap:

1. Kies het bronplatform en de repository.
2. Lees het **compatibiliteitsrapport**: wat er in de code aan het oude platform vastzit, met de vervanging op Figala.
3. Plak de variabelen.
4. Kopieer de Postgres-database. Figala vergelijkt het aantal rijen van elke tabel.
5. Controleer de app op het Figala-adres.
6. Zet het domein om, pas nadat je dit goedkeurt.

In het dashboard is dit de pagina **Migratie** van je organisatie (Aan de slag → Door te migreren). Alles
hieronder werkt ook met de [API](/docs/api), dus een agent kan hetzelfde doen.

## Een gids per platform

Elke gids zet de configuratie van het oude platform regel voor regel om naar `figala.toml`, legt uit hoe je de variabelen en de database
eruit haalt, en somt op wat er op Figala anders is of ontbreekt:

| Vanaf | Wat er meeverhuist |
|---|---|
| [Heroku](migrate/heroku.md) | de `Procfile`, config vars, Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, omgevingsvariabelen, Render Postgres, cronjobs, schijven |
| [Railway](migrate/railway.md) | `railway.json` of `railway.toml`, variabelen, Postgres, volumes, cronschema's |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, secrets, Managed Postgres, volumes, geplande jobs |
| [Vercel](migrate/vercel.md) | functies, `vercel.json`, crons, omgevingsvariabelen, een Marketplace-database |
| [Netlify](migrate/netlify.md) | `netlify.toml`, functies, formulieren, geplande functies, omgevingsvariabelen |
| [Coolify](migrate/coolify.md) | applicaties, Docker Compose-resources, databases, geplande taken |
| [Koyeb](migrate/koyeb.md) | services, omgevingsvariabelen, een Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | `Deno.serve`-apps, Deno KV, `Deno.cron`, een Prisma Postgres-database |
| [Val Town](migrate/val-town.md) | HTTP- en cron-vals, `std/sqlite`, `std/blob` |
| Lovable of Bolt | [Een Lovable-app hosten](choose/lovable-app-hosting.md) |
| een Docker Compose-bestand op een willekeurige server | [Deployen vanuit een Docker Compose-bestand](/docs/docker-compose) |

Vanaf een platform dat niet in de lijst staat, werken dezelfde drie commando's: `npx figala deploy` in de map, `figala env push .env` voor de
variabelen, en `figala db shell -- -f dump.sql` voor een Postgres-dump.

## Het compatibiliteitsrapport

Figala leest de repository en somt op wat buiten het oude platform niet op dezelfde manier werkt. Elke bevinding bevat het
patroon, de bestanden en de vervanging:

| Bevinding | Vervanging op Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Het pakket `pg` met `DATABASE_URL`, een Valkey-database met `REDIS_URL`, bestandsopslag met een willekeurige S3-client |
| `@vercel/analytics`, `@vercel/speed-insights` | Ze meten alleen op Vercel: verwijder ze, of deploy de Umami-template |
| `export const runtime = 'edge'` | Verwijder de regel: Figala draait Node, de route werkt hetzelfde |
| Redirects, rewrites en headers in `vercel.json` | Die van het framework zelf (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Crons in `vercel.json` | Een cronservice in `figala.toml` |
| Functies in `api/` (Vercel, zonder Next.js), `netlify/functions/` | Routes van de app, of een aparte service |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; de app verwerkt het formulier, de mail wordt verstuurd met [app-e-mail](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Services en databases in [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Wordt voor je omgezet naar `figala.toml`: [Deployen vanuit een Docker Compose-bestand](/docs/docker-compose) |
| `process.env.VERCEL_URL` en andere platformvariabelen | Je eigen variabele, of het adres van de service |

Start een rapport vanuit een repository in de GitHub-installatie van je organisatie (Figala leest de repository alleen):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Of stuur de bestanden zelf (`files`: pad → inhoud, maximaal 300 bestanden en 2 MB), bijvoorbeeld vanuit een lokale map
die niet op GitHub staat. Je kunt het rapport altijd opnieuw lezen met `GET /v1/imports/{id}/report`; de bevindingen staan in
`findings`, elk met `id`, `rule`, `severity` (`warning` of `info`), `pattern`, `files` en `replacement` (in het Engels;
het dashboard toont het in jouw taal).

## Variabelen

Plak de `.env` van het oude platform op een service met `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Elke waarde wordt opgeslagen als secret. De eigen variabelen van het oude platform
worden overgeslagen: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` en
`FIGALA_*`. Het antwoord bevat de sleutels, nooit de waarden. De volgende deployment start ermee.

## Database

Figala kopieert een Postgres-database naar een Postgres-database van het project met `pg_dump` en `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- De doeldatabase moet gereed zijn. Tabellen met dezelfde naam worden daarin vervangen, dus kopieer naar een nieuwe database.
- Het schema, de data, de sequences, de indexen, de views en de constraints gaan mee. Eigenaren en grants niet:
  alles is van de eigen gebruiker van de database.
- Als de bron extensies gebruikt, zet die dan eerst aan in de doeldatabase ([Databases](/docs/databases)).
- De oude database moet verbindingen vanaf het internet met een wachtwoord accepteren (de meeste providers hebben hiervoor een
  connection string).
- De import draait op de achtergrond. `GET /v1/imports/{id}` toont `database.status`: `queued`, `running`, en daarna `done`
  met het aantal tabellen en rijen aan beide kanten, of `failed` met de fout. Een tabel met een afwijkend aantal rijen wordt
  vermeld, en de import geldt dan als mislukt.
- De connection string wordt versleuteld opgeslagen en verwijderd wanneer de import eindigt.

Als de oude database niet vanaf het internet bereikbaar is, maak dan een dump op een plek waar die wel bereikbaar is
(`pg_dump --no-owner --no-acl -f dump.sql …`) en laad die via een tunnel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey en andere databases worden niet op deze manier gekopieerd: exporteer bij de oude provider en importeer met de
eigen tools van de database.

## Eerst het figala.app-adres, dan het domein

De app draait op het Figala-adres (`<service>--<project>.figala.app`) terwijl het oude platform het domein blijft bedienen.
Als daar alles werkt, voeg je het domein toe aan de service en wijzig je de records zoals
[Eigen domeinen](/docs/domains) beschrijft. Tot je dat doet, verandert er niets.

## Platforms die stoppen

- **Val Town** stopt op 10 januari 2027 met het draaien van vals. Een val verhuist naar Figala als een kleine Deno- of Node-app, en de handler blijft zoals die is:
  [Migreren vanaf Val Town](migrate/val-town.md).
- **Deno Deploy** stopt in april 2027. De app behoudt `Deno.serve`; Deno KV verhuist met een script naar Postgres:
  [Migreren vanaf Deno Deploy](migrate/deno-deploy.md).

## Migratietegoed

Upload de laatste factuur van de oude provider (PDF, maximaal 5 MB) met `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rol eigenaar of facturering). Nadat een Figala-beheerder de factuur heeft goedgekeurd, krijg je twee maanden abonnementskosten als
tegoed: bij een maandabonnement twee maanden lang 100% korting, bij een jaarabonnement de kosten van twee maanden op het saldo. Dit geldt één keer per
organisatie.

## Met een agent

Geef je agent het rapport en deze pagina, bijvoorbeeld: "Lees figala.dev/docs/migrate en voer de wijzigingen uit het
compatibiliteitsrapport van Figala door in deze repository; het rapport is `GET /v1/imports/<id>/report`." In het dashboard staat deze zin
klaar om te kopiëren. De domeinwissel blijft aan jou.
