---
description: Eine Express-App mit PostgreSQL auf Servern in der EU bereitstellen: die getestete figala.toml, Migrationen vor jedem Release, die Proxy-Einstellung, Limits und was zu tun ist, wenn es fehlschlägt.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Express (Node.js) auf Figala bereitstellen

Figala führt Ihre Express-App als dauerhaft laufenden Node-Server in der EU aus, mit einer verwalteten PostgreSQL-Datenbank, eigenen Domains
und E-Mail. Diese Anleitung wurde am 2026-12-24 mit Express 5.3 und pg 8.23 auf Node 24 geprüft. Dieselben Schritte funktionieren für Fastify,
Hono oder einen einfachen `node:http`-Server.

Im kostenlosen Tarif läuft eine App mit eigenem PostgreSQL ohne Karte; die App geht nach 15 Minuten ohne Anfragen in den Ruhezustand und wacht bei
der nächsten Anfrage auf. Pro kostet 12 € pro Monat und Projekt ohne MwSt.: kein Ruhezustand, eine eigene Domain, Wiederherstellung auf jede Sekunde der letzten 14 Tage
([Preise](https://figala.dev/pricing.md)).

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy`. Die CLI packt den Ordner ohne `.env*`, `.git` und installierte Pakete, baut ihn und
  wartet, bis die App live ist. Ohne Konto stellt sie die App trotzdem bereit und gibt einen Link aus, mit dem Sie die App übernehmen können.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy express --repo my-app`.

Figala baut mit Railpack: Es erkennt npm, pnpm, yarn oder bun anhand der Lockfile, die Node-Version anhand von `engines.node`
und führt `install`, `build` (falls vorhanden) und `start` aus `package.json` aus.

## Konfiguration

Diese `figala.toml` im Stammverzeichnis des Repositorys ist die, die wir ausgeführt haben:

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

- `predeploy` läuft einmal pro Deployment mit dem neuen Image, bevor der Traffic umgeschaltet wird; schlägt es fehl, bedient die alte Version
  weiterhin die Anfragen. Tragen Sie hier Ihr Migrationswerkzeug ein: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

Der Health-Check (`health`) muss mit 2xx antworten, wenn die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.
## Express auf Figala

- **Lauschen Sie auf dem Port, den Figala Ihnen vorgibt**, auf allen Schnittstellen:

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

- **Keine Functions, kein Kaltstart mit Pro:** Der Prozess läuft dauerhaft, daher funktionieren WebSockets, Server-Sent Events, Timer und In-Memory-Caches
  wie auf Ihrem Rechner. Im kostenlosen Tarif geht die App nach 15 Minuten ohne Anfragen in den Ruhezustand.
- **TypeScript:** Fügen Sie ein `build`-Skript (`tsc`) hinzu und starten Sie die Ausgabe (`node dist/server.js`).
- **Hintergrundarbeit:** ein zweiter Service mit eigenem `start` (zum Beispiel `node worker.js`) in derselben `figala.toml` (ab dem Tarif
  Pro) oder ein `cron`-Service.
- **Die Adresse des Besuchers** steht im Header `cf-connecting-ip`; der erste Eintrag von `x-forwarded-for` kann gefälscht werden.
- **Hochgeladene Dateien** bleiben nach einem Deployment nicht auf der Festplatte der App erhalten: Verwenden Sie den [Dateispeicher](../storage.md) oder ein Volume.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen nach dem Muster `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts. Mehr dazu: [Variablen und Secrets](../variables.md).
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), sofern ihr Name kein öffentliches Präfix hat.

## Wie lange es dauert

Unsere Test-App brauchte am 2026-12-24 von `figala deploy` bis zu einer live erreichbaren Adresse 4 Minuten 26 Sekunden; es war der erste Node-Build des Projekts.
Spätere Builds verwenden die installierten Pakete wieder.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf `localhost` oder auf einem festen Port statt auf `PORT`, das `start`-Skript fehlt oder ein Paket, das der
  Server benötigt, steht nur in `devDependencies`.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
- Die Werte, die jede App einhalten muss (Anfragegröße, Build-Arbeitsspeicher, die Sandbox): [Limits](../limits.md).
