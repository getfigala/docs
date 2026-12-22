---
description: Eine Next.js-App auf Figala mit PostgreSQL und Drizzle bereitstellen: die getestete figala.toml, Migrationen, Variablen, Limits und was bei einem Fehlschlag zu tun ist.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Next.js auf Figala bereitstellen

Figala betreibt Ihre Next.js-App als Server in der EU, optional mit einer PostgreSQL-Datenbank, eigenen
Domains und E-Mail. Diese Anleitung wurde am 2026-11-19 mit Next.js 16.4 geprüft.

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy` (die CLI packt den Ordner ohne `.env*`, `.git` und `node_modules`, führt den Build aus
  und wartet, bis die App live ist). Ohne Konto stellt die CLI die App trotzdem bereit und gibt einen Übernahme-Link für die App aus.
- **Aus GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy nextjs --repo my-app` erstellt Ihr Repository aus der Vorlage Next.js + Drizzle.

Figala erstellt den Build mit Railpack: Es erkennt npm, pnpm, yarn oder bun anhand des Lockfiles, die Node-Version anhand von `engines.node`,
und führt `install`, `build` und `start` aus `package.json` aus. Die App muss auf dem Port aus der Variablen `PORT` lauschen.

## Konfiguration

Eine optionale `figala.toml` im Stammverzeichnis des Repositorys beschreibt die Services, die Datenbank und die Variablen. Die folgende
Datei ist die getestete Konfiguration der Vorlage:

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

`next start` (das Standardskript `start`) lauscht auf `PORT`; `output: "standalone"` ist nicht nötig.

Der Health-Check (`health`) muss mit 2xx antworten, sobald die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.

## Next.js auf Figala

- **Server Actions und Deployments:** Figala setzt `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` einmal pro Service (in
  jedem Build derselbe Wert) und `NEXT_DEPLOYMENT_ID` pro Build, sodass Server Actions über Deployments und Instanzen hinweg weiterhin funktionieren.
- **Dynamisches Rendering:** Next.js 16 rendert standardmäßig statisch. Eine Seite, die die Datenbank zum Zeitpunkt der Anfrage liest, muss
  dynamisches Rendering explizit aktivieren, zum Beispiel mit `await connection()` aus `next/server` vor der Abfrage; andernfalls liest der Build die
  Datenbank einmal aus.
- **Bilder:** `next/image` optimiert auf dem Server (mit sharp); die optimierten Bilder werden auf den Arbeitsspeicher und
  den temporären Speicher der App angerechnet.
- **ISR mit mehr als einer Instanz:** Der Standard-Cache gilt pro Instanz. Verwenden Sie bei `replicas > 1` (im Tarif Business ist der Standardwert
  2) einen gemeinsamen Cache (einen Valkey-Service und einen Cache-Handler), oder setzen Sie `replicas = 1`.
- **Migrationen:** Tragen Sie sie in `predeploy` ein (`npm run db:migrate` mit Drizzle, `npx prisma migrate deploy` mit Prisma):
  Sie laufen einmal pro Deployment mit dem neuen Image, bevor der Traffic umgeschaltet wird; schlagen sie fehl, bleibt die alte Version
  live.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Verweise im Stil von `${{db.DATABASE_URL}}` zeigen auf die
  Ressourcen des Projekts.
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), es sei denn, ihr Name hat ein öffentliches Präfix (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); Variablen mit öffentlichem Präfix sind auch zur Build-Zeit verfügbar, daher erfordert die Änderung einer solchen Variablen
  einen neuen Build (das Ergebnis weist darauf hin).

## Limits

- **Anfragen:** Ein Request-Body darf höchstens 100 MB groß sein, und die Antwort muss innerhalb von 125 Sekunden beginnen (die Edge vor
  Figala). Streamen Sie lang laufende Arbeit, oder führen Sie sie als Job aus (`figala job run`).
- **Build:** Jeder Build erhält 2 vCPU und 2 GiB Arbeitsspeicher. Einem sehr großen Build (ein großes Admin-Bundle, ein Monorepo) kann der Speicher ausgehen;
  der Fehler meldet dann `build.oom`. Machen Sie den Build schlanker, oder teilen Sie ihn auf.
- **Sandbox:** Apps laufen unter gVisor. Raw-ICMP (ping) und Docker innerhalb der App sind nicht verfügbar.
- **Arbeitsspeicher:** Der Arbeitsspeicher des Tarifs wird von den Services eines Projekts gemeinsam genutzt (kostenloser Tarif: 512 MB für eine App). Legen Sie die Größe eines Services in
  `figala.toml` fest (`size = "1gb"`).

## Wie lange es dauert

Die Vorlage (Next.js 16 + Drizzle + PostgreSQL) war aus einem Ordner bei einem Build ohne Cache in 6 Minuten live (11-19); spätere Builds verwenden den Cache wieder.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf `localhost` statt auf `0.0.0.0`, das Skript `start` fehlt, der
  Health-Check-Pfad existiert nicht, oder eine Variable für die Build-Zeit fehlt.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
