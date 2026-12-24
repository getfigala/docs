---
description: Ziehen Sie mit einer App von Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable oder Bolt zu Figala um: eine Anleitung pro Plattform, der Kompatibilitätsbericht, die Variablen, die Postgres-Datenbank mit Prüfung der Zeilenanzahl und die Umstellung der Domain.
nav: Von einer anderen Plattform migrieren
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Von einer anderen Plattform migrieren

Eine Migration besteht aus sechs Schritten. Bis zum letzten Schritt bedient die alte Plattform weiterhin Ihre Benutzer:

1. Wählen Sie die Quellplattform und das Repository aus.
2. Lesen Sie den **Kompatibilitätsbericht**: Er zeigt, was im Code an die alte Plattform gebunden ist, mit dem Ersatz auf Figala.
3. Fügen Sie die Variablen ein.
4. Kopieren Sie die Postgres-Datenbank. Figala vergleicht die Zeilenanzahl jeder Tabelle.
5. Prüfen Sie die App unter ihrer Figala-Adresse.
6. Stellen Sie die Domain um, erst nachdem Sie dies freigegeben haben.

Im Dashboard ist dies die Seite **Migration** Ihrer Organisation (Erste Schritte → Per Migration). Alles
Folgende funktioniert auch mit der [API](/docs/api), sodass ein Agent dasselbe tun kann.

## Eine Anleitung pro Plattform

Jede Anleitung ordnet die Konfiguration der alten Plattform Zeile für Zeile `figala.toml` zu, erklärt, wie Sie die Variablen und die Datenbank
exportieren, und führt auf, was auf Figala anders ist oder fehlt:

| Von | Was umzieht |
|---|---|
| [Heroku](migrate/heroku.md) | das `Procfile`, Config Vars, Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, Umgebungsvariablen, Render Postgres, Cronjobs, Disks |
| [Railway](migrate/railway.md) | `railway.json` oder `railway.toml`, Variablen, Postgres, Volumes, Cron-Zeitpläne |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, Secrets, Managed Postgres, Volumes, geplante Jobs |
| [Vercel](migrate/vercel.md) | Funktionen, `vercel.json`, Crons, Umgebungsvariablen, eine Marketplace-Datenbank |
| [Netlify](migrate/netlify.md) | `netlify.toml`, Funktionen, Formulare, geplante Funktionen, Umgebungsvariablen |
| [Coolify](migrate/coolify.md) | Anwendungen, Docker-Compose-Ressourcen, Datenbanken, geplante Aufgaben |
| [Koyeb](migrate/koyeb.md) | Services, Umgebungsvariablen, ein Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | `Deno.serve`-Apps, Deno KV, `Deno.cron`, eine Prisma-Postgres-Datenbank |
| [Val Town](migrate/val-town.md) | HTTP- und Cron-Vals, `std/sqlite`, `std/blob` |
| Lovable oder Bolt | [Eine Lovable-App hosten](choose/lovable-app-hosting.md) |
| eine Docker-Compose-Datei auf einem beliebigen Server | [Aus einer Docker-Compose-Datei bereitstellen](/docs/docker-compose) |

Bei einer Plattform, die nicht aufgeführt ist, funktionieren dieselben drei Befehle: `npx figala deploy` im Ordner, `figala env push .env` für die
Variablen und `figala db shell -- -f dump.sql` für einen Postgres-Dump.

## Der Kompatibilitätsbericht

Figala liest das Repository und listet auf, was außerhalb der alten Plattform nicht auf dieselbe Weise funktioniert. Jeder Befund enthält das
Muster, die Dateien und den Ersatz:

