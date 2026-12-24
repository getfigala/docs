---
description: Deploy een SvelteKit-app met server-rendering op servers in de EU: adapter-node, de geteste figala.toml, form actions achter de proxy, een PostgreSQL-database, limieten en wat je doet als het misgaat.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# SvelteKit deployen op Figala

Figala draait je SvelteKit-app als Node-server in de EU, met optioneel een PostgreSQL-database, eigen domeinen en e-mail.
Deze handleiding is op 2026-11-19 gecontroleerd met SvelteKit 3.3 en adapter-node 6 op Node 24.

Het gratis abonnement draait één app met een eigen PostgreSQL zonder betaalkaart; de app gaat na 15 minuten zonder requests in slaapstand en wordt wakker bij
de volgende. Pro kost €12 per maand per project exclusief btw: geen slaapstand, een eigen domein, herstel naar elke seconde van de laatste 14 dagen
([prijzen](https://figala.dev/pricing.md)).

## Deployen

- **Vanuit je map:** `npx figala deploy`. De CLI pakt de map in zonder `.env*`, `.git` en geïnstalleerde packages, bouwt die en
  wacht tot de app live is. Zonder account deployt de CLI toch en toont die een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag de agent om de app op Figala online te zetten en geef hem `https://figala.dev/agents.md`.
- **Vanuit de template:** `figala templates deploy sveltekit --repo my-app`.

Figala bouwt met Railpack: dat herkent npm, pnpm, yarn of bun aan de lockfile, haalt de Node-versie uit `engines.node`
en voert `install` en `build` uit `package.json` uit.

## Configuratie

Deze `figala.toml` in de root van de repository is dezelfde die de template gebruikt:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

De health check (`health`) moet met 2xx antwoorden wanneer de app klaar is; tot dat moment wordt er geen verkeer naar de nieuwe versie omgezet.
## SvelteKit op Figala

- **De adapter:** `npm i -D @sveltejs/adapter-node`, geef hem daarna door aan de plugin in `vite.config.ts` (SvelteKit 3; in
  SvelteKit 2 hoort hij in `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  `adapter-auto` levert geen server op voor Figala, dus de build wordt voltooid zonder dat er iets is om te starten.
- **Poort en adres:** de gebouwde server leest `PORT` en luistert standaard op `0.0.0.0`; je hoeft niets in te stellen.
- **Form actions:** adapter-node haalt het adres uit de `host`-header en gaat uit van `https`, wat klopt achter de proxy van
  Figala. Zie je "Cross-site POST form submissions are forbidden", stel dan `ORIGIN` in op het volledige adres van de app.
- **Het health-pad:** een route die met 200 antwoordt, bijvoorbeeld `src/routes/health/+server.ts` met
  `export const GET = () => new Response("ok");`.
- **Een database:** voeg `[databases.db]` toe met `engine = "postgres"`, stel `DATABASE_URL = "${{db.DATABASE_URL}}"` in onder
  `[services.web.env]` en lees de variabele uit op de server. Migraties horen in `predeploy`.
- **Een statische site** (adapter-static) heeft geen server nodig: deploy die als [statische service](../figala-toml.md).

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen zoals `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project. Meer: [Variabelen en secrets](../variables.md).
- Een nieuwe variabele is een secret (gemaskeerd, wordt nooit meer getoond), tenzij de naam een publiek prefix heeft.
- `PUBLIC_`-variabelen worden ook aan de build meegegeven, dus als je er een wijzigt, is een nieuwe build nodig (het resultaat vermeldt dat).

## Hoelang het duurt

De template ging bij een koude build in minder dan 5 minuten live vanuit een map (287 seconden, 2026-11-19); latere builds hergebruiken de cache.

## Als het misgaat

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de adapter is nog `adapter-auto`, het `start`-commando ontbreekt of het health-pad bestaat niet.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
- De waarden waar elke app binnen moet passen (requestgrootte, buildgeheugen, de sandbox): [Limieten](../limits.md).
