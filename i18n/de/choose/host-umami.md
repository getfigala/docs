---
description: Eigene Webanalyse mit Umami auf Servern in der EU betreiben: was Umami benötigt, was es im Vergleich zu Umami Cloud und PikaPods kostet, mit welcher Konfiguration Sie es auf Figala bereitstellen und wie es sich im kostenlosen Tarif verhält.
nav: Umami hosten
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Umami auf einem europäischen Server hosten

**Kurze Antwort.** Umami ist eine Webanalyse ohne Cookies unter der MIT-Lizenz. Ihre eigene Instanz benötigt einen Container mit etwa
512 MB Arbeitsspeicher und eine PostgreSQL-Datenbank. Auf Figala startet die Vorlage beides in etwa zwei Minuten auf Servern in Deutschland. Der
kostenlose Tarif reicht zum Ausprobieren und für eine Website mit wenigen Besuchern; für eine Website, auf die Sie sich verlassen, nehmen Sie Pro für 12 € im Monat, bei dem Umami
nie schläft und eine eigene Domain hat. Umami Cloud ist die richtige Wahl, wenn Sie Umami nicht selbst aktualisieren möchten, und PikaPods ist
günstiger, wenn Sie sich um die Backups kümmern.

Diese Seite wurde von Figala verfasst. Die Angaben zu Umami stammen aus dessen Dokumentation und Quellcode, die Preise von den
eigenen Seiten der Anbieter, abgerufen am 24. Dezember 2026 und aufgeführt unter [Quellen](sources.md#host-umami).

## Was Umami benötigt

| Bedarf | Grund |
|---|---|
| Ein Container mit etwa 512 MB Arbeitsspeicher | das Tracker-Skript, die Adresse zum Erfassen der Daten und das Dashboard sind ein einziges Programm |
| PostgreSQL 12.14 oder neuer | Umami 3 unterstützt nur PostgreSQL |
| Ein festes `APP_SECRET` | es signiert die Anmeldungen, und die anonymen Sitzungsnummern werden damit erzeugt; ohne es startet Umami nicht |
| `TWO_FACTOR_ENCRYPTION_KEY` | nur für die Anmeldung mit einem zweiten Faktor |
| Eine öffentliche HTTPS-Adresse | jede Seite Ihrer Website lädt das Skript von dort und sendet die Besuche dorthin |

Ein Volume und ein E-Mail-Dienst sind nicht erforderlich.

## Was es kostet

Pro Monat, ohne Mehrwertsteuer, für eine Umami-Instanz und ihre Datenbank:

| Wo | Preis | Was Sie wissen sollten |
|---|---|---|
| **Figala** Free | 0 € | schläft ohne Besucher ([was das bedeutet](#what-the-free-plan-does-with-it)); 500 MB Datenbank, ein tägliches Backup, das 3 Tage aufbewahrt wird |
| **Figala** Pro | 12 € | schläft nie, Ihre eigene Domain; Postgres lässt sich auf jede Sekunde der letzten 14 Tage zurücksetzen |
| **Umami Cloud** Hobby | $0 | 1 Website, 100,000 Ereignisse im Monat, Daten werden 6 Monate aufbewahrt |
| **Umami Cloud** Pro | $20 | 20 Websites, 1 Million Ereignisse im Monat, Daten werden 2 Jahre aufbewahrt |
| **PikaPods** | ab $2.75 | Updates inbegriffen; nächtliche Backups gehen in einen S3-Speicher, den Sie selbst mitbringen |
| **Sliplane** Starter-Server | 9 € | Ihr eigener Postgres-Container auf demselben Server, ohne verwaltete Backups |

Umami Cloud und PikaPods bieten beide eine EU- und eine US-Region an. Eine eigene Umami-Instanz hat kein Limit für die Anzahl der Websites oder dafür, wie lange
sie die Daten aufbewahrt; das Limit ist die Größe der Datenbank.

## Auf Figala bereitstellen

Die Vorlage finden Sie unter [figala.dev/templates/umami](https://figala.dev/templates/umami). Mit der CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Oder sagen Sie es Ihrem Agenten:

<!-- prompt -->

> Stelle die Umami-Vorlage auf Figala mit einer Postgres-Datenbank bereit und gib mir die Adresse.

<!-- /prompt -->

Das ist der Inhalt der Vorlage, falls Sie sie lieber in Ihrem eigenen Repository verwalten:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

Die beiden Secrets werden einmal erzeugt und bleiben bei jedem Deployment gleich. Als wir die Vorlage gemessen haben, war Umami nach
98 Sekunden live, einschließlich der angelegten Tabellen.

Danach:

1. Öffnen Sie die Adresse. **Solange Sie sie nicht für alle freigeben, kann nur Ihre Figala-Organisation sie sehen:** Ein neues Umami hat die
   allgemein bekannten Zugangsdaten `admin` / `umami` und verlangt bei der ersten Anmeldung ein neues Passwort.
2. Machen Sie die Adresse auf der Seite des Projekts oder mit `figala protection off` öffentlich. Erst danach können die Besucher Ihrer Website das
   Skript laden.
3. Fügen Sie in Umami Ihre Website hinzu und kopieren Sie den Tracking-Code in den `<head>` Ihrer Seiten:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` ist wichtig: Ihre Seite wartet nie auf die Statistik.

## Wie sich Umami im kostenlosen Tarif verhält

Im kostenlosen Tarif schläft eine App nach 15 Minuten ohne Besucher ein, und ihre Datenbank mit ihr. Für die Webanalyse bedeutet das:

- **Der erste Besuch nach einer ruhigen Phase weckt Umami auf.** Die Anfrage für das Skript wartet bis zu 60 Sekunden, bis Umami antwortet.
  Ihre Seite wartet nicht darauf, aber ein Besucher, der sie vorher verlässt, wird nicht gezählt.
- **Suchmaschinen und Bots wecken es nicht auf.** Umami zählt sie auch nicht.
- **Eine Website, die ständig Besucher hat, hält Umami wach.** Alle kostenlosen Apps eines Kontos teilen sich 750 aktive Stunden im Monat, etwas
  mehr, als eine App für einen ganzen Monat benötigt.
- **Nach 7 Tagen ohne einen einzigen Besucher wird das Projekt pausiert.** Sie starten es im Panel wieder; die Daten bleiben erhalten.
- 10 GB Datenverkehr im Monat.

Wenn ein fehlender Besuch ein Problem ist, verwenden Sie Pro.

## Datenschutz

Umami setzt keine Cookies im Browser. Auf Figala läuft es in Nürnberg, Deutschland, und die täglichen Backups liegen in einem Dateispeicher in der EU.
Jede Anfrage läuft durch das Netzwerk von Cloudflare, einem amerikanischen Unternehmen, wie bei jeder App auf Figala;
[Vertrauen](https://figala.dev/trust) führt die beteiligten Unternehmen auf. Laut der Dokumentation von Umami hängt es von Ihrer Konfiguration und Nutzung ab, ob Sie die
DSGVO einhalten, und ob ein Cookie-Hinweis nötig ist, hängt vom Rest Ihrer Website ab.

Umami liest die Adresse und das Land des Besuchers aus den Headern, die Cloudflare hinzufügt. Für die Länderstatistik müssen Sie daher nichts
einrichten.

## Ein bestehendes Umami umziehen

Von einem eigenen Server, wenn dort Umami 2 oder 3 mit PostgreSQL läuft:

1. Setzen Sie das alte Secret im neuen Umami mit `figala env set APP_SECRET`, damit die Anmeldungen gültig bleiben und
   bereits erfasste Besucher nicht als neue gezählt werden. Falls das alte Umami nie ein `APP_SECRET` hatte, ist der Wert die alte `DATABASE_URL`.
2. Kopieren Sie die Datenbank. `--clean --if-exists` ersetzt die leeren Tabellen, die das neue Umami angelegt hat:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Starten Sie Umami mit `figala restart` neu. Beim Start bringt es die Tabellen einer älteren Version auf den aktuellen Stand.
4. Ändern Sie die Adresse des Skripts auf Ihrer Website. Mit Ihrer eigenen Domain in Pro können Sie die alte Adresse behalten und nur den
   DNS-Eintrag umstellen.

Umami 1 und MySQL erfordern vorher einen weiteren Schritt; die Dokumentation von Umami beschreibt beide Fälle. Aus Umami Cloud können Sie jede Website
in Form von CSV-Dateien herunterladen, die Dokumentation von Umami beschreibt aber nur einen Import in Umami Cloud. In Ihrem eigenen Umami beginnt die Zählung daher von vorn.

## Wann Figala nicht der richtige Ort ist

- **Sie möchten, dass jemand anderes Umami aktualisiert.** Umami Cloud und PikaPods übernehmen das für Sie. Auf Figala ändern Sie die Version selbst.
- **Sie suchen den niedrigsten Preis und haben einen eigenen Backup-Speicher.** PikaPods ist günstiger.
- **Es darf kein amerikanisches Unternehmen beteiligt sein.** Auf Figala läuft der Datenverkehr über Cloudflare.

## Fragen

### Warum erscheinen manche Besucher nicht?

Werbeblocker blockieren `script.js` und `/api/send` auf vielen Adressen. Umami kann andere Namen verwenden: Setzen Sie `TRACKER_SCRIPT_NAME` und
`COLLECT_API_ENDPOINT`, stellen Sie die App bereit und ändern Sie den Tracking-Code. Eine Adresse unter Ihrer eigenen Domain hilft ebenfalls.

### Wie aktualisiere ich Umami?

Ändern Sie die Version in `image` und stellen Sie die App bereit. Umami aktualisiert seine Tabellen beim Start. Lesen Sie zuerst die Hinweise zur neuen Version; wenn
etwas schiefgeht, stellen Sie die Datenbank auf die Minute vor dem Update wieder her und kehren Sie zur vorherigen Version zurück.

### Kann ein KI-Assistent meine Statistiken lesen?

Umami hat einen offiziellen MCP-Server mit reinem Lesezugriff für Clients wie Claude, ChatGPT und Cursor.

### Wächst die Datenbank unbegrenzt?

Ja, Umami bewahrt alles auf, bis Sie es löschen. `figala db shell` öffnet die Datenbank, wenn Sie alte Ereignisse löschen möchten.
