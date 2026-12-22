---
description: Deploy een Astro-site met server rendering op Figala: de Node-adapter, HOST, de geteste figala.toml, limieten en wat je doet als het misgaat.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Astro (server rendering) deployen op Figala

Figala draait je Astro-app als server in de EU, met optioneel een PostgreSQL-database, eigen
domeinen en e-mail. Deze handleiding is gecontroleerd met Astro 7.4 op 2026-11-19.

## Deployen

- **Vanuit je map:** `npx figala deploy` (de CLI pakt de map in zonder `.env*`, `.git` en `node_modules`, bouwt
  en wacht tot de app live is). Zonder account deployt de CLI toch en toont een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  deployt, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag je agent om de app online te zetten op Figala en geef hem `https://figala.dev/agents.md`.
- **Vanuit de template:** `figala templates deploy astro --repo my-app`.

Figala bouwt met Railpack: het herkent npm, pnpm, yarn of bun aan de lockfile, de Node-versie aan `engines.node`,
en voert `install`, `build` en `start` uit `package.json` uit. De app moet luisteren op de variabele `PORT`.

## Configuratie

Een optionele `figala.toml` in de root van de repository beschrijft de services, de database en de variabelen. Hieronder
staat de geteste configuratie van de template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Met `output: 'server'` en `@astrojs/node` in de modus `standalone` is de server `dist/server/entry.mjs`; die leest `PORT` en `HOST`. Stel `HOST = "0.0.0.0"` in (anders luistert de standalone-server op de host uit `astro.config.mjs`, die standaard niet bereikbaar is van buiten de container).

De health check (`health`) moet met 2xx antwoorden zodra de app klaar is; tot die tijd wordt er geen verkeer naar de nieuwe versie omgeschakeld.

## Astro op Figala

- **De adapter:** `@astrojs/node` met `mode: 'standalone'` (zie `astro.config.mjs`); deze handleiding behandelt server
  rendering.
- **Variabelen:** `PUBLIC_`-variabelen worden aan de build meegegeven; de rest wordt tijdens runtime op de server gelezen
  (`import.meta.env` / `process.env` in servercode).
- **Een database:** voeg `[databases.db]` toe en lees `process.env.DATABASE_URL` in server-endpoints en server islands.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de stijl van `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project.
- Een nieuwe variabele is een secret (gemaskeerd, nooit meer getoond), tenzij de naam een publiek voorvoegsel heeft (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabelen met een publiek voorvoegsel zijn ook tijdens de build beschikbaar, dus als je er een wijzigt,
  is een nieuwe build nodig (het resultaat meldt dat).

## Limieten

- **Requests:** één request body is maximaal 100 MB, en het antwoord moet binnen 125 seconden beginnen (de edge vóór
  Figala). Stream langdurig werk, of voer het uit als job (`figala job run`).
- **Build:** elke build krijgt 2 vCPU en 2 GiB geheugen. Een heel grote build (een grote admin-bundle, een monorepo) kan te weinig geheugen hebben;
  de foutmelding is dan `build.oom`. Maak de build lichter of splits hem op.
- **Sandbox:** apps draaien onder gVisor. Raw ICMP (ping) en Docker binnen de app zijn niet beschikbaar.
- **Geheugen:** het geheugen van het abonnement wordt gedeeld door de services van een project (gratis abonnement: 512 MB voor één app). Stel de grootte van een service in
  `figala.toml` in (`size = "1gb"`).

## Hoe lang het duurt

De template ging vanuit een map in ongeveer 4.5 minuten live bij een koude build (11-19).

## Als het misgaat

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de app luistert op `localhost` in plaats van `0.0.0.0`, het `start`-script ontbreekt, het
  health-pad bestaat niet, of er ontbreekt een variabele die tijdens de build nodig is.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
