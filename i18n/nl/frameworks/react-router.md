---
description: Deploy een React Router-app (framework mode) op Figala: de geteste figala.toml, een database, variabelen, limieten en wat je doet als het mislukt.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# React Router (framework mode) deployen op Figala

Figala draait je React Router-app als server in de EU, met een optionele PostgreSQL-database, eigen
domeinen en e-mail. Deze handleiding is gecontroleerd met React Router 8.5 op 2026-11-19.

## Deployen

- **Vanuit je map:** `npx figala deploy` (de CLI verpakt de map zonder `.env*`, `.git` en `node_modules`, bouwt
  en wacht tot de app live is). Zonder account deployt de CLI toch en toont een claimlink voor de app.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag je agent de app op Figala online te zetten en geef hem `https://figala.dev/agents.md`.
- **Vanuit de template:** `figala templates deploy react-router --repo my-app`.

Figala bouwt met Railpack: dat herkent npm, pnpm, yarn of bun aan de lockfile, de Node-versie aan `engines.node`,
en voert `install`, `build` en `start` uit `package.json` uit. De app moet luisteren op de variabele `PORT`.

## Configuratie

Een optionele `figala.toml` in de root van de repository beschrijft de services, de database en de variabelen. De
configuratie hieronder is de geteste configuratie van de template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (het standaard `start`-script) serveert server-gerenderde routes en de client-assets; het leest `PORT` en `HOST`.

De health check (`health`) moet met 2xx antwoorden zodra de app klaar is; tot die tijd wordt er geen verkeer naar de nieuwe versie overgezet.

## React Router op Figala

- **Server rendering:** laat `ssr: true` staan in `react-router.config.ts`; loaders en actions draaien op Figala.
- **Een health-route:** een resource route zonder UI (`app/routes/health.ts`, die een `loader` exporteert die JSON teruggeeft) is een
  goede health check; voeg hem toe aan `app/routes.ts`.
- **Een database:** voeg `[databases.db]` toe en lees `process.env.DATABASE_URL` in loaders en actions (modules die alleen op de server draaien).

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de vorm van `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project.
- Een nieuwe variabele is een secret (gemaskeerd, nooit meer getoond), tenzij de naam een publiek prefix heeft (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabelen met een publiek prefix zijn ook tijdens de build beschikbaar, dus als je er een wijzigt,
  is een nieuwe build nodig (het resultaat vermeldt dat).

## Limieten

- **Requests:** een request body is maximaal 100 MB, en de response moet binnen 125 seconden beginnen (de edge vóór
  Figala). Stream langdurig werk, of voer het uit als job (`figala job run`).
- **Build:** elke build krijgt 2 vCPU en 2 GiB geheugen. Een heel grote build (een grote admin-bundle, een monorepo) kan door zijn geheugen heen raken;
  de fout meldt dan `build.oom`. Maak de build lichter of splits hem op.
- **Sandbox:** apps draaien onder gVisor. Raw ICMP (ping) en Docker binnen de app zijn niet beschikbaar.
- **Geheugen:** de services van een project delen het geheugen van het abonnement (gratis abonnement: 512 MB voor één app). Stel de grootte van een service in
  `figala.toml` in (`size = "1gb"`).

## Hoe lang het duurt

De template ging vanuit een map in ongeveer 4 minuten live, met een koude build (11-19).

## Als het mislukt

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de app luistert op `localhost` in plaats van `0.0.0.0`, het `start`-script ontbreekt, het
  health-pad bestaat niet, of er ontbreekt een variabele die tijdens de build nodig is.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
