---
description: Eine App mit React Router (Framework-Modus) auf Figala bereitstellen: die getestete figala.toml, eine Datenbank, Variablen, Limits und was zu tun ist, wenn es fehlschlägt.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# React Router (Framework-Modus) auf Figala bereitstellen

Figala betreibt Ihre App mit React Router als Server in der EU, mit optionaler PostgreSQL-Datenbank, eigenen
Domains und E-Mail. Diese Anleitung wurde am 2026-11-19 mit React Router 8.5 geprüft.

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy` (die CLI packt den Ordner ohne `.env*`, `.git` und `node_modules`, führt den Build aus
  und wartet, bis die App live ist). Ohne Konto stellt sie die App trotzdem bereit und gibt einen Übernahme-Link aus, mit dem Sie die App übernehmen.
- **Aus GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`). Jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy react-router --repo my-app`.

Figala baut mit Railpack: Railpack erkennt npm, pnpm, yarn oder bun anhand des Lockfiles, die Node-Version anhand von `engines.node`,
und führt `install`, `build` und `start` aus `package.json` aus. Die App muss auf dem Port lauschen, den die Variable `PORT` angibt.

## Konfiguration

Eine optionale `figala.toml` im Stammverzeichnis des Repositorys beschreibt die Services, die Datenbank und die Variablen. Die folgende
ist die getestete Konfiguration der Vorlage:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (das Standard-Skript `start`) liefert die serverseitig gerenderten Routen und die Client-Assets aus. Es liest `PORT` und `HOST`.

Der Health-Check (`health`) muss mit 2xx antworten, sobald die App bereit ist. Bis dahin wird kein Traffic auf die neue Version umgeschaltet.

## React Router auf Figala

- **Server-Rendering:** Behalten Sie `ssr: true` in `react-router.config.ts` bei. Loader und Actions laufen auf Figala.
- **Eine Health-Route:** Eine Resource Route ohne UI (`app/routes/health.ts`, die einen `loader` exportiert, der JSON zurückgibt) eignet sich
  gut als Health-Check. Tragen Sie sie in `app/routes.ts` ein.
- **Eine Datenbank:** Fügen Sie `[databases.db]` hinzu und lesen Sie `process.env.DATABASE_URL` in Loadern und Actions (reine Server-Module).

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP). Verweise im Stil von `${{db.DATABASE_URL}}` zeigen auf die
  Ressourcen des Projekts.
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), es sei denn, ihr Name hat ein öffentliches Präfix (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …). Variablen mit öffentlichem Präfix stehen auch zur Build-Zeit zur Verfügung, daher
  erfordert eine Änderung einen neuen Build (das Ergebnis weist darauf hin).

## Limits

- **Anfragen:** Ein Request-Body darf höchstens 100 MB groß sein, und die Antwort muss innerhalb von 125 Sekunden beginnen (die Edge vor
  Figala). Streamen Sie lange Arbeiten oder führen Sie sie als Job aus (`figala job run`).
- **Build:** Jeder Build erhält 2 vCPU und 2 GiB Arbeitsspeicher. Einem sehr großen Build (ein großes Admin-Bundle, ein Monorepo) kann der Speicher ausgehen;
  der Fehler lautet dann `build.oom`. Machen Sie den Build schlanker oder teilen Sie ihn auf.
- **Sandbox:** Apps laufen unter gVisor. Raw-ICMP (ping) und Docker innerhalb der App sind nicht verfügbar.
- **Arbeitsspeicher:** Der Arbeitsspeicher des Tarifs wird von den Services eines Projekts geteilt (kostenloser Tarif: 512 MB für eine App). Legen Sie die Größe eines Service in
  `figala.toml` fest (`size = "1gb"`).

## Wie lange es dauert

Die Vorlage war aus einem Ordner bei einem kalten Build in etwa 4 Minuten live (11-19).

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück. Ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf `localhost` statt auf `0.0.0.0`, das Skript `start` fehlt, der
  Health-Pfad existiert nicht, oder eine Variable für die Build-Zeit fehlt.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
