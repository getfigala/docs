---
description: Eine Astro-Site mit Server-Rendering auf Figala bereitstellen: der Node-Adapter, HOST, die getestete figala.toml, Limits und was zu tun ist, wenn es fehlschlägt.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Astro (Server-Rendering) auf Figala bereitstellen

Figala betreibt Ihre Astro-App als Server in der EU, mit einer optionalen PostgreSQL-Datenbank, eigenen
Domains und E-Mail. Diese Anleitung wurde mit Astro 7.4 am 2026-11-19 geprüft.

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy` (die CLI packt den Ordner ohne `.env*`, `.git` und `node_modules`, führt den Build aus
  und wartet, bis die App live ist). Ohne Konto stellt sie die App trotzdem bereit und gibt einen Übernahme-Link für die App aus.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  wird bereitgestellt, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy astro --repo my-app`.

Figala baut mit Railpack: Railpack erkennt npm, pnpm, yarn oder bun am Lockfile, die Node-Version an `engines.node`
und führt `install`, `build` und `start` aus der `package.json` aus. Die App muss auf dem Port aus der Variable `PORT` lauschen.

## Konfiguration

Eine optionale `figala.toml` im Stammverzeichnis des Repositorys beschreibt die Services, die Datenbank und die Variablen. Die
folgende ist die getestete Konfiguration der Vorlage:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Mit `output: 'server'` und `@astrojs/node` im Modus `standalone` ist der Server `dist/server/entry.mjs`; er liest `PORT` und `HOST`. Setzen Sie `HOST = "0.0.0.0"` (der Standalone-Server lauscht sonst auf dem Host aus `astro.config.mjs`, der standardmäßig von außerhalb des Containers nicht erreichbar ist).

Der Health-Check (`health`) muss mit 2xx antworten, sobald die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.

## Astro auf Figala

- **Der Adapter:** `@astrojs/node` mit `mode: 'standalone'` (siehe `astro.config.mjs`); diese Anleitung behandelt das
  Server-Rendering.
- **Variablen:** `PUBLIC_`-Variablen werden an den Build übergeben; die übrigen werden zur Laufzeit auf dem Server gelesen
  (`import.meta.env` / `process.env` im Servercode).
- **Eine Datenbank:** Fügen Sie `[databases.db]` hinzu und lesen Sie `process.env.DATABASE_URL` in Server-Endpunkten und Server Islands.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen im Stil von `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts.
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), es sei denn, ihr Name hat ein öffentliches Präfix (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); Variablen mit öffentlichem Präfix sind auch zur Build-Zeit verfügbar, daher erfordert eine Änderung
  einen neuen Build (das Ergebnis weist darauf hin).

## Limits

- **Anfragen:** Ein Request-Body darf höchstens 100 MB groß sein, und die Antwort muss innerhalb von 125 Sekunden beginnen (durch die Edge vor
  Figala). Streamen Sie lange Arbeiten oder führen Sie sie als Job aus (`figala job run`).
- **Build:** Jeder Build erhält 2 vCPU und 2 GiB Arbeitsspeicher. Einem sehr großen Build (ein großes Admin-Bundle, ein Monorepo) kann der Speicher ausgehen;
  der Fehler lautet dann `build.oom`. Verschlanken Sie den Build oder teilen Sie ihn auf.
- **Sandbox:** Apps laufen unter gVisor. Rohes ICMP (ping) und Docker innerhalb der App sind nicht verfügbar.
- **Arbeitsspeicher:** Der Arbeitsspeicher des Tarifs wird von den Services eines Projekts geteilt (kostenloser Tarif: 512 MB für eine App). Legen Sie die Größe eines Services in
  `figala.toml` fest (`size = "1gb"`).

## Wie lange es dauert

Die Vorlage war aus einem Ordner bei einem kalten Build in etwa 4.5 Minuten live (11-19).

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf `localhost` statt auf `0.0.0.0`, das `start`-Skript fehlt, der
  Health-Check-Pfad existiert nicht, oder eine Variable für die Build-Zeit fehlt.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
