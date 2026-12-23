---
description: Ein eigenes n8n mit PostgreSQL, HTTPS, Webhooks, E-Mail und Backups betreiben: was es benötigt, was es auf verschiedenen Plattformen kostet und mit welcher Konfiguration es auf Figala bereitgestellt wird.
nav: n8n mit Postgres hosten
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# n8n mit PostgreSQL hosten

**Kurze Antwort.** Ein selbst gehostetes n8n benötigt einen Container, der nie schläft, etwa 1 GB Arbeitsspeicher, eine PostgreSQL-Datenbank, eine öffentliche
HTTPS-Adresse für die Webhooks und einen festen Verschlüsselungsschlüssel. Auf Figala richtet die n8n-Vorlage all das in etwa zwei Minuten ein, im Tarif
Pro für 12 € im Monat, und Postgres lässt sich auf jede Sekunde der letzten 14 Tage wiederherstellen. Ein eigener Server oder eine Plattform, die beliebige
Container ausführt, ist günstiger, wenn Sie sich selbst um die Backups kümmern. n8n Cloud ist die richtige Wahl, wenn Sie n8n nicht selbst aktualisieren möchten.

Diese Seite wurde von Figala verfasst. Die Angaben zu n8n stammen aus dessen Dokumentation, die Preise von den Seiten der jeweiligen Anbieter,
abgerufen am 23. Dezember 2026 und aufgeführt unter [Quellen](sources.md#host-n8n-with-postgres).

## Warum PostgreSQL

n8n verwendet standardmäßig SQLite: eine einzelne Datei neben dem Programm. Es unterstützt auch PostgreSQL 16, 17 und 18. Mit PostgreSQL

- liegen die Workflows, die Zugangsdaten und der Verlauf der Ausführungen in einer Datenbank mit echten Backups,
- kann der Container ersetzt oder aktualisiert werden, ohne dass sie verloren gehen,
- können Sie später zum Queue-Modus mit mehreren Workern wechseln.

## Was n8n benötigt

| Bedarf | Grund |
|---|---|
| Ein Container, der immer läuft | ein Workflow mit einem Zeitplan oder einem Webhook startet nicht in einer schlafenden App |
| Etwa 1 GB Arbeitsspeicher | der Editor und die Ausführungen teilen sich einen Prozess |
| PostgreSQL | siehe oben |
| Ein fester `N8N_ENCRYPTION_KEY` | n8n verschlüsselt damit die gespeicherten Zugangsdaten; mit einem neuen Schlüssel sind sie nicht lesbar |
| Die öffentliche Adresse in `N8N_WEBHOOK_URL` | sonst zeigt n8n Webhook-Adressen an, die niemand erreichen kann |
| SMTP | Einladungen und das Zurücksetzen von Passwörtern |
| Ein kleines Volume für `/home/node/.n8n` | Einstellungen und Dateien, die von Workflows geschrieben werden |

## Was es kostet

Pro Monat, ohne Mehrwertsteuer, für ein n8n und sein PostgreSQL:

| Wo | Preis | Wer aktualisiert und sichert |
|---|---|---|
| **Figala** Pro | 12 € | Figala betreibt Postgres und dessen Backups; Sie ändern die n8n-Version |
| **Hostim.dev** | etwa 3.50 € | tägliche Datenbank-Backups, 7 Tage; Sie ändern die n8n-Version |
| **Sliplane** Starter-Server | 9 € | Ihr eigener Postgres-Container auf demselben Server, ohne verwaltete Backups; mit verwaltetem Postgres 28 € |
| **Pethost** Starter | 9.99 € | nächtliche Snapshots; die Maschine hat Platz für weitere Apps |
| **n8n Cloud** Starter | 20 €, jährlich abgerechnet | n8n übernimmt alles; 2,500 Ausführungen im Monat |

Selbst gehostetes n8n hat kein Limit für die Anzahl der Ausführungen. Auf Figala nutzt es den gesamten Arbeitsspeicher von Pro, planen Sie es daher als eigenes Projekt ein.

## Auf Figala bereitstellen

Die Vorlage finden Sie unter [figala.dev/templates](https://figala.dev/templates). Mit der CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Oder sagen Sie Ihrem Agenten:

<!-- prompt -->

> Stelle die n8n-Vorlage auf Figala mit einer Postgres-Datenbank bereit und gib mir die Adresse.

<!-- /prompt -->

Dafür ist ein kostenpflichtiger Tarif erforderlich, weil n8n nie schläft und ein Volume hat; der Befehl gibt Ihnen den Checkout-Link aus. Die Vorlage enthält
Folgendes, falls Sie sie lieber in Ihrem eigenen Repository aufbewahren möchten:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

Der Verschlüsselungsschlüssel wird einmal erzeugt und bleibt bei jedem Deployment gleich. Als wir die Vorlage gemessen haben, antwortete n8n
130 Sekunden nach dem Start auf seiner Health-Adresse, und die Tabellen waren angelegt.

**Der erste Besucher wird Eigentümer von n8n.** Deshalb bleibt die Adresse für alle außer Ihnen geschlossen, bis Sie das
Eigentümerkonto angelegt und die Adresse geöffnet haben.

## Ein bestehendes n8n umziehen

1. Setzen Sie den alten Verschlüsselungsschlüssel im neuen n8n: `figala env set N8N_ENCRYPTION_KEY`, mit dem Wert aus der alten `.env` oder aus der
   Datei `config` im zugehörigen Ordner `.n8n`. Ohne ihn sind die gespeicherten Zugangsdaten nicht lesbar.
2. Wenn das alte n8n PostgreSQL verwendet, kopieren Sie die Datenbank wie unter [Von einer anderen Plattform migrieren](../migrate.md) beschrieben; die
   Workflows, die Benutzer und die Zugangsdaten werden dabei übernommen.
3. Wenn es SQLite verwendet, laden Sie die Workflows im alten Editor herunter, importieren Sie sie im neuen und geben Sie die Zugangsdaten erneut ein.
4. Öffnen Sie jeden Workflow, der mit einem Webhook startet, und ändern Sie die Adresse bei dem Dienst, der ihn aufruft.

Wenn Sie eine Compose-Datei haben, erstellt [der Konverter](../docker-compose.md) daraus die Konfiguration.

## Wann Figala nicht der richtige Ort ist

- **Sie benötigen den Queue-Modus mit mehreren Workern.** Das bedeutet ein Haupt-n8n, Worker und Valkey, also mehr als den Arbeitsspeicher von Pro: Rechnen Sie mit
  Business, 49 €.
- **Sie bieten n8n Ihren Kunden an.** Die Lizenz von n8n erlaubt die eigene interne Nutzung, bei jedem Hoster.
- **Ihre Workflows verbrauchen jeden Tag Stunden an Prozessorzeit.** Ein eigener Server ist günstiger.

## Fragen

### Kann n8n in einem kostenlosen Tarif laufen?

Nicht sinnvoll. Im kostenlosen Tarif von Figala schläft die App nach 15 Minuten ohne Besucher ein, und ein Zeitplan innerhalb von n8n weckt sie nicht
auf.

### Wie aktualisiere ich n8n?

Ändern Sie die Version in `image` und stellen Sie erneut bereit. n8n ist kurz nicht verfügbar, weil zwei Kopien nicht dasselbe Volume verwenden können. Lesen Sie vor einem großen
Versionssprung die Hinweise von n8n zu inkompatiblen Änderungen; wenn etwas schiefgeht, stellen Sie die Datenbank auf die Minute vor der Aktualisierung wieder her und
kehren Sie zur vorherigen Version zurück.

### Kann n8n meine Datenbank bei einem anderen Anbieter erreichen?

Ja, ausgehende Verbindungen sind offen, außer auf den SMTP-Ports 25, 465 und 587.
