---
description: Verhuis een app naar Figala vanaf Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt of Val Town: het compatibiliteitsrapport met de vervanging voor elke bevinding, de variabelen, de Postgres-database met een controle van het aantal rijen, het figala.app-adres en de overstap van het domein.
nav: Migreren vanaf een ander platform
updated: 2026-12-23
source: migrate.md
source_hash: 1c3519169a3d260d
translation: machine
---
# Migreren vanaf een ander platform

Een migratie heeft zes stappen. Het oude platform blijft je gebruikers bedienen tot de laatste stap:

1. Kies het bronplatform en de repository.
2. Lees het **compatibiliteitsrapport**: wat in de code aan het oude platform vastzit, met de vervanging op Figala.
3. Plak de variabelen.
4. Kopieer de Postgres-database. Figala vergelijkt het aantal rijen van elke tabel.
5. Controleer de app op het Figala-adres.
6. Zet het domein om, pas nadat je dit hebt goedgekeurd.

In het dashboard is dit de pagina **Migratie** van je organisatie (Aan de slag → Door te migreren). Alles
hieronder werkt ook met de [API](/docs/api), dus een agent kan hetzelfde doen.

## Het compatibiliteitsrapport

Figala leest de repository en geeft een lijst van wat buiten het oude platform niet op dezelfde manier werkt. Elke bevinding bevat het
patroon, de bestanden en de vervanging:

