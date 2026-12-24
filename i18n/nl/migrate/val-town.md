---
description: Verhuis een val van Val Town naar Figala vóór 10 januari 2027: haal de code op, serveer de HTTP-handler met Deno of Node, vervang std/sqlite, std/blob en std/email, en maak van cron-vals cron-services.
nav: Vanaf Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Migreren vanaf Val Town

Val Town stopt op 10 januari 2027 met het uitvoeren van vals; de code is sinds 10 december 2026 alleen-lezen
([aankondiging](https://blog.val.town/winding-down), 10 november 2026). Een val verhuist naar Figala als een kleine Deno- of
Node-app. De handler blijft zoals hij is; alleen de regel die hem serveert is nieuw.

## 1. Haal de code op

Kloon elke val met de `vt`-CLI van Val Town (`deno install -grAf jsr:@valtown/vt`, daarna `vt clone <val>`),
of gebruik de GitHub-synchronisatie van Val Town. Imports vanaf `https://esm.town/v/…` worden vanaf Val Town geladen en werken niet meer zodra Val Town stopt: kopieer die bestanden
naar het project.

## 2. Serveer de HTTP-handler

Het HTTP-bestand van een val exporteert een functie van `Request` naar `Response` (een Hono-app exporteert
`app.fetch`). Voeg er `main.ts` naast toe, en een `deno.json` met een starttaak:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Imports met `npm:` en `jsr:` werken zoals op Val Town. Deploy de map met `figala deploy` (of via de upload in het dashboard); de
build herkent de `deno.json`. Val Town zelf raadt Node aan voor de lange termijn: het Deno-team onderhoudt de runtime tot oktober 2027 en
stopt daarna met de eigen ontwikkeling ervan, terwijl Deno open source blijft ([aankondiging](https://deno.com/blog/cloudflare)). Dezelfde handler draait op Node met
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Vervang de standaardbibliotheek van Val Town

| Op Val Town | Op Figala |
|---|---|
| `std/sqlite` (libSQL) | een [Postgres-database](../databases.md), met het schema herschreven voor Postgres (een SQLite-dump laadt niet ongewijzigd in Postgres); of het pakket `@libsql/client` met een SQLite-bestand op een [volume](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [bestandsopslag](../storage.md) met een willekeurige S3-client |
| `std/email` (verzenden) | [app-e-mail](../email.md) via SMTP; voor het ontvangen van e-mail op een adres (`@valtown.email`) is er geen equivalent op Figala |
| Cron-vals | een `cron`-service in [`figala.toml`](../figala-toml.md): het schema is in UTC, net als op Val Town; roep de handler aan vanuit het commando en houd `lastRunAt` zelf bij als de val die gebruikte |
| Omgevingsvariabelen | [variabelen](../variables.md) (`figala env set KEY=value`); `Deno.env.get` leest ze |

## 4. Verhuis het adres

Een `*.val.run`-adres kan niet meer naar een andere plek verwijzen (de redirects van Val Town konden tot
10 december 2026 worden ingesteld). Webhooks en links die het gebruiken, hebben het nieuwe adres nodig; een eigen domein verhuis je zoals
beschreven in [Eigen domeinen](../domains.md). Op het gratis abonnement gaat de app na 15 minuten zonder requests in slaapstand en wordt hij wakker bij
de volgende.

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de map van de gekloonde val:

<!-- prompt -->

> Verhuis deze val van Val Town naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/val-town.md. Behoud de
> handler, voeg het bestand toe dat hem serveert en figala.toml, deploy, en vertel me welke adressen moeten veranderen.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Val Town wordt afgebouwd](https://blog.val.town/winding-down) (10 november 2026), met de datums
- [SQLite in de standaardbibliotheek van Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [Deno gaat deel uitmaken van Cloudflare](https://deno.com/blog/cloudflare) (9 oktober 2026), voor de toekomst van de runtime
