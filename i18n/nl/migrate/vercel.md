---
description: Verhuis een Next.js-app of andere app van Vercel naar Figala: wat er verandert in de code, omgevingsvariabelen, de Postgres-database, crons, het domein, en wat er anders is op een server die continu draait.
nav: Vanaf Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Migreren vanaf Vercel

Op Vercel draaien je routes als functies; op Figala is de app één Node-server die continu draait. De meeste Next.js-apps verhuizen zonder codewijziging. Wat
wel werk vraagt, is wat op de eigen diensten van Vercel is gebouwd.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Vercel staat, is op 24 december 2026 gelezen in de documentatie van Vercel zelf ([bronnen](#sources)).

## 1. Controleer de code

Start een [compatibiliteitsrapport](../migrate.md#the-compatibility-report): het leest de repository en vermeldt elk van deze punten met de bijbehorende bestanden.

| Op Vercel | Op Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | de eigen server van het framework; zie de [frameworkgidsen](../frameworks/README.md) |
| `export const runtime = "edge"` | verwijder de regel: de route draait op Node |
| `api/`-functies zonder framework | routes van een kleine server (Express, Hono) |
| `crons` in `vercel.json` | een service met `type = "cron"`, `schedule` (UTC op beide) en een `command`; Vercel roept een pad aan, Figala voert een commando uit |
| `redirects`, `rewrites`, `headers` in `vercel.json` | die van het framework zelf (`next.config`) |
| `maxDuration` | niet nodig: de eerste byte moet binnen 125 seconden aankomen, een job kan een uur draaien |
| `@vercel/postgres` | het pakket `pg` met `DATABASE_URL` |
| `@vercel/kv` | Valkey met `REDIS_URL` |
| `@vercel/blob` | [bestandsopslag](../storage.md) met een willekeurige S3-client |
| `@vercel/analytics`, `@vercel/speed-insights` | verwijder ze, of deploy de Umami-template |
| `VERCEL_URL`, `VERCEL_ENV` | een eigen variabele |
| preview-deployments | [previews](../previews.md) per pull request, vanaf het Pro-abonnement |

`figala.toml` voor een Next.js-app met een dagelijkse job:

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

Daarna `npx figala deploy`. De [Next.js-gids](../frameworks/nextjs.md) bevat de details: afbeeldingen, caching, standalone-output.

## 2. Verhuis de variabelen

```bash
vercel env pull .env --environment=production
```

Vercel geeft de waarde van een **Secret** niet terug: in het bestand staat daar een placeholder. Haal die waarden op waar ze vandaan kwamen (Stripe, je
e-mailprovider), of maak nieuwe aan, wat een goed moment is om ze te roteren. Verwijder ook `DATABASE_URL` of `POSTGRES_URL` als de database meeverhuist. Daarna:

```bash
figala env push .env
```

Elke waarde wordt als secret opgeslagen; met een agent is het `set_env`. `NEXT_PUBLIC_*`-waarden worden in de browsercode ingebouwd: ze hebben een build nodig, en `figala deploy` maakt er een. Verwijder het `.env`-bestand als je klaar bent.

## 3. Kopieer de Postgres-database

Vercel heeft sinds december 2024 geen eigen Postgres meer: je database staat bij Neon, Supabase of een andere provider van de Marketplace. Je kunt hem daar
laten staan en alleen de variabele verhuizen. Wil je hem naast de app hebben, gebruik dan het **directe** adres van de provider, niet het gepoolde:

Figala kopieert de database voor je en vergelijkt het aantal rijen in elke tabel aan beide kanten. In het paneel is dat de
pagina **Migration**; met de API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` is die van het compatibiliteitsrapport ([hoe je er een start](../migrate.md#the-compatibility-report)). De connection string wordt
versleuteld opgeslagen en verwijderd wanneer het kopiëren klaar is.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Zet de oude app in alleen-lezen- of onderhoudsmodus
voor de definitieve kopie, of kopieer één keer om te testen en nogmaals vlak voor de overstap, naar een nieuwe database. Als de oude database extensies gebruikt
(`pgvector`, `postgis`), zet ze dan eerst in `figala.toml` ([Databases](../databases.md#postgres-only)).

## 4. Controleer en zet daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer verhuist ([een live domein verhuizen](../domains.md#moving-a-live-domain-without-downtime)). Vervang bij je DNS-provider de `CNAME` van Vercel, of het `A`-record ervan bij een rootdomein, door wat Figala toont. Als de nameservers van het domein die van
Vercel zijn, verhuis de zone dan eerst naar een DNS-provider: Figala beheert geen DNS-zones.

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **Een server, geen functies.** Het geheugen blijft behouden tussen requests, WebSockets werken en er is geen cold start op een betaald abonnement. Een proces dat
  geheugen lekt, valt ook op: bij de limiet herstart het.
- **Geen edge-netwerk voor je code.** Requests komen binnen via de edge van Cloudflare; de code draait op één plek, Neurenberg in Duitsland.
- **Een vaste prijs per project, niet per gebruiker.** Pro kost €12 per maand exclusief btw, met de database inbegrepen.
  [Figala vs Vercel](https://figala.dev/compare/vercel) rekent drie workloads regel voor regel door, ook waar Vercel goedkoper is.
- **Het gratis abonnement staat commercieel gebruik toe.** Het Hobby-abonnement van Vercel is voor persoonlijk, niet-commercieel gebruik.

## Twee maanden tegoed

Met je laatste factuur van Vercel krijg je twee maanden Figala-kosten als tegoed, één keer per organisatie: [hoe je die
opstuurt](../migrate.md#migration-credit).

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verhuis deze app van Vercel naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/vercel.md. Schrijf
> figala.toml, deploy, en laat het me weten voordat je de database kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Gevoelige omgevingsvariabelen](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres op Vercel](https://vercel.com/docs/postgres)
- [Cronjobs](https://vercel.com/docs/cron-jobs)
- [Duur van functies](https://vercel.com/docs/functions/configuring-functions/duration)
- [Systeemomgevingsvariabelen](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Een domein toevoegen](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Servicevoorwaarden: het Hobby-abonnement](https://vercel.com/legal/terms)