| Bevinding | Vervanging op Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Het pakket `pg` met `DATABASE_URL`, een Valkey-database met `REDIS_URL`, bestandsopslag met een willekeurige S3-client |
| `@vercel/analytics`, `@vercel/speed-insights` | Ze meten alleen op Vercel: verwijder ze, of deploy de Umami-template |
| `export const runtime = 'edge'` | Verwijder de regel: Figala draait Node, de route werkt hetzelfde |
| `vercel.json` redirects, rewrites, headers | Die van het framework zelf (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| `vercel.json` crons | Een cronservice in `figala.toml` |
| `api/`-functies (Vercel, zonder Next.js), `netlify/functions/` | Routes van de app, of een aparte service |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; het formulier wordt door de app verwerkt, de mail wordt verstuurd met [app-e-mail](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Services en databases in [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Wordt voor je omgezet naar `figala.toml`: [Deployen vanuit een Docker Compose-bestand](/docs/docker-compose) |
| `process.env.VERCEL_URL` en andere platformvariabelen | Je eigen variabele, of het adres van de service |

Start een rapport vanuit een repository in de GitHub-installatie van je organisatie (Figala leest die alleen):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Of stuur de bestanden zelf mee (`files`: pad → inhoud, maximaal 300 bestanden en 2 MB), bijvoorbeeld uit een lokale map
die niet op GitHub staat. Je kunt het rapport op elk moment opnieuw lezen met `GET /v1/imports/{id}/report`; de bevindingen staan in
`findings`, elk met `id`, `rule`, `severity` (`warning` of `info`), `pattern`, `files` en `replacement` (in het Engels;
het dashboard toont de tekst in je eigen taal).

## Variabelen

Plak de `.env` van het oude platform op een service met `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Elke waarde wordt als secret opgeslagen. De eigen variabelen van het oude platform
worden overgeslagen: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` en
`FIGALA_*`. Het antwoord bevat de namen van de variabelen, nooit de waarden. De volgende deployment start ermee.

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
- De oude database moet verbindingen vanaf internet met een wachtwoord accepteren (de meeste providers hebben hiervoor een
  connection string).
- De import draait op de achtergrond. `GET /v1/imports/{id}` toont `database.status`: `queued`, `running`, en daarna `done`
  met het aantal tabellen en rijen aan beide kanten, of `failed` met de fout. Een tabel waarvan het aantal rijen afwijkt, wordt
  vermeld, en de import geldt dan als mislukt.
- De connection string wordt versleuteld opgeslagen en verwijderd wanneer de import eindigt.

MariaDB, Valkey en andere databases worden niet op deze manier gekopieerd: exporteer bij de oude provider en importeer met de
eigen tools van de database.

## Eerst het figala.app-adres, daarna het domein

De app draait op het Figala-adres (`<service>--<project>.figala.app`) terwijl het oude platform het domein blijft bedienen.
Als daar alles werkt, voeg je het domein toe aan de service en wijzig je de records zoals
[Eigen domeinen](/docs/domains) beschrijft. Tot je dat doet, verandert er niets.

## Vanaf Val Town

Val Town stopt op 10 januari 2027 met het draaien van vals; de code is sinds 10 december 2026 alleen-lezen
([aankondiging](https://blog.val.town/winding-down), 10 november 2026). Een val verhuist naar Figala als een kleine Deno- of
Node-app. De handler blijft zoals die is; alleen de regel die de handler serveert, is nieuw.

**1. Haal de code op.** Kloon elke val met de `vt`-CLI van Val Town (`deno install -grAf jsr:@valtown/vt`, daarna `vt clone <val>`),
of gebruik de GitHub-synchronisatie van Val Town. Imports van `https://esm.town/v/…` worden van Val Town geladen en werken niet meer als Val Town stopt: kopieer die bestanden
naar het project.

**2. Serveer de HTTP-handler.** Het HTTP-bestand van een val exporteert een functie van `Request` naar `Response` (een Hono-app exporteert
`app.fetch`). Zet er `main.ts` naast, en een `deno.json` met een starttaak:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Imports met `npm:` en `jsr:` werken zoals op Val Town. Deploy de map met `figala deploy` (of met de upload in het dashboard); de
build herkent de `deno.json`. Val Town zelf raadt Node aan voor de lange termijn, omdat de eigen hosting van Deno ook wordt
afgebouwd: dezelfde handler draait op Node met `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Wat de standaardbibliotheek van Val Town vervangt:**

| Op Val Town | Op Figala |
|---|---|
| `std/sqlite` (libSQL) | een [Postgres-database](/docs/databases), met het schema herschreven voor Postgres (een SQLite-dump laadt niet ongewijzigd in Postgres); of het pakket `@libsql/client` met een SQLite-bestand op een [volume](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [bestandsopslag](/docs/storage) met een willekeurige S3-client |
| `std/email` (versturen) | [app-e-mail](/docs/email) via SMTP; e-mail ontvangen op een adres (`@valtown.email`) heeft geen equivalent op Figala |
| Cron-vals | een `cron`-service in [`figala.toml`](/docs/figala-toml): het schema is in UTC, net als op Val Town; roep de handler aan vanuit het commando en houd `lastRunAt` zelf bij als de val dat gebruikte |
| Omgevingsvariabelen | [variabelen](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` leest ze |

**4. Het adres.** Een `*.val.run`-adres kan niet meer naar een andere plek verwijzen (de redirects van Val Town konden tot
10 december 2026 worden ingesteld). Webhooks en links die het gebruiken, hebben het nieuwe adres nodig; een eigen domein verhuist zoals
[Eigen domeinen](/docs/domains) beschrijft. Op het gratis abonnement gaat de app na 15 minuten zonder verzoeken in slaapstand en wordt die bij
het volgende verzoek weer wakker.

## Migratietegoed

Upload de laatste factuur van de oude provider (PDF, maximaal 5 MB) met `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rol eigenaar of facturering). Nadat een Figala-beheerder de factuur heeft goedgekeurd, krijg je twee maanden kosten als
tegoed: bij een maandabonnement 100% korting gedurende twee maanden, bij een jaarabonnement de kosten van twee maanden op het saldo. Dit kan één keer per
organisatie.

## Met een agent

Geef je agent het rapport en deze pagina, bijvoorbeeld: "Lees figala.dev/docs/migrate en voer de wijzigingen uit het
Figala-compatibiliteitsrapport door in deze repository; het rapport is `GET /v1/imports/<id>/report`." In het dashboard staat deze zin
klaar om te kopiëren. Het omzetten van het domein blijft aan jou.
