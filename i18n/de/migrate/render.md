---
description: "Eine Render-App zu Figala umziehen: render.yaml als figala.toml, Umgebungsvariablen, Render Postgres mit Abgleich der Zeilenzahlen, Cronjobs, Disks, die Domain und die Unterschiede."
nav: Von Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Von Render migrieren

Render und Figala beschreiben eine App auf dieselbe Weise: Webservices, Worker, Cronjobs und eine Postgres-Datenbank, mit einem Build-Befehl, einem
Startbefehl und einem Pre-Deploy-Befehl. Der größte Teil von `render.yaml` lässt sich Zeile für Zeile übertragen.

Die alte App bedient Ihre Nutzer bis zum letzten Schritt weiter, Sie können also jederzeit aufhören. Diese Seite wurde von Figala verfasst; was sie
über Render aussagt, wurde am 24. Dezember 2026 in der Dokumentation von Render nachgelesen ([Quellen](#sources)).

## 1. render.yaml in figala.toml umwandeln

| In `render.yaml` | In `figala.toml` |
|---|---|
| `type: web` | ein Service mit `primary = true` |
| `type: worker` | `type = "worker"` (ab dem Tarif Pro) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) und `command` |
| `type: pserv` (privater Service) | `type = "worker"` mit einem `port`: Andere Services erreichen ihn, das Internet nicht |
| statische Website | `type = "static"` |
| `buildCommand` | `build`, nur wenn der erkannte Befehl nicht stimmt |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` mit `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` mit `engine = "postgres"` |
| `fromDatabase` | die Referenz `${{db.DATABASE_URL}}` |
| `envVars` mit `sync: false` | `figala env set KEY=value` |
| `autoscaling` | nicht verfügbar: `replicas` ist eine feste Zahl, 0 bis 10 |

Ein vollständiges Beispiel:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Danach führen Sie `npx figala deploy` aus. Render erwartet Port 10000, sofern Sie nichts anderes angeben; Figala setzt `PORT`. Lesen Sie also diese Variable statt einer festen
Zahl und binden Sie an `0.0.0.0`.

## 2. Die Variablen umziehen

Die Dokumentation von Render beschreibt den Import einer `.env`-Datei, aber keinen Export: Kopieren Sie die Werte von der Seite **Environment** des Service in eine
`.env`-Datei. Lassen Sie die Adresse der Datenbank weg: Bei Figala kommt sie von der eigenen Datenbank des Projekts. Danach:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agent ist es `set_env`. Code, der `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` oder `RENDER_GIT_COMMIT` liest, braucht einen eigenen Wert von Ihnen. Löschen Sie die `.env`-Datei, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Die **externe URL** steht auf der Info-Seite der Datenbank. Render akzeptiert standardmäßig Verbindungen von außen und lehnt sie ohne SSL ab, behalten Sie also
`sslmode=require` am Ende bei; wenn Sie die Adressen eingeschränkt haben, erlauben Sie den Zugriff für die Dauer der Kopie.

Figala kopiert die Datenbank für Sie und vergleicht die Anzahl der Zeilen in jeder Tabelle auf beiden Seiten. Im Panel ist das die Seite
**Migration**; mit der API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` ist die ID des Kompatibilitätsberichts ([so starten Sie einen](../migrate.md#the-compatibility-report)). Die Verbindungszeichenfolge wird
verschlüsselt gespeichert und gelöscht, wenn die Kopie endet.

Von Hand:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` führt das `psql` Ihres Computers über einen Tunnel gegen die Figala-Datenbank aus; nichts muss zum
Internet hin geöffnet werden.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die endgültige Kopie in den Nur-Lese- oder Wartungsmodus,
oder kopieren Sie einmal zum Testen und unmittelbar vor der Umstellung noch einmal, in eine frische Datenbank. Wenn die alte Datenbank Erweiterungen verwendet
(`pgvector`, `postgis`), führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

Eine kostenlose Render-Postgres-Datenbank läuft 30 Tage nach ihrer Erstellung ab: Kopieren Sie sie vorher. Die kostenlose Datenbank von Figala hat kein solches
Datum.

## 4. Prüfen, dann die Domain umstellen

Die App läuft zunächst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine live genutzte Domain umziehen](../domains.md#moving-a-live-domain-without-downtime)). Ersetzen Sie bei Ihrem DNS-Anbieter den `CNAME` auf `….onrender.com` durch den, den Figala ausgibt. Bei einer Root-Domain entfernen Sie den `A`-Eintrag
`216.24.57.1` und folgen der Anleitung für [die Apex-Domain](../domains.md#the-apex-domain-examplecom).

Behalten Sie die alte App noch einige Tage. Um zurückzukehren, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Der Preis gilt pro Projekt, nicht pro Service.** Pro kostet €12 im Monat ohne MwSt. für bis zu 3 Services in 1 GB Arbeitsspeicher, die
  Datenbank eingeschlossen. Bei Render sind die Instanzen, die Datenbank und der Traffic über dem Kontingent des Tarifs separate Posten.
  [Figala und Render im Vergleich](https://figala.dev/compare/render) rechnet drei Workloads Zeile für Zeile durch, auch dort, wo Render günstiger ist.
- **Traffic wird nicht berechnet.** Der Hobby-Workspace von Render enthält 5 GB, und mehr kostet $0.15 pro GB.
- **Der kostenlose Tarif** führt einen Webservice, einen Cronjob und eine Postgres-Datenbank ohne Karte aus; die App schläft nach 15 Minuten
  ohne Anfragen ein, wie ein kostenloser Webservice von Render.
- **Kein Autoscaling** und **eine Region**: Nürnberg in Deutschland. Render hat auch Regionen in den USA und in Asien.
- **E-Mail** ist Teil der Plattform: [App-E-Mail](../email.md) über SMTP, auf Ports, die offen sind.

## Zwei Monate Guthaben

Mit Ihrer letzten Render-Rechnung erhalten Sie zwei Monate Figala-Gebühren als Guthaben, einmal pro Organisation: [so reichen Sie
sie ein](../migrate.md#migration-credit).

## Mit einem KI-Agent

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agent ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Render zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/render.md. Schreibe
> figala.toml, stelle die App bereit und sag mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [Blueprint-Spezifikation](https://render.com/docs/blueprint-spec)
- [Umgebungsvariablen](https://render.com/docs/configure-environment-variables)
- [Mit Render Postgres verbinden](https://render.com/docs/postgresql-creating-connecting)
- [Backups von Render Postgres](https://render.com/docs/postgresql-backups)
- [Webservices: der Port](https://render.com/docs/web-services)
- [Kostenlose Instanzen](https://render.com/docs/free)
- [Eigene Domains](https://render.com/docs/custom-domains)
- [Neue Workspace-Tarife](https://render.com/blog/better-pricing-for-fast-growing-teams)
