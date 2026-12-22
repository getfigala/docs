---
description: Nuxt-App auf Figala bereitstellen: die getestete figala.toml, Runtime-Config, eine Datenbank, Variablen, Limits und was zu tun ist, wenn es fehlschlägt.
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Nuxt auf Figala bereitstellen

Figala betreibt Ihre Nuxt-App als Server in der EU, mit optionaler PostgreSQL-Datenbank, eigenen
Domains und E-Mail. Diese Anleitung wurde am 2026-11-19 mit Nuxt 4.6 geprüft.

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy` (die CLI packt den Ordner ohne `.env*`, `.git` und `node_modules`, führt den Build aus
  und wartet, bis die App live ist). Ohne Konto stellt sie die App trotzdem bereit und gibt einen Übernahme-Link aus.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  wird bereitgestellt, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy nuxt --repo my-app`.

Figala führt den Build mit Railpack aus: Railpack erkennt npm, pnpm, yarn oder bun am Lockfile, die Node-Version an `engines.node`,
und führt `install`, `build` und `start` aus `package.json` aus. Die App muss auf dem Port aus der Variablen `PORT` lauschen.

## Konfiguration

Eine optionale `figala.toml` im Stammverzeichnis des Repositorys beschreibt die Services, die Datenbank und die Variablen. Die folgende
ist die getestete Konfiguration der Vorlage:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

Nuxt führt den Build mit dem Standard-Preset `node-server` von Nitro aus; der Server ist `.output/server/index.mjs`. Er liest `PORT` und lauscht auf allen Interfaces; `HOST` ist optional (eine Nuxt-App ohne diese Variable ging am 2026-11-19 live, die Vorlage setzt sie trotzdem).

Der Health-Check (`health`) muss mit 2xx antworten, sobald die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeleitet.

## Nuxt auf Figala

- **Runtime-Config:** `runtimeConfig`-Werte lassen sich zur Laufzeit mit `NUXT_*`-Variablen überschreiben
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`); eine `NUXT_PUBLIC_`-Variable wird auch an den Build übergeben.
- **Eine Datenbank:** Fügen Sie `[databases.db]` (`engine = "postgres"`) hinzu und lesen Sie `process.env.DATABASE_URL` in Server-Routen
  (`server/api/*`), zum Beispiel mit Drizzle; Migrationen gehören in `predeploy`.
- **Das `postinstall`-Skript** (`nuxt prepare`) läuft wie gewohnt während des Builds.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen im Stil von `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts.
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), es sei denn, ihr Name hat ein öffentliches Präfix (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); Variablen mit öffentlichem Präfix sind auch zur Build-Zeit verfügbar, daher erfordert eine Änderung
  einen neuen Build (das Ergebnis weist darauf hin).

## Limits

- **Anfragen:** Der Body einer Anfrage darf höchstens 100 MB groß sein, und die Antwort muss innerhalb von 125 Sekunden beginnen (bedingt durch die Edge vor
  Figala). Streamen Sie lang laufende Arbeit oder führen Sie sie als Job aus (`figala job run`).
- **Build:** Jeder Build erhält 2 vCPU und 2 GiB Arbeitsspeicher. Ein sehr großer Build (ein großes Admin-Bundle, ein Monorepo) kann den Speicher aufbrauchen;
  der Fehler lautet dann `build.oom`. Machen Sie den Build schlanker oder teilen Sie ihn auf.
- **Sandbox:** Apps laufen unter gVisor. Rohes ICMP (ping) und Docker innerhalb der App sind nicht verfügbar.
- **Arbeitsspeicher:** Die Services eines Projekts teilen sich den Arbeitsspeicher des Tarifs (kostenloser Tarif: 512 MB für eine App). Legen Sie die Größe eines Services in
  `figala.toml` fest (`size = "1gb"`).

## Wie lange es dauert

Die Vorlage ging aus einem Ordner bei einem kalten Build in etwa 5.5 Minuten live (11-19).

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf `localhost` statt auf `0.0.0.0`, das `start`-Skript fehlt, der
  Health-Pfad existiert nicht, oder eine Build-Zeit-Variable fehlt.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
