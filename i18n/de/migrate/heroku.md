---
description: Eine Heroku-App Schritt für Schritt zu Figala umziehen: das Procfile als figala.toml, Config Vars, Heroku Postgres mit Abgleich der Zeilenzahl, Scheduler-Jobs, die Domain und die Unterschiede.
nav: Von Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Von Heroku migrieren

Eine Heroku-App zieht unverändert zu Figala um: derselbe Code, gestartet mit denselben Befehlen. Aus dem `Procfile` wird `figala.toml`, die
Config Vars ziehen mit zwei Befehlen um, und Figala kopiert die Postgres-Datenbank.

Die alte App bedient Ihre Nutzer bis zum letzten Schritt weiter, Sie können also jederzeit abbrechen. Diese Seite wurde von Figala verfasst; die Angaben
zu Heroku wurden am 24. Dezember 2026 der Dokumentation von Heroku selbst entnommen ([Quellen](#sources)).

## 1. Das Procfile in figala.toml umwandeln

| Bei Heroku | Bei Figala |
|---|---|
| `web:` im `Procfile` | ein Service mit `primary = true` und `start` |
| `worker:` und andere Prozesstypen | ein Service mit `type = "worker"` (ab dem Tarif Pro) |
| `release:` | `predeploy` am Web-Service: Der Befehl läuft einmal vor der Umschaltung, und wenn er fehlschlägt, bleibt die alte Version bestehen |
| Heroku Scheduler | ein Service mit `type = "cron"`, `schedule` (UTC) und `command` |
| Heroku Postgres | `[databases.db]` mit `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"`, wenn es die einzige Datenbank ist, oder ein Valkey-Container neben Postgres |
| Buildpacks | von [Railpack](https://railpack.com) anhand der Lockfile erkannt, oder Ihr `Dockerfile` |
| `heroku-postbuild` in `package.json` | verschieben Sie den Befehl in das Skript `build` |
| Dyno-Größe | `size` des Service; den Arbeitsspeicher des Tarifs teilen sich die Services des Projekts |

Dieses `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

wird zu dieser `figala.toml` im Stammverzeichnis des Repositorys:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Führen Sie dann `npx figala deploy` aus. Wie bei Heroku lauscht die App auf `PORT`; binden Sie sie an `0.0.0.0`.

## 2. Die Variablen übertragen

```bash
heroku config -a <app> -s > .env
```

Entfernen Sie `DATABASE_URL`, `REDIS_URL` und die Adressen der anderen Add-ons aus der Datei: Bei Figala stammen sie aus den eigenen
Ressourcen des Projekts. Dann:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agent ist es `set_env`. Code, der `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` oder `DYNO` liest, benötigt einen von Ihnen festgelegten Wert. Löschen Sie die Datei `.env`, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Heroku Postgres akzeptiert Verbindungen von außen mit SSL, außer in Private Spaces und bei Shield-Tarifen. Rufen Sie die Adresse ab:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala kopiert die Datenbank für Sie und vergleicht die Anzahl der Zeilen in jeder Tabelle auf beiden Seiten. Im Panel ist es die Seite
**Migration**; mit der API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` ist die ID des Kompatibilitätsberichts ([so starten Sie einen](../migrate.md#the-compatibility-report)). Die Verbindungszeichenfolge wird
verschlüsselt gespeichert und gelöscht, wenn der Kopiervorgang endet.

Von Hand oder aus einem Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` führt das `psql` Ihres Computers über einen Tunnel gegen die Figala-Datenbank aus; nichts muss zum Internet hin
geöffnet werden.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die
endgültige Kopie in den Nur-Lese- oder Wartungsmodus, oder kopieren Sie einmal zum Testen und direkt vor der Umschaltung noch einmal in eine neue Datenbank. Wenn die alte Datenbank Erweiterungen
(`pgvector`, `postgis`) verwendet, führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

## 4. Prüfen, dann die Domain umstellen

Die App läuft zunächst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine Live-Domain umziehen](../domains.md#moving-a-live-domain-without-downtime)). Ersetzen Sie bei Ihrem DNS-Anbieter den `CNAME` auf `….herokudns.com` durch den, den Figala ausgibt. Heroku benötigt für eine Root-Domain
einen `ALIAS` oder `ANAME`; was Figala benötigt, steht unter [die Apex-Domain](../domains.md#the-apex-domain-examplecom).

Behalten Sie die alte App noch einige Tage. Um zurückzukehren, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Der Preis ist pro Projekt fest.** Pro kostet 12 € im Monat ohne MwSt. für bis zu 3 Services in 1 GB Arbeitsspeicher, die Datenbank
  eingeschlossen. [Figala und Heroku im Vergleich](https://figala.dev/compare/heroku) rechnet drei Workloads Zeile für Zeile durch, auch dort, wo Heroku günstiger ist.
- **Der kostenlose Tarif** umfasst einen Web-Service, einen Cronjob und eine Postgres-Datenbank ohne Karte; die App geht nach 15 Minuten
  ohne Anfragen in den Ruhezustand.
- **Die Festplatte:** Das Dateisystem eines Dynos wird bei jedem Neustart verworfen. Bei Figala kann ein Service ein persistentes `volume` haben, und für Uploads gibt es
  [Dateispeicher](../storage.md).
- **E-Mail** ist Teil der Plattform: [App-E-Mail](../email.md) ersetzt ein E-Mail-Add-on für transaktionale E-Mails.
- **Eine Region**, Nürnberg in Deutschland. Bei Heroku wählen Sie zwischen den Vereinigten Staaten und Europa.
- **Es gibt keinen Add-on-Marktplatz.** Ein Dienst, den Sie über ein Add-on nutzen, funktioniert mit seiner eigenen Adresse und seinem eigenen Schlüssel weiter.
- Heroku gab 2026 bekannt, dass neue Enterprise-Account-Verträge nur noch in begrenzten Fällen verfügbar sind; für Kunden, die mit
  Karte zahlen, kündigte Heroku keine Preisänderung an.

## Zwei Monate Guthaben

Mit Ihrer letzten Heroku-Rechnung erhalten Sie zwei Monate Figala-Gebühren als Guthaben, einmal pro Organisation: [so reichen Sie sie
ein](../migrate.md#migration-credit).

## Mit einem KI-Agent

Fügen Sie dies im Repository der App in Claude Code, Codex, Cursor oder einen anderen Agent ein:

<!-- prompt -->

> Zieh diese App von Heroku zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/heroku.md. Schreibe
> figala.toml, stelle die App bereit und sag mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [Befehle der Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Verbindung zu Heroku Postgres herstellen](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Heroku-Postgres-Datenbanken importieren und exportieren](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [Das Procfile](https://devcenter.heroku.com/articles/procfile)
- [Release-Phase](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dynos: flüchtiges Dateisystem](https://devcenter.heroku.com/articles/dynos)
- [Eigene Domainnamen](https://devcenter.heroku.com/articles/custom-domains)
- [Ein Update zu Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