| Befund | Ersatz auf Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Das Paket `pg` mit `DATABASE_URL`, eine Valkey-Datenbank mit `REDIS_URL`, Dateispeicher mit einem beliebigen S3-Client |
| `@vercel/analytics`, `@vercel/speed-insights` | Sie messen nur auf Vercel: Entfernen Sie sie oder stellen Sie die Umami-Vorlage bereit |
| `export const runtime = 'edge'` | Löschen Sie die Zeile: Figala führt Node aus, die Route funktioniert genauso |
| Redirects, Rewrites und Header in `vercel.json` | Die des Frameworks selbst (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Crons in `vercel.json` | Ein Cron-Service in `figala.toml` |
| Funktionen in `api/` (Vercel, ohne Next.js), `netlify/functions/` | Routen der App oder ein separater Service |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; das Formular wird von der App verarbeitet, die E-Mail mit [App-E-Mail](/docs/email) gesendet |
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

Übertragen Sie die `.env` der alten Plattform mit `POST /v1/imports/{id}/variables` auf einen Service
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

- Die Zieldatenbank muss bereit sein. Ihre Tabellen mit denselben Namen werden ersetzt, kopieren Sie daher in eine neue Datenbank.
- Das Schema, die Daten, die Sequenzen, die Indizes, die Views und die Constraints werden übernommen. Eigentümer und Berechtigungen (Grants) nicht:
  Alles gehört dem eigenen Benutzer der Datenbank.
- Wenn die Quelle Erweiterungen verwendet, aktivieren Sie diese zuerst in der Zieldatenbank ([Datenbanken](/docs/databases)).
- Die alte Datenbank muss Verbindungen aus dem Internet mit einem Passwort akzeptieren (die meisten Anbieter haben dafür eine
  Verbindungszeichenfolge).
- Der Import läuft im Hintergrund. `GET /v1/imports/{id}` zeigt `database.status`: `queued`, `running`, dann `done`
  mit der Anzahl der Tabellen und Zeilen auf beiden Seiten oder `failed` mit dem Fehler. Eine Tabelle mit abweichender Zeilenanzahl wird
  aufgeführt, und der Import gilt als fehlgeschlagen.
- Die Verbindungszeichenfolge wird verschlüsselt gespeichert und gelöscht, wenn der Import endet.

Wenn die alte Datenbank nicht aus dem Internet erreichbar ist, erstellen Sie einen Dump an einem Ort, von dem aus sie erreichbar ist
(`pg_dump --no-owner --no-acl -f dump.sql …`), und laden Sie ihn über einen Tunnel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey und andere Datenbanken werden nicht auf diese Weise kopiert: Exportieren Sie beim alten Anbieter und importieren Sie mit den
eigenen Werkzeugen der Datenbank.

## Zuerst die figala.app-Adresse, dann die Domain

Die App läuft unter ihrer Figala-Adresse (`<service>--<project>.figala.app`), während die alte Plattform weiterhin die Domain bedient.
Wenn dort alles funktioniert, fügen Sie die Domain dem Service hinzu und ändern Sie die Einträge wie unter
[Eigene Domains](/docs/domains) beschrieben. Bis Sie das tun, wird nichts umgestellt.

## Plattformen, die eingestellt werden

- **Val Town** führt ab dem 10. Januar 2027 keine Vals mehr aus. Ein Val zieht als kleine Deno- oder Node-App zu Figala um, und sein Handler bleibt unverändert:
  [Von Val Town migrieren](migrate/val-town.md).
- **Deno Deploy** wird im April 2027 eingestellt. Die App behält `Deno.serve`; Deno KV zieht mit einem Skript zu Postgres um:
  [Von Deno Deploy migrieren](migrate/deno-deploy.md).

## Migrationsguthaben

Laden Sie die letzte Rechnung des alten Anbieters (PDF, höchstens 5 MB) mit `PUT /v1/imports/{id}/invoice` hoch
(`content-type: application/pdf`, Rolle Inhaber oder Abrechnung). Nachdem ein Figala-Administrator sie genehmigt hat, erhalten Sie zwei Monatsgebühren als
Guthaben: bei einem Monatstarif 100 % Rabatt für zwei Monate, bei einem Jahrestarif die Gebühren für zwei Monate als Guthaben auf dem Konto. Dies gilt einmal pro
Organisation.

## Mit einem Agent

Geben Sie Ihrem Agent den Bericht und diese Seite, zum Beispiel: „Lies figala.dev/docs/migrate und nimm die Änderungen aus dem
Kompatibilitätsbericht von Figala in diesem Repository vor; der Bericht ist `GET /v1/imports/<id>/report`.“ Im Dashboard steht dieser Satz
zum Kopieren bereit. Die Umstellung der Domain bleibt Ihnen überlassen.
