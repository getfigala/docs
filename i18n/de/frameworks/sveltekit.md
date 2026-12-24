---
description: Eine SvelteKit-App mit Server-Rendering auf Servern in der EU bereitstellen: adapter-node, die getestete figala.toml, Form Actions hinter dem Proxy, eine PostgreSQL-Datenbank, Limits und was zu tun ist, wenn es fehlschlägt.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# SvelteKit auf Figala bereitstellen

Figala führt Ihre SvelteKit-App als Node-Server in der EU aus, optional mit PostgreSQL-Datenbank, eigenen Domains und E-Mail.
Diese Anleitung wurde am 2026-11-19 mit SvelteKit 3.3 und adapter-node 6 auf Node 24 geprüft.

Im kostenlosen Tarif läuft eine App mit eigener PostgreSQL-Datenbank ohne Karte; die App geht nach 15 Minuten ohne Anfragen in den Ruhezustand und wacht bei
der nächsten Anfrage wieder auf. Pro kostet 12 € pro Monat und Projekt ohne MwSt.: kein Ruhezustand, eine eigene Domain, Wiederherstellung auf jede Sekunde der letzten 14 Tage
([Preise](https://figala.dev/pricing.md)).

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy`. Die CLI packt den Ordner ohne `.env*`, `.git` und installierte Pakete, baut ihn und
  wartet, bis die App live ist. Ohne Konto stellt sie die App trotzdem bereit und gibt einen Link aus, über den Sie die App übernehmen können.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy sveltekit --repo my-app`.

Figala baut mit Railpack: Es erkennt npm, pnpm, yarn oder bun an der Lockfile, die Node-Version an `engines.node`
und führt `install` und `build` aus `package.json` aus.

## Konfiguration

Diese `figala.toml` im Stammverzeichnis des Repositorys ist diejenige, die die Vorlage verwendet:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

Der Health-Check (`health`) muss mit 2xx antworten, wenn die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeleitet.
## SvelteKit auf Figala

- **Der Adapter:** `npm i -D @sveltejs/adapter-node`, übergeben Sie ihn dann dem Plugin in `vite.config.ts` (SvelteKit 3; in
  SvelteKit 2 gehört er in `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  `adapter-auto` erzeugt keinen Server für Figala, der Build wird also abgeschlossen, ohne dass es etwas zu starten gibt.
- **Port und Adresse:** Der gebaute Server liest `PORT` und lauscht standardmäßig auf `0.0.0.0`; Sie müssen nichts einstellen.
- **Form Actions:** adapter-node übernimmt die Adresse aus dem Header `host` und geht von `https` aus, was hinter dem Proxy von Figala
  richtig ist. Wenn Sie „Cross-site POST form submissions are forbidden“ sehen, setzen Sie `ORIGIN` auf die vollständige Adresse der App.
- **Der Health-Pfad:** eine Route, die mit 200 antwortet, zum Beispiel `src/routes/health/+server.ts` mit
  `export const GET = () => new Response("ok");`.
- **Eine Datenbank:** Fügen Sie `[databases.db]` mit `engine = "postgres"` hinzu, setzen Sie `DATABASE_URL = "${{db.DATABASE_URL}}"` unter
  `[services.web.env]` und lesen Sie die Variable auf dem Server aus. Migrationen gehören in `predeploy`.
- **Eine statische Website** (adapter-static) braucht keinen Server: Stellen Sie sie als [statischen Service](../figala-toml.md) bereit.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen in der Form `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts. Mehr dazu: [Variablen und Secrets](../variables.md).
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), sofern ihr Name kein öffentliches Präfix hat.
- `PUBLIC_`-Variablen werden auch an den Build übergeben, daher erfordert eine Änderung einen neuen Build (das Ergebnis weist darauf hin).

## Wie lange es dauert

Die Vorlage war aus einem Ordner bei einem Build ohne Cache in unter 5 Minuten live (287 Sekunden, 2026-11-19); spätere Builds verwenden den Cache wieder.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Der Adapter ist noch `adapter-auto`, der `start`-Befehl fehlt oder der Health-Pfad existiert nicht.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
- Die Werte, die jede App einhalten muss (Anfragegröße, Build-Speicher, die Sandbox): [Limits](../limits.md).
