---
description: Deploy een Next.js-app op Figala met PostgreSQL en Drizzle: de geteste figala.toml, migraties, variabelen, limieten en wat je doet als het mislukt.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Next.js deployen op Figala

Figala draait je Next.js-app als server in de EU, met een optionele PostgreSQL-database, eigen
domeinen en e-mail. Deze handleiding is gecontroleerd met Next.js 16.4 op 2026-11-19.

## Deployen

- **Vanuit je map:** `npx figala deploy` (de CLI verpakt de map zonder `.env*`, `.git` en `node_modules`, bouwt
  en wacht tot de app live is). Zonder account deployt de CLI toch en geeft een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag je agent om de app op Figala online te zetten en geef hem `https://figala.dev/agents.md`.
- **Vanuit de template:** `figala templates deploy nextjs --repo my-app` maakt je repository aan uit de template Next.js + Drizzle.

Figala bouwt met Railpack: dat leidt npm, pnpm, yarn of bun af uit de lockfile en de Node-versie uit `engines.node`,
en draait `install`, `build` en `start` uit `package.json`. De app moet luisteren op de variabele `PORT`.

## Configuratie

Een optionele `figala.toml` in de root van de repository beschrijft de services, de database en de variabelen. Het bestand
hieronder is de geteste configuratie van de template:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`next start` (het standaardscript `start`) luistert op `PORT`; `output: "standalone"` is niet nodig.

De health check (`health`) moet met 2xx antwoorden zodra de app klaar is; tot dan gaat er geen verkeer naar de nieuwe versie.

## Next.js op Figala

- **Server Actions en deployments:** Figala zet `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` één keer per service (dezelfde in
  elke build) en `NEXT_DEPLOYMENT_ID` per build, zodat Server Actions blijven werken over deployments en instanties heen.
- **Dynamische rendering:** Next.js 16 rendert standaard statisch. Een pagina die de database leest op het moment van het verzoek, moet
  dat expliciet inschakelen, bijvoorbeeld met `await connection()` uit `next/server` vóór de query; anders leest de build de
  database één keer.
- **Afbeeldingen:** `next/image` optimaliseert op de server (met sharp); de geoptimaliseerde afbeeldingen tellen mee voor het geheugen en
  de tijdelijke opslag van de app.
- **ISR met meer dan één instantie:** de standaardcache is per instantie. Met `replicas > 1` (op Business is de standaard
  2) gebruik je een gedeelde cache (een Valkey-service en een cache handler), of stel je `replicas = 1` in.
- **Migraties:** zet ze in `predeploy` (`npm run db:migrate` met Drizzle, `npx prisma migrate deploy` met Prisma):
  ze draaien één keer per deployment, met de nieuwe image, voordat het verkeer overschakelt; als ze mislukken, blijft de oude versie
  het verkeer afhandelen.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de stijl van `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project.
- Een nieuwe variabele is een secret (gemaskeerd, nooit meer getoond), tenzij de naam een publiek prefix heeft (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabelen met een publiek prefix zijn ook beschikbaar tijdens de build, dus als je er een wijzigt,
  is een nieuwe build nodig (dat staat in het resultaat).

## Limieten

- **Verzoeken:** de body van één verzoek is maximaal 100 MB, en het antwoord moet binnen 125 seconden beginnen (de edge vóór
  Figala). Stream langdurig werk, of voer het uit als job (`figala job run`).
- **Build:** elke build krijgt 2 vCPU en 2 GiB geheugen. Een heel grote build (een grote admin-bundle, een monorepo) kan zonder geheugen komen te zitten;
  de fout meldt `build.oom`. Maak de build lichter of splits hem op.
- **Sandbox:** apps draaien onder gVisor. Raw ICMP (ping) en Docker binnen de app zijn niet beschikbaar.
- **Geheugen:** het geheugen van het abonnement wordt gedeeld door de services van een project (gratis abonnement: 512 MB voor één app). Stel de grootte van een service in
  `figala.toml` in (`size = "1gb"`).

## Hoe lang het duurt

De template (Next.js 16 + Drizzle + PostgreSQL) ging vanuit een map in 6 minuten live bij een koude build (11-19); latere builds hergebruiken de cache.

## Als het mislukt

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de app luistert op `localhost` in plaats van `0.0.0.0`, het script `start` ontbreekt, het
  pad van de health check bestaat niet, of er ontbreekt een variabele die tijdens de build nodig is.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
