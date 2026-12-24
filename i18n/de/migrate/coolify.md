---
description: Apps von einem selbst gehosteten Coolify-Server zu Figala umziehen: Ressourcen als Services, Docker Compose, Umgebungsvariablen, die Postgres-Datenbank, geplante Aufgaben, die Domain und wann Sie bei Coolify bleiben sollten.
nav: Von Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Von Coolify migrieren

Coolify führt Ihre Apps auf einem Server aus, den Sie warten. Mit dem Umzug zu Figala sind der Server, seine Updates, seine Backups und sein Monitoring
nicht mehr Ihre Aufgabe. Die Apps selbst ändern sich wenig: Figala baut dasselbe Dockerfile, dieselbe Compose-Datei und dieselben Railpack-Projekte.

Die alte App bedient Ihre Benutzer bis zum letzten Schritt weiter, Sie können also jederzeit abbrechen. Diese Seite wurde von Figala verfasst; die Angaben
zu Coolify wurden am 24. Dezember 2026 in Coolifys eigener Dokumentation nachgelesen ([Quellen](#sources)).

## 1. figala.toml schreiben

| Bei Coolify | Bei Figala |
|---|---|
| eine Anwendung aus Git, gebaut mit Nixpacks oder Railpack | ein Service; Railpack erkennt ihn, meist ohne Konfiguration |
| eine Anwendung mit einem Dockerfile | dasselbe `Dockerfile` |
| eine Docker-Compose-Ressource | `figala init --from docker-compose.yml` schreibt die `figala.toml` ([Docker Compose](../docker-compose.md)) |
| ein fertiges Image | `type = "image"` mit einem exakten Tag |
| Ports Exposes | `port`, oder auf `PORT` lauschen |
| Pre-deployment command | `predeploy`: läuft im neuen Image vor der Umschaltung; Coolify führt ihn im alten Container aus |
| Post-deployment command | ein [einmaliger Job](../cli.md#figala-job) |
| Scheduled Tasks | ein Service mit `type = "cron"`, `schedule` und `command`; der Zeitplan von Figala ist in UTC, der von Coolify folgt der Zeitzone des Servers |
| Persistent storage | `volume = { path = "/data", size = "1gb" }` oder [Dateispeicher](../storage.md) |
| eine Postgres-Ressource | `[databases.db]` mit `engine = "postgres"` |
| ein One-Click-Service (n8n, Umami, …) | eine der [Vorlagen](https://figala.dev/templates) oder das zugehörige Image |

Ein vollständiges Beispiel:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Führen Sie dann `npx figala deploy` aus. Ein Figala-Projekt ist eine App mit ihren Services und einer Datenbank; legen Sie für jede App auf dem Server ein eigenes Projekt an.

## 2. Die Variablen übertragen

Wechseln Sie auf der Seite **Environment Variables** der Ressource zur Developer-Ansicht: Sie zeigt alle Werte im `.env`-Format. Kopieren Sie sie in eine
`.env`-Datei. Ein gesperrter Wert lässt sich nicht wieder auslesen: Holen Sie ihn dort, wo er ursprünglich herkam, oder erstellen Sie einen neuen. Entfernen Sie die Adresse der Datenbank, denn
diese kommt bei Figala von der eigenen Datenbank des Projekts. Führen Sie dann aus:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agent ist es `set_env`. Code, der `COOLIFY_URL`, `COOLIFY_FQDN` oder eine `SERVICE_FQDN_…`-Variable liest, braucht einen eigenen Wert von Ihnen. Löschen Sie die `.env`-Datei, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Sie haben Zugriff auf den Server, daher muss nichts geöffnet werden. Über SSH, mit dem Namen des Datenbank-Containers:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` führt das `psql` Ihres Computers durch einen Tunnel gegen die Figala-Datenbank aus; nichts muss zum Internet hin
geöffnet werden.

Vergleichen Sie danach die Zeilenanzahl Ihrer wichtigsten Tabellen: `figala db query "select count(*) from users"`. Eine von Coolify erstellte
Backup-Datei liegt im Custom-Format von `pg_dump` vor; `pg_restore --no-owner --no-acl -f dump.sql <file>` wandelt sie in SQL um.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die
endgültige Kopie in den Nur-Lese- oder Wartungsmodus, oder kopieren Sie einmal zum Testen und unmittelbar vor der Umschaltung noch einmal, in eine frische Datenbank. Wenn die alte Datenbank Erweiterungen
(`pgvector`, `postgis`) verwendet, führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

## 4. Prüfen, dann die Domain umstellen

Die App läuft zunächst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine Domain im Live-Betrieb umziehen](../domains.md#moving-a-live-domain-without-downtime)). Entfernen Sie bei Ihrem DNS-Anbieter den `A`-Eintrag, der auf Ihren Server zeigt, und setzen Sie den `CNAME`, den Figala ausgibt. Für die Root-Domain siehe
[die Apex-Domain](../domains.md#the-apex-domain-examplecom).

Behalten Sie die alte App noch einige Tage. Um zurückzuwechseln, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Wann Sie bei Coolify bleiben sollten

- **Viele kleine Apps auf einem Server:** Der Server kostet gleich viel, egal wie viele Apps darauf laufen. Für eine Agentur mit zehn kleinen Websites ist Coolify
  günstiger; [Figala im Vergleich mit Coolify](https://figala.dev/compare/coolify) zeigt die Zahlen.
- **Sie brauchen Root-Zugriff**, rohe TCP- oder UDP-Ports, eine GPU oder Software, die eine ganze Maschine für sich beansprucht.
- **Sie betreiben gerne Server**, und jemand übernimmt, wenn Sie im Urlaub sind.

Was Figala Ihnen abnimmt: System- und Datenbank-Updates, Backups mit einem Wiederherstellungstest, Zertifikate, Monitoring, Isolation
zwischen Apps mit gVisor und die Zustellung von E-Mails. Pro kostet 12 € im Monat ohne MwSt. pro Projekt.

## Mit einem KI-Agent

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agent ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Coolify zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/coolify.md. Schreibe
> figala.toml, stelle die App bereit und sag mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [Umgebungsvariablen](https://coolify.io/docs/applications/configuration/environment-variables)
- [Allgemeine Konfiguration: Build Packs, Pre- und Post-Deployment](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Backups](https://coolify.io/docs/databases/backups)
- [Geplante Aufgaben](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domains](https://coolify.io/docs/core/networking/domains)
