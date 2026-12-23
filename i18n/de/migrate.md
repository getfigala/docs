---
description: Eine App von Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt oder Val Town zu Figala umziehen: der Kompatibilitätsbericht mit dem Ersatz für jeden Befund, die Variablen, die Postgres-Datenbank mit Prüfung der Zeilenzahlen, die figala.app-Adresse und die Umstellung der Domain.
nav: Von einer anderen Plattform migrieren
updated: 2026-12-23
source: migrate.md
source_hash: 1c3519169a3d260d
translation: machine
---
# Von einer anderen Plattform migrieren

Eine Migration besteht aus sechs Schritten. Die alte Plattform bedient Ihre Nutzer bis zum letzten Schritt weiter:

1. Wählen Sie die Quellplattform und das Repository.
2. Lesen Sie den **Kompatibilitätsbericht**: was im Code an die alte Plattform gebunden ist, mit dem Ersatz auf Figala.
3. Fügen Sie die Variablen ein.
4. Kopieren Sie die Postgres-Datenbank. Figala vergleicht die Zeilenzahl jeder Tabelle.
5. Prüfen Sie die App unter ihrer Figala-Adresse.
6. Stellen Sie die Domain um, erst nach Ihrer Freigabe.

Im Dashboard ist das die Seite **Migration** Ihrer Organisation (Erste Schritte → Per Migration). Alles
Folgende funktioniert auch mit der [API](/docs/api), sodass ein Agent dasselbe tun kann.

## Der Kompatibilitätsbericht

Figala liest das Repository und listet auf, was außerhalb der alten Plattform nicht auf dieselbe Weise funktioniert. Jeder Befund enthält
das Muster, die Dateien und den Ersatz:

