---
description: "Een Nuxt-app deployen op Figala: de geteste figala.toml, runtimeconfiguratie, een database, variabelen, limieten en wat je doet als het misgaat."
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Nuxt deployen op Figala

Figala draait je Nuxt-app als server in de EU, met een optionele PostgreSQL-database, eigen
domeinen en e-mail. Deze handleiding is gecontroleerd met Nuxt 4.6 op 2026-11-19.

## Deployen

- **Vanuit je map:** `npx figala deploy` (de CLI verpakt de map zonder `.env*`, `.git` en `node_modules`, bouwt
  en wacht tot de app live is). Zonder account deployt hij toch en toont hij een claimlink voor de app.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag hem de app online te zetten op Figala en geef hem `https://figala.dev/agents.md`.
- **Vanuit de template:** `figala templates deploy nuxt --repo my-app`.

Figala bouwt met Railpack: het herkent npm, pnpm, yarn of bun aan de lockfile, de Node-versie aan `engines.node`,
en draait `install`, `build` en `start` uit `package.json`. De app moet luisteren op de variabele `PORT`.

## Configuratie

Een optionele `figala.toml` in de root van de repository beschrijft de services, de database en de variabelen. Hieronder
staat de geteste configuratie van de template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

Nuxt bouwt met de standaardpreset `node-server` van Nitro; de server is `.output/server/index.mjs`. Die leest `PORT` en luistert op alle interfaces; `HOST` is optioneel (een Nuxt-app zonder deze variabele ging op 2026-11-19 live, de template stelt hem toch in).

De health check (`health`) moet 2xx teruggeven wanneer de app klaar is; tot dan wordt er geen verkeer naar de nieuwe versie omgeschakeld.

## Nuxt op Figala

- **Runtimeconfiguratie:** waarden in `runtimeConfig` kun je tijdens runtime overschrijven met `NUXT_*`-variabelen
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`); een `NUXT_PUBLIC_`-variabele wordt ook aan de build meegegeven.
- **Een database:** voeg `[databases.db]` toe (`engine = "postgres"`) en lees `process.env.DATABASE_URL` in serverroutes
  (`server/api/*`), bijvoorbeeld met Drizzle; migraties horen in `predeploy`.
- **Het `postinstall`-script** (`nuxt prepare`) draait zoals gewoonlijk tijdens de build.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de vorm `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project.
- Een nieuwe variabele is een secret (gemaskeerd, nooit meer getoond), tenzij de naam een publiek prefix heeft (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabelen met een publiek prefix zijn ook tijdens de build beschikbaar, dus als je er een
  wijzigt, is een nieuwe build nodig (dat staat in het resultaat).

## Limieten

- **Requests:** een request body is maximaal 100 MB, en het antwoord moet binnen 125 seconden beginnen (de edge vóór
  Figala). Stream langdurig werk, of voer het uit als job (`figala job run`).
- **Build:** elke build krijgt 2 vCPU en 2 GiB geheugen. Een heel grote build (een grote admin-bundle, een monorepo) kan door het geheugen heen raken;
  de fout meldt dan `build.oom`. Maak de build lichter of splits hem op.
- **Sandbox:** apps draaien onder gVisor. Raw ICMP (ping) en Docker binnen de app zijn niet beschikbaar.
- **Geheugen:** het geheugen van het abonnement wordt gedeeld door de services van een project (gratis abonnement: 512 MB voor één app). Stel de grootte van een service in
  `figala.toml` in (`size = "1gb"`).

## Hoe lang het duurt

De template ging vanuit een map in ongeveer 5,5 minuten live bij een koude build (11-19).

## Als het misgaat

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de app luistert op `localhost` in plaats van `0.0.0.0`, het `start`-script ontbreekt, het
  pad van de health check bestaat niet, of er ontbreekt een variabele die tijdens de build nodig is.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
