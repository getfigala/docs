---
description: Ein Val vor dem 10. Januar 2027 von Val Town zu Figala umziehen: den Code holen, den HTTP-Handler mit Deno oder Node ausliefern, std/sqlite, std/blob und std/email ersetzen, Cron-Vals in Cron-Services umwandeln.
nav: Von Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Von Val Town migrieren

Val Town führt ab dem 10. Januar 2027 keine Vals mehr aus; der Code ist seit dem 10. Dezember 2026 schreibgeschützt
([Ankündigung](https://blog.val.town/winding-down), 10. November 2026). Ein Val zieht als kleine Deno- oder Node-App
zu Figala um. Der Handler bleibt, wie er ist; neu ist nur die Zeile, die ihn ausliefert.

## 1. Den Code holen

Klonen Sie jedes Val mit der CLI `vt` von Val Town (`deno install -grAf jsr:@valtown/vt`, dann `vt clone <val>`),
oder verwenden Sie die GitHub-Synchronisierung von Val Town. Importe von `https://esm.town/v/…` werden von Val Town geladen und funktionieren nach dessen Abschaltung nicht mehr: Kopieren Sie diese Dateien
in das Projekt.

## 2. Den HTTP-Handler ausliefern

Die HTTP-Datei eines Vals exportiert eine Funktion von `Request` nach `Response` (eine Hono-App exportiert
`app.fetch`). Legen Sie daneben `main.ts` an sowie eine `deno.json` mit einem Start-Task:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importe mit `npm:` und `jsr:` funktionieren wie bei Val Town. Stellen Sie den Ordner mit `figala deploy` bereit (oder über den Upload im Dashboard); der
Build erkennt die `deno.json`. Val Town selbst empfiehlt auf lange Sicht Node: Das Deno-Team pflegt die Laufzeitumgebung bis Oktober 2027 und stellt
danach die eigene Entwicklung ein, während Deno Open Source bleibt ([Ankündigung](https://deno.com/blog/cloudflare)). Derselbe Handler läuft auf Node mit
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Die Standardbibliothek von Val Town ersetzen

| Bei Val Town | Bei Figala |
|---|---|
| `std/sqlite` (libSQL) | eine [Postgres-Datenbank](../databases.md), wobei das Schema für Postgres umgeschrieben wird (ein SQLite-Dump lässt sich nicht unverändert in Postgres laden); oder das Paket `@libsql/client` mit einer SQLite-Datei auf einem [Volume](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [Dateispeicher](../storage.md) mit einem beliebigen S3-Client |
| `std/email` (Versand) | [App-E-Mail](../email.md) über SMTP; für den Empfang von E-Mails unter einer Adresse (`@valtown.email`) gibt es bei Figala keine Entsprechung |
| Cron-Vals | ein `cron`-Service in [`figala.toml`](../figala-toml.md): Der Zeitplan gilt in UTC, wie bei Val Town; rufen Sie den Handler aus dem Befehl auf und speichern Sie `lastRunAt` selbst, falls das Val es verwendet hat |
| Umgebungsvariablen | [Variablen](../variables.md) (`figala env set KEY=value`); `Deno.env.get` liest sie |

## 4. Die Adresse umziehen

Eine Adresse unter `*.val.run` lässt sich nicht mehr auf ein anderes Ziel richten (die Weiterleitungen von Val Town konnten bis zum
10. Dezember 2026 eingerichtet werden). Webhooks und Links, die sie verwenden, benötigen die neue Adresse; eine eigene Domain ziehen Sie um, wie unter
[Eigene Domains](../domains.md) beschrieben. Im kostenlosen Tarif geht die App nach 15 Minuten ohne Anfragen in den Ruhezustand und wird bei der
nächsten Anfrage wieder aktiv.

## Mit einem KI-Agenten

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agenten ein, und zwar im Ordner des geklonten Vals:

<!-- prompt -->

> Zieh dieses Val von Val Town zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/val-town.md. Behalte den
> Handler bei, füge die Datei, die ihn ausliefert, und figala.toml hinzu, stelle die App bereit und sag mir, welche Adressen geändert werden müssen.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [Val Town wird eingestellt](https://blog.val.town/winding-down) (10. November 2026), mit den Terminen
- [SQLite in der Standardbibliothek von Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [Deno schließt sich Cloudflare an](https://deno.com/blog/cloudflare) (9. Oktober 2026), zur Zukunft der Laufzeitumgebung
