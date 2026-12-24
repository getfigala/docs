---
description: Een Express-app met PostgreSQL deployen op servers in de EU: de geteste figala.toml, migraties vóór elke release, de proxy-instelling, limieten en wat je doet als het misgaat.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Express (Node.js) deployen op Figala

Figala draait je Express-app als een continu draaiende Node-server in de EU, met een beheerde PostgreSQL-database, eigen domeinen
en e-mail. Deze handleiding is op 2026-12-24 gecontroleerd met Express 5.3 en pg 8.23 op Node 24. Dezelfde stappen werken voor Fastify,
Hono of een gewone `node:http`-server.

Het gratis abonnement draait één app met een eigen PostgreSQL zonder creditcard; de app gaat na 15 minuten zonder requests in slaapstand en wordt wakker bij
de volgende. Pro kost €12 per maand per project exclusief btw: geen slaapstand, een eigen domein, herstel naar elke seconde van de laatste 14 dagen
([prijzen](https://figala.dev/pricing.md)).

## Deployen

- **Vanuit je map:** `npx figala deploy`. De CLI pakt de map in zonder `.env*`, `.git` en geïnstalleerde packages, bouwt die en
  wacht tot de app live is. Zonder account deployt de CLI ook en toont dan een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag de agent om het project online te zetten op Figala en geef `https://figala.dev/agents.md` mee.
- **Vanuit de template:** `figala templates deploy express --repo my-app`.

Figala bouwt met Railpack: dat herkent npm, pnpm, yarn of bun aan de lockfile en de Node-versie aan `engines.node`,
en voert `install`, `build` (als die er is) en `start` uit `package.json` uit.

## Configuratie

Deze `figala.toml` in de root van de repository is het bestand dat wij hebben gedraaid:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` draait één keer per deployment met de nieuwe image, voordat het verkeer overschakelt; als het mislukt, blijft de oude versie
  het verkeer afhandelen. Zet je migratietool hier: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

De health check (`health`) moet met 2xx antwoorden zodra de app klaar is; tot dat moment gaat er geen verkeer naar de nieuwe versie.
## Express op Figala

- **Luister op de poort die Figala je geeft**, op elke interface:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Geen functions, geen cold start op Pro:** het proces blijft draaien, dus WebSockets, server-sent events, timers en in-memory caches
  werken zoals op je eigen machine. Op het gratis abonnement gaat de app na 15 minuten zonder requests in slaapstand.
- **TypeScript:** voeg een `build`-script toe (`tsc`) en start de output (`node dist/server.js`).
- **Achtergrondwerk:** een tweede service met een eigen `start` (bijvoorbeeld `node worker.js`) in dezelfde `figala.toml` (vanaf het
  Pro-abonnement), of een `cron`-service.
- **Het adres van de bezoeker** staat in de header `cf-connecting-ip`; de eerste waarde van `x-forwarded-for` kan vervalst zijn.
- **Geüploade bestanden** blijven na een deployment niet op de schijf van de app staan: gebruik [bestandsopslag](../storage.md) of een volume.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de vorm `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project. Meer: [Variabelen en secrets](../variables.md).
- Een nieuwe variabele is een secret (gemaskeerd, wordt nooit meer getoond), tenzij de naam een publiek prefix heeft.

## Hoe lang het duurt

Onze testapp ging op 2026-12-24 in 4 minuten en 26 seconden van `figala deploy` naar een live adres, bij de eerste Node-build van het project.
Latere builds hergebruiken de geïnstalleerde packages.

## Als het misgaat

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de app luistert op `localhost` of op een vaste poort in plaats van `PORT`, het `start`-script ontbreekt, of een package dat de
  server nodig heeft staat alleen in `devDependencies`.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
- De waarden waar elke app binnen moet blijven (requestgrootte, buildgeheugen, de sandbox): [Limieten](../limits.md).