| Befund | Ersatz auf Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Das Paket `pg` mit `DATABASE_URL`, eine Valkey-Datenbank mit `REDIS_URL`, Dateispeicher mit einem beliebigen S3-Client |
| `@vercel/analytics`, `@vercel/speed-insights` | Sie messen nur auf Vercel: Entfernen Sie sie oder stellen Sie die Umami-Vorlage bereit |
| `export const runtime = 'edge'` | Löschen Sie die Zeile: Figala führt Node aus, die Route funktioniert genauso |
| Redirects, Rewrites und Header in `vercel.json` | Die eigenen Mittel des Frameworks (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Crons in `vercel.json` | Ein Cron-Service in `figala.toml` |
| Funktionen in `api/` (Vercel, ohne Next.js), `netlify/functions/` | Routen der App oder ein separater Service |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; das Formular verarbeitet die App, die E-Mail wird mit [App-E-Mail](/docs/email) gesendet |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Services und Datenbanken in [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Wird für Sie in `figala.toml` umgewandelt: [Aus einer Docker-Compose-Datei bereitstellen](/docs/docker-compose) |
| `process.env.VERCEL_URL` und andere Plattformvariablen | Ihre eigene Variable oder die Adresse des Service |

Starten Sie einen Bericht aus einem Repository in der GitHub-Installation Ihrer Organisation (Figala liest es nur):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Oder senden Sie die Dateien selbst (`files`: Pfad → Inhalt, höchstens 300 Dateien und 2 MB), zum Beispiel aus einem lokalen Ordner,
der nicht auf GitHub liegt. Sie können den Bericht jederzeit mit `GET /v1/imports/{id}/report` erneut lesen; die Befunde stehen in
`findings`, jeweils mit `id`, `rule`, `severity` (`warning` oder `info`), `pattern`, `files` und `replacement` (auf Englisch;
das Dashboard zeigt es in Ihrer Sprache an).

## Variablen

Fügen Sie die `.env` der alten Plattform mit `POST /v1/imports/{id}/variables` in einen Service ein
(`{"service_id": "…", "env": "KEY=value\n…"}`). Jeder Wert wird als Secret gespeichert. Die eigenen Variablen der alten Plattform
werden übersprungen: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` und
`FIGALA_*`. Die Antwort listet die Schlüssel auf, niemals die Werte. Das nächste Deployment startet mit ihnen.

## Datenbank

Figala kopiert eine Postgres-Datenbank mit `pg_dump` und `pg_restore` in eine Postgres-Datenbank des Projekts:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Das Ziel muss bereit sein. Tabellen mit denselben Namen werden dort ersetzt, kopieren Sie also in eine frische Datenbank.
- Das Schema, die Daten, die Sequenzen, die Indizes, die Views und die Constraints werden übernommen. Eigentümer und Berechtigungen (Grants) nicht:
  Alles gehört dem eigenen Benutzer der Datenbank.
- Wenn die Quelle Erweiterungen verwendet, aktivieren Sie diese zuerst im Ziel ([Datenbanken](/docs/databases)).
- Die alte Datenbank muss Verbindungen aus dem Internet mit einem Passwort annehmen (die meisten Anbieter haben dafür einen
  Verbindungsstring).
- Der Import läuft im Hintergrund. `GET /v1/imports/{id}` zeigt `database.status`: `queued`, `running`, danach `done`
  mit der Anzahl der Tabellen und Zeilen auf beiden Seiten oder `failed` mit dem Fehler. Eine Tabelle mit abweichender Zeilenzahl wird
  aufgelistet, und der Import gilt als fehlgeschlagen.
- Der Verbindungsstring wird verschlüsselt gespeichert und gelöscht, wenn der Import endet.

MariaDB, Valkey und andere Datenbanken werden nicht auf diese Weise kopiert: Exportieren Sie beim alten Anbieter und importieren Sie mit den
eigenen Werkzeugen der Datenbank.

## Zuerst die figala.app-Adresse, dann die Domain

Die App läuft unter ihrer Figala-Adresse (`<service>--<project>.figala.app`), während die alte Plattform die Domain weiter bedient.
Wenn dort alles funktioniert, fügen Sie die Domain zum Service hinzu und ändern Sie die Einträge, wie unter
[Eigene Domains](/docs/domains) beschrieben. Bis Sie das tun, wird nichts umgestellt.

## Von Val Town

Val Town führt Vals ab dem 10. Januar 2027 nicht mehr aus; der Code ist seit dem 10. Dezember 2026 schreibgeschützt
([Ankündigung](https://blog.val.town/winding-down), 10. November 2026). Ein Val zieht als kleine Deno- oder Node-App zu Figala
um. Der Handler bleibt, wie er ist; neu ist nur die Zeile, die ihn ausliefert.

**1. Den Code holen.** Klonen Sie jedes Val mit der `vt`-CLI von Val Town (`deno install -grAf jsr:@valtown/vt`, dann `vt clone <val>`)
oder verwenden Sie die GitHub-Synchronisierung von Val Town. Importe von `https://esm.town/v/…` werden von Val Town geladen und funktionieren nach dessen Abschaltung nicht mehr: Kopieren Sie diese Dateien
in das Projekt.

**2. Den HTTP-Handler ausliefern.** Die HTTP-Datei eines Vals exportiert eine Funktion von `Request` nach `Response` (eine Hono-App exportiert
`app.fetch`). Legen Sie daneben `main.ts` an sowie eine `deno.json` mit einem Start-Task:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importe mit `npm:` und `jsr:` funktionieren wie auf Val Town. Stellen Sie den Ordner mit `figala deploy` (oder dem Upload im Dashboard) bereit; der
Build erkennt die `deno.json`. Val Town selbst empfiehlt auf lange Sicht Node, weil auch das eigene Hosting von Deno
eingestellt wird: Derselbe Handler läuft auf Node mit `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Was die Standardbibliothek von Val Town ersetzt:**

| Auf Val Town | Auf Figala |
|---|---|
| `std/sqlite` (libSQL) | eine [Postgres-Datenbank](/docs/databases), mit einem für Postgres umgeschriebenen Schema (ein SQLite-Dump lässt sich nicht unverändert in Postgres laden); oder das Paket `@libsql/client` mit einer SQLite-Datei auf einem [Volume](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [Dateispeicher](/docs/storage) mit einem beliebigen S3-Client |
| `std/email` (Senden) | [App-E-Mail](/docs/email) über SMTP; für den Empfang von E-Mails unter einer Adresse (`@valtown.email`) gibt es auf Figala keine Entsprechung |
| Cron-Vals | ein `cron`-Service in [`figala.toml`](/docs/figala-toml): Der Zeitplan ist in UTC, wie auf Val Town; rufen Sie den Handler aus dem Befehl auf und speichern Sie `lastRunAt` selbst, falls das Val es verwendet hat |
| Umgebungsvariablen | [Variablen](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` liest sie |

**4. Die Adresse.** Eine `*.val.run`-Adresse kann nicht mehr auf ein anderes Ziel gerichtet werden (die Weiterleitungen von Val Town konnten bis zum
10. Dezember 2026 eingerichtet werden). Webhooks und Links, die sie verwenden, brauchen die neue Adresse; eine eigene Domain zieht um, wie unter
[Eigene Domains](/docs/domains) beschrieben. Im kostenlosen Tarif geht die App nach 15 Minuten ohne Anfragen in den Ruhezustand und wacht bei
der nächsten Anfrage auf.

## Migrationsguthaben

Laden Sie die letzte Rechnung des alten Anbieters (PDF, höchstens 5 MB) mit `PUT /v1/imports/{id}/invoice` hoch
(`content-type: application/pdf`, Rolle für Inhaber oder Abrechnung). Nachdem ein Figala-Admin sie genehmigt hat, erhalten Sie zwei Monatsgebühren als
Guthaben: bei einem Monatstarif 100 % Rabatt für zwei Monate, bei einem Jahrestarif die Gebühren von zwei Monaten als Guthaben auf dem Konto. Das gilt einmal pro
Organisation.

## Mit einem Agenten

Geben Sie Ihrem Agenten den Bericht und diese Seite, zum Beispiel: „Lies figala.dev/docs/migrate und nimm die Änderungen aus dem Figala-Kompatibilitätsbericht
in diesem Repository vor; der Bericht ist `GET /v1/imports/<id>/report`.“ Im Dashboard steht dieser Satz
zum Kopieren bereit. Die Umstellung der Domain bleibt bei Ihnen.
