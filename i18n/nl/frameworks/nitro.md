---
description: Deploy een Nitro-server op Figala: de geteste figala.toml, een database, variabelen, limieten en wat je doet als het misgaat.
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Nitro deployen op Figala

Figala draait je Nitro-app als server in de EU, met een optionele PostgreSQL-database, eigen
domeinen en e-mail. Deze handleiding is gecontroleerd met Nitro 2.13 op 2026-11-19.

## Deployen

- **Vanuit je map:** `npx figala deploy` (de CLI verpakt de map zonder `.env*`, `.git` en `node_modules`, bouwt
  en wacht tot de app live is). Zonder account deployt hij toch en toont hij een claimlink voor de app.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  deployt, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag hem de app online te zetten op Figala en geef hem `https://figala.dev/agents.md`.
- **Vanuit de template:** `figala templates deploy nitro --repo my-app`.

Figala bouwt met Railpack: het herkent npm, pnpm, yarn of bun aan de lockfile en de Node-versie aan `engines.node`,
en voert `install`, `build` en `start` uit `package.json` uit. De app moet luisteren op de variabele `PORT`.

## Configuratie

Een optionele `figala.toml` in de root van de repository beschrijft de services, de database en de variabelen. Die
hieronder is de geteste configuratie van de template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Zonder preset bouwt Nitro voor `node-server`; de server is `.output/server/index.mjs`. Die leest `PORT` en luistert op alle interfaces; `HOST` is optioneel (gemeten op 2026-11-19).

De health check (`health`) moet met 2xx antwoorden zodra de app klaar is; tot dan wordt er geen verkeer naar de nieuwe versie omgeschakeld.

## Nitro op Figala

- **Een Figala-preset is niet nodig:** de standaarduitvoer `node-server` is wat Figala draait.
- **Opslag:** Nitro's `useStorage()` met de standaard memory-driver geldt per instantie en gaat verloren bij een herstart. Voor data die
  moet blijven, gebruik je de database van het project (`DATABASE_URL`), bestandsopslag (`[buckets.<name>]` in `figala.toml`, de `S3_*`-variabelen)
  of een Valkey-service.
- **Geplande taken:** gebruik liever een Figala-cronservice (`type = "cron"`, `schedule`, `command`) dan de in-process
  scheduler van Nitro als er meer dan één instantie draait (op Business draait een webservice er standaard 2).

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de stijl van `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project.
- Een nieuwe variabele is een secret (gemaskeerd, nooit meer getoond), tenzij de naam een publiek prefix heeft (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabelen met een publiek prefix zijn ook tijdens de build beschikbaar, dus als je er een wijzigt,
  is een nieuwe build nodig (het resultaat vermeldt dat).

## Limieten

- **Requests:** een request body is maximaal 100 MB, en het antwoord moet binnen 125 seconden beginnen (de edge vóór
  Figala). Stream langdurig werk, of voer het uit als job (`figala job run`).
- **Build:** elke build krijgt 2 vCPU en 2 GiB geheugen. Een heel grote build (een grote admin-bundle, een monorepo) kan door zijn geheugen heen raken;
  de fout meldt dan `build.oom`. Maak de build lichter of splits hem op.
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
