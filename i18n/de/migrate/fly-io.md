---
description: Eine Fly.io-App zu Figala umziehen: fly.toml als figala.toml, Secrets, Managed Postgres über fly mpg proxy, Volumes, geplante Jobs, die Domain und die Unterschiede.
nav: Von Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Von Fly.io migrieren

Eine Fly.io-App besteht meist aus einem Dockerfile und einer `fly.toml`. Figala baut dasselbe Dockerfile; aus `fly.toml` wird `figala.toml`, und die
Datenbank wird über den Proxy von Fly selbst umgezogen.

Die alte App bedient Ihre Nutzer bis zum letzten Schritt weiter, Sie können also jederzeit abbrechen. Diese Seite wurde von Figala verfasst; was sie
über Fly.io aussagt, wurde am 24. Dezember 2026 in der Dokumentation von Fly.io selbst nachgelesen ([Quellen](#sources)).

## 1. fly.toml in figala.toml umwandeln

Wenn die Datei nicht im Repository liegt, schreibt `fly config save -a <app>` sie.

| In `fly.toml` | In `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; eine Datei mit dem Namen `Dockerfile` im Stammverzeichnis wird auch ohne diese Angabe gefunden |
| `[http_service] internal_port` | `port`, oder Sie lassen die Angabe weg und lauschen auf `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | je ein Service: der Webprozess mit `primary = true`, die anderen mit `type = "worker"` (ab dem Tarif Pro) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, geplante Machines | ein Service mit `type = "cron"`, `schedule` (UTC) und `command` |
| Managed Postgres | `[databases.db]` mit `engine = "postgres"` |
| `<app>.internal` | der Name des Service als Hostname, innerhalb des Projekts |
| `primary_region`, `fly scale count` in weiteren Regionen | nicht verfügbar: eine Region, `replicas` für mehr Instanzen |

Ein vollständiges Beispiel:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Führen Sie danach `npx figala deploy` aus.

## 2. Die Variablen umziehen

Fly zeigt den Namen eines Secrets an, nie seinen Wert. Ihre laufende App hat die Werte in ihrer Umgebung:

```bash
fly ssh console -a <app> -C printenv > .env
```

Behalten Sie nur Ihre eigenen Variablen in der Datei: Löschen Sie `FLY_*`, `PATH`, `HOME` und Ähnliches sowie `DATABASE_URL`, die auf Figala aus der
eigenen Datenbank des Projekts kommt. Danach:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agent ist es `set_env`. Code, der `FLY_REGION`, `FLY_APP_NAME` oder `PRIMARY_REGION` liest, braucht einen eigenen Wert von Ihnen, oder die Zeile kann entfallen. Löschen Sie die Datei `.env`, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Managed Postgres von Fly ist aus dem Internet nicht erreichbar, kopieren Sie die Datenbank daher von Ihrem eigenen Computer aus. In einem Terminal:

```bash
fly mpg proxy <cluster id>
```

Der Proxy lauscht auf `localhost:16380`. In einem anderen Terminal, mit dem Benutzer, dem Passwort und dem Datenbanknamen des Clusters:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` führt das `psql` Ihres Computers über einen Tunnel gegen die Figala-Datenbank aus; nichts muss zum Internet hin geöffnet
werden.

Beim älteren, nicht verwalteten Fly Postgres lautet der Befehl `fly proxy 5432 -a <database app>`.

Vergleichen Sie anschließend die Anzahl der Zeilen Ihrer wichtigsten Tabellen: `figala db query "select count(*) from users"`.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die
endgültige Kopie in den Nur-Lese- oder Wartungsmodus, oder kopieren Sie einmal zum Testen und unmittelbar vor der Umstellung noch einmal, in eine neue Datenbank. Wenn die alte Datenbank Erweiterungen verwendet
(`pgvector`, `postgis`), führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

## 4. Prüfen, dann die Domain umstellen

Die App läuft zunächst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine Domain im Livebetrieb umziehen](../domains.md#moving-a-live-domain-without-downtime)). Entfernen Sie bei Ihrem DNS-Anbieter die `A`- und `AAAA`-Einträge von Fly für den Namen, und setzen Sie den `CNAME`, den Figala ausgibt. Für die Root-Domain siehe
[die Apex-Domain](../domains.md#the-apex-domain-examplecom).

Behalten Sie die alte App noch einige Tage. Um zurückzuwechseln, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Eine Region.** Wenn Ihre App nahe bei Nutzern auf mehreren Kontinenten läuft, ist das die Stärke von Fly, und Figala ersetzt sie nicht. Figala
  läuft in Nürnberg, Deutschland, hinter der Edge von Cloudflare.
- **Ein Festpreis statt Abrechnung nach Nutzung.** Pro kostet 12 € im Monat ohne MwSt. pro Projekt, einschließlich der Datenbank.
  [Figala vs. Fly.io](https://figala.dev/compare/fly) rechnet drei Workloads Zeile für Zeile durch, auch dort, wo Fly.io günstiger ist.
- **Keine virtuelle Maschine:** Apps laufen als Container unter gVisor. Es gibt kein `ssh` in die App; [einmalige Jobs](../cli.md#figala-job) führen einen Befehl
  mit dem Image und den Variablen der Live-Version aus.
- **Nur HTTP, WebSocket und SSE** kommen aus dem Internet herein: Ein reiner TCP- oder UDP-Service kann nicht umziehen.
- **Die Datenbank** bietet im Tarif Pro die Wiederherstellung zu einem Zeitpunkt: jede Sekunde der letzten 14 Tage.

## Mit einem KI-Agent

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agent ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Fly.io zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/fly-io.md. Schreibe
> figala.toml, stelle die App bereit und sag mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [fly.toml-Referenz](https://docs.fly.io/reference/configuration)
- [Secrets](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: erstellen und verbinden](https://docs.fly.io/postgres/create-and-connect)
- [Aufgabenplanung](https://docs.fly.io/blueprints/task-scheduling)
- [Eigene Domains](https://docs.fly.io/networking/custom-domain)
