---
description: Eine App von Koyeb zu Figala umziehen: Services und Ports als figala.toml, Umgebungsvariablen, die Postgres-Datenbank, die Domain und was sich 2026 bei Koyeb geändert hat.
nav: Von Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Von Koyeb migrieren

Koyeb hat sich im Februar 2026 Mistral AI angeschlossen und angekündigt, dass der Starter-Tarif für neue Nutzer entfällt, während bestehende Organisationen behalten,
was sie haben. Wenn Sie eine Web-App und ihre Postgres-Datenbank umziehen möchten, ist dies der Weg zu Figala.

Die alte App bedient Ihre Nutzer bis zum letzten Schritt weiter, Sie können also jederzeit abbrechen. Diese Seite stammt von Figala; was sie
über Koyeb aussagt, wurde am 24. Dezember 2026 in der Dokumentation von Koyeb nachgelesen ([Quellen](#sources)).

## 1. figala.toml schreiben

Koyeb speichert die Einstellungen eines Service im Dashboard und nicht in einer Datei, schreiben Sie sie daher einmal auf:

| Bei Koyeb | In `figala.toml` |
|---|---|
| ein Web Service | ein Service mit `primary = true` |
| ein Worker | `type = "worker"` (ab dem Tarif Pro) |
| Build command, Run command | `build`, `start`; lassen Sie sie weg, wo der erkannte Befehl stimmt |
| `web:` in einem `Procfile` | `start` |
| der freigegebene Port | `port`, oder auf `PORT` lauschen |
| HTTP-Health-Check | `health` |
| ein Volume | `volume = { path = "/data", size = "1gb" }` |
| ein Database Service | `[databases.db]` mit `engine = "postgres"` |
| ein Secret | `figala env set KEY=value` |
| Autoscaling, weitere Regionen | nicht verfügbar: `replicas` ist eine feste Zahl, in einer Region |
| GPU-Instanzen | nicht verfügbar |

Ein vollständiges Beispiel:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Führen Sie dann `npx figala deploy` aus. Die Dokumentation von Koyeb beschreibt weder einen Pre-Deploy-Befehl noch Cron; bei Figala sind das `predeploy` und ein Service mit
`type = "cron"`.

## 2. Die Variablen übertragen

Öffnen Sie in den Einstellungen des Service (Settings) unter **Environment variables and files** den **Bulk Edit**: Er zeigt die Variablen als Zeilen der Form `NAME=VALUE`. Kopieren
Sie sie in eine `.env`-Datei. Einen Wert, der aus einem Koyeb-Secret stammt, zeigt `koyeb secrets reveal <name>` an. Lassen Sie die Adresse der
Datenbank weg, sie kommt bei Figala aus der eigenen Datenbank des Projekts. Dann:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agent ist es `set_env`. Code, der `KOYEB_PUBLIC_DOMAIN` oder `KOYEB_APP_NAME` liest, benötigt einen eigenen Wert. Löschen Sie die `.env`-Datei, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Die Verbindungszeichenfolge steht beim Database Service auf dem Tab **Connection Details**; das Augensymbol zeigt das Passwort an. Behalten Sie `sslmode=require` am Ende bei.

Figala kopiert die Datenbank für Sie und vergleicht die Anzahl der Zeilen in jeder Tabelle auf beiden Seiten. Im Panel ist es die Seite
**Migration**; mit der API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` ist die ID des Kompatibilitätsberichts ([so starten Sie einen](../migrate.md#the-compatibility-report)). Die Verbindungszeichenfolge wird
verschlüsselt gespeichert und gelöscht, wenn der Kopiervorgang endet.

Von Hand:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` führt das `psql` Ihres Computers über einen Tunnel gegen die Figala-Datenbank aus; nichts muss zum Internet hin geöffnet
werden.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die endgültige Kopie in den Nur-Lese- oder Wartungsmodus,
oder kopieren Sie einmal zum Testen und direkt vor der Umstellung noch einmal, in eine neue Datenbank. Wenn die alte Datenbank Erweiterungen verwendet
(`pgvector`, `postgis`), führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

## 4. Prüfen, dann die Domain umstellen

Die App läuft zuerst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine Domain im Live-Betrieb umziehen](../domains.md#moving-a-live-domain-without-downtime)). Ersetzen Sie bei Ihrem DNS-Anbieter den `CNAME` auf `….cname.koyeb.app` durch den, den Figala ausgibt.

Behalten Sie die alte App noch einige Tage. Um zurückzukehren, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Ein Festpreis pro Projekt.** Pro kostet 12 € pro Monat ohne MwSt. für bis zu 3 Services in 1 GB Arbeitsspeicher, einschließlich der Datenbank
  ([Preise](https://figala.dev/pricing.md)).
- **Der kostenlose Tarif** umfasst einen Web-Service, einen Cronjob und eine Postgres-Datenbank ohne Karte, auch für kommerzielle Nutzung; die App geht nach 15
  Minuten ohne Anfragen in den Ruhezustand.
- **Eine Region**, Nürnberg in Deutschland, und keine GPUs. Für das Bereitstellen von KI-Modellen bleibt Koyeb die passendere Wahl.
- **E-Mail** ist Teil der Plattform: [App-E-Mail](../email.md) über SMTP.

## Zwei Monate Guthaben

Mit Ihrer letzten Koyeb-Rechnung erhalten Sie zwei Monate Figala-Gebühren als Guthaben, einmal pro Organisation: [so senden Sie
sie ein](../migrate.md#migration-credit).

## Mit einem KI-Agent

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agent ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Koyeb zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/koyeb.md. Schreibe
> figala.toml, stelle die App bereit und sag mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [Koyeb schließt sich Mistral AI an](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Umgebungsvariablen](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build aus Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Datenbanken](https://www.koyeb.com/docs/databases)
- [Referenz der Koyeb-CLI](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domains](https://www.koyeb.com/docs/run-and-scale/domains)
