---
description: Einen Nitro-Server auf Figala bereitstellen: die getestete figala.toml, eine Datenbank, Variablen, Limits und was zu tun ist, wenn etwas fehlschlägt.
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Nitro auf Figala bereitstellen

Figala betreibt Ihre Nitro-App als Server in der EU, mit optionaler PostgreSQL-Datenbank, eigenen
Domains und E-Mail. Diese Anleitung wurde am 2026-11-19 mit Nitro 2.13 geprüft.

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy` (die CLI packt den Ordner ohne `.env*`, `.git` und `node_modules`, führt den Build aus
  und wartet, bis die App live ist). Ohne Konto stellt sie trotzdem bereit und gibt einen Übernahme-Link für die App aus.
- **Aus GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy nitro --repo my-app`.

Figala baut mit Railpack: Dabei werden npm, pnpm, yarn oder bun anhand der Lockfile erkannt, die Node-Version anhand von `engines.node`,
und `install`, `build` und `start` aus `package.json` ausgeführt. Die App muss auf dem Port aus der Variable `PORT` lauschen.

## Konfiguration

Eine optionale `figala.toml` im Stammverzeichnis des Repositorys beschreibt die Services, die Datenbank und die Variablen. Die
folgende ist die getestete Konfiguration der Vorlage:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Ohne Preset baut Nitro für `node-server`; der Server ist `.output/server/index.mjs`. Er liest `PORT` und lauscht auf allen Schnittstellen; `HOST` ist optional (gemessen am 2026-11-19).

Der Health-Check (`health`) muss mit 2xx antworten, sobald die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeleitet.

## Nitro auf Figala

- **Kein Figala-Preset nötig:** Die Standardausgabe `node-server` ist genau das, was Figala ausführt.
- **Speicher:** Nitros `useStorage()` mit dem standardmäßigen Memory-Treiber gilt pro Instanz und geht bei einem Neustart verloren. Für Daten, die
  erhalten bleiben müssen, verwenden Sie die Datenbank des Projekts (`DATABASE_URL`), den Dateispeicher (`[buckets.<name>]` in `figala.toml`, die Variablen `S3_*`)
  oder einen Valkey-Service.
- **Geplante Aufgaben:** Bevorzugen Sie einen Cron-Service von Figala (`type = "cron"`, `schedule`, `command`) gegenüber Nitros prozessinternem
  Scheduler, wenn mehr als eine Instanz läuft (bei Business läuft ein Web-Service standardmäßig mit 2 Instanzen).

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Verweise im Stil von `${{db.DATABASE_URL}}` zeigen auf die
  Ressourcen des Projekts.
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), sofern ihr Name kein öffentliches Präfix hat (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); Variablen mit öffentlichem Präfix sind auch zur Build-Zeit verfügbar, deshalb erfordert eine Änderung
  an einer solchen Variable einen neuen Build (das Ergebnis weist darauf hin).

## Limits

- **Anfragen:** ein Request-Body höchstens 100 MB, und die Antwort muss innerhalb von 125 Sekunden beginnen (durch die Edge vor
  Figala). Streamen Sie lang laufende Arbeit oder führen Sie sie als Job aus (`figala job run`).
- **Build:** Jeder Build erhält 2 vCPU und 2 GiB Arbeitsspeicher. Einem sehr großen Build (ein großes Admin-Bundle, ein Monorepo) kann der Speicher ausgehen;
  der Fehler lautet dann `build.oom`. Machen Sie den Build schlanker oder teilen Sie ihn auf.
- **Sandbox:** Apps laufen unter gVisor. Raw-ICMP (ping) und Docker innerhalb der App sind nicht verfügbar.
- **Arbeitsspeicher:** Der Arbeitsspeicher des Tarifs wird von den Services eines Projekts geteilt (kostenloser Tarif: 512 MB für eine App). Legen Sie die Größe eines Services in
  `figala.toml` fest (`size = "1gb"`).

## Wie lange es dauert

Die Vorlage war aus einem Ordner bei einem kalten Build in etwa 4,5 Minuten live (11-19).

## Wenn etwas fehlschlägt

- `figala deploy --json` liefert die Ursache und eine Lösung; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf `localhost` statt auf `0.0.0.0`, das `start`-Skript fehlt, der
  Health-Check-Pfad existiert nicht, oder eine Variable für die Build-Zeit fehlt.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
