---
description: Benachrichtigungen von Figala per E-Mail, Webhook, Slack, Discord und Telegram: die Ereignisse, die signierte Webhook-Anfrage und wie Sie sie prüfen, Wiederholungen über 24 Stunden und wie Sie jeden Kanal verbinden.
nav: Benachrichtigungen und Webhooks
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Benachrichtigungen und Webhooks

Figala informiert Sie, wenn etwas Ihre Aufmerksamkeit braucht: Ein Deployment ist fehlgeschlagen, eine Domain ist live, ein Limit ist
fast erreicht, ein Backup schlägt fehl. Jedes Ereignis kann per E-Mail, als signierter Webhook an Ihren eigenen Endpunkt und an Slack, Discord oder
Telegram gehen. Sie legen das pro Ereignis auf der Seite **Benachrichtigungen** in den Einstellungen Ihrer Organisation fest oder über die
[API](/docs/api).

## Kanäle

| Kanal | Verbindung | Was ankommt |
|---|---|---|
| E-Mail | immer aktiv | eine Nachricht an alle Inhaber und Admins mit bestätigter Adresse |
| Webhook | eine eigene https-URL | ein signierter JSON-`POST` pro Ereignis |
| Slack | eine Incoming-Webhook-URL (`https://hooks.slack.com/services/…`) | eine kurze Nachricht mit Link |
| Discord | eine Kanal-Webhook-URL (`https://discord.com/api/webhooks/…`) | eine kurze Nachricht mit Link; Erwähnungen sind deaktiviert |
| Telegram | ein einmaliger Link zum Figala-Bot, in einem privaten Chat oder einer Gruppe | eine kurze Nachricht mit Link |

Eine Organisation kann bis zu 10 Kanäle haben. Ein neuer Slack-, Discord- oder Telegram-Kanal erhält sofort eine Testnachricht.
Ziele werden verschlüsselt gespeichert; Dashboard und API zeigen nur den Host und die letzten vier Zeichen.

## Ereignisse

| Ereignis | Wann | E-Mail standardmäßig |
|---|---|---|
| `deployment.failed` | ein Build oder ein Start ist fehlgeschlagen, in jeder Umgebung | ja |
| `deployment.succeeded` | ein neues Deployment ist in der Produktionsumgebung live | nein |
| `deployment.rolled_back` | ein Rollback ist in der Produktionsumgebung live | nein |
| `deployment.created` | ein Deployment wurde in die Warteschlange gestellt | nein |
| `preview.approval_required` | ein Pull Request aus einem Fork wartet auf Ihre Freigabe | ja |
| `job.finished` | ein einmaliger Job wurde abgeschlossen oder ist fehlgeschlagen | nein |
| `service.crashed` | ein live laufender Service in der Produktionsumgebung startet immer wieder neu: 3 Neustarts innerhalb von 10 Minuten oder 4 innerhalb von 30; `data.restarts` enthält die Anzahl und das Zeitfenster, `data.exit` den letzten Exit-Code | ja |
| `service.oom` | einem live laufenden Service in der Produktionsumgebung ist der Arbeitsspeicher ausgegangen, und er wurde neu gestartet; `data.memory.limit_mb` ist sein Limit, `data.memory.plan_limit_mb` der App-Arbeitsspeicher des Projekts in seinem Tarif, `data.memory.instances` die Anzahl der Instanzen, in denen er läuft (sie teilen sich diesen Speicher) | ja |
| `domain.verified` | eine eigene Domain ist verifiziert, und ihr Zertifikat wird ausgestellt | ja |
| `certificate.issued` | eine eigene Domain ist über HTTPS live | ja |
| `domain.failed` | die Einrichtung einer eigenen Domain hängt fest, oder ihre Einträge sind nicht mehr vorhanden | ja |
| `domain.down` | eine live geschaltete eigene Domain antwortet nicht mehr (drei Prüfungen in Folge von außen: keine Verbindung oder ein 5xx); einmal pro Ausfall | ja |
| `domain.recovered` | die Domain antwortet nach einem Ausfall wieder; `data.domain.down_minutes` ist die Dauer | ja |
| `certificate.expiring` | das Zertifikat einer live geschalteten eigenen Domain läuft innerhalb von 7 Tagen ab (die Erneuerung hängt fest) | ja |
| `mail.domain_verified` | eine Absenderdomain für App-E-Mail ist bereit | ja |
| `mail.domain_failed` | eine Absenderdomain kann nicht senden (Einträge nicht mehr vorhanden, Einrichtung abgelaufen, pausiert) | ja |
| `mail.suspended` | der Versand von App-E-Mail wurde ausgesetzt (Bounces oder Beschwerden über dem Schwellenwert) | ja |
| `quota.warning` | ein Limit ist zu 80% erreicht | ja |
| `quota.reached` | ein Limit ist erreicht | ja |
| `project.plan_changed` | ein Projekt wurde in einen anderen Tarif verschoben, zum Beispiel zurück in den kostenlosen Tarif, als ein kostenpflichtiger Vertrag endete | ja |
| `project.paused` | ein kostenloses Projekt wird nach 7 Tagen ohne echten Traffic pausiert | immer |
| `project.deletion_warning` | ein pausiertes kostenloses Projekt wird in 30 oder in 7 Tagen gelöscht; ein aktueller Export seiner Daten wird vorbereitet und steht nach Fertigstellung 7 Tage lang auf der Projektseite zum Download bereit | immer |
| `project.deleted` | ein pausiertes kostenloses Projekt wurde nach sechs Monaten gelöscht | immer |
| `billing.payment_failed` | eine Zahlung ist fehlgeschlagen | immer |
| `database.backup_failed` | das kontinuierliche Backup einer Datenbank schlägt fehl | ja |
| `database.restore_test_failed` | der monatliche Wiederherstellungstest einer Datenbank ist fehlgeschlagen | ja |
| `database.restored` | eine Wiederherstellung ist abgeschlossen | nein |
| `security.scan_findings` | die Prüfung vor dem Deployment hat ein Secret im Code, eine kritische Sicherheitslücke oder eine eingecheckte `.env` gefunden | immer |
| `maintenance.scheduled` | Figala hat eine Wartung der Plattform angekündigt: mindestens 5 Tage im Voraus geplant, bei einem dringenden Sicherheitsfix mit kürzerer Vorlaufzeit; `data.maintenance` enthält den Titel, die Art, den Beginn, das Ende und die betroffenen Komponenten | immer |
| `maintenance.reminder` | die angekündigte Wartung beginnt in 24 Stunden | immer |
| `maintenance.canceled` | die angekündigte Wartung findet nicht statt; `data.maintenance.cancel_reason` nennt den Grund | immer |

`service.crashed` und `service.oom` kommen höchstens einmal pro Stunde und Service, und jedes der beiden höchstens einmal am Tag für dasselbe
Deployment; sie bleiben stumm, während der Service bereitgestellt wird, schläft oder gestoppt ist. Ein Absturz während eines Deployments kommt als `deployment.failed`.

Die E-Mail lässt sich nicht abschalten für `billing.payment_failed`, `security.scan_findings`, die Ereignisse kostenloser Projekte
(`project.paused`, `project.deletion_warning`, `project.deleted`) und Wartungen der Plattform (`maintenance.*`; der Live-Status
und jeder Vorfall stehen auf https://status.getfigala.com). Ein neuer Webhook-, Slack-, Discord- oder Telegram-Kanal erhält
die fehlgeschlagenen und live geschalteten Deployments, Abstürze und Neustarts wegen Speichermangels in der Produktionsumgebung, Previews, die auf Freigabe warten,
Domains, die Ereignisse kostenloser Projekte, fehlschlagende Backups und Wiederherstellungstests, Sicherheitsfunde und Wartungen der Plattform; Sie können das pro
Ereignis ändern.

## Die Webhook-Anfrage

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: Figala-Webhooks/1 (+https://figala.dev/docs/webhooks)
Figala-Event: deployment.failed
Figala-Event-Id: evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB
Figala-Delivery: 01JD7Q2X6B8N4P2R7S5T3V9W1X
Figala-Signature: t=1763812345,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd

{"id":"evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB","type":"deployment.failed","created_at":"2026-11-22T10:12:25.000Z",
 "org":{"id":"…","slug":"acme"},"project":{"id":"…","name":"shop"},
 "data":{"deployment":{"id":"…","status":"failed","trigger":"build","reason":"build.step_failed: …"},
         "service":{"id":"…","name":"web"},"environment":{"id":"…","name":"production","kind":"production"}}}
```

- `id` ist bei jeder Wiederholung desselben Ereignisses gleich: Verarbeiten Sie jede `id` nur einmal.
- `ping` ist das Testereignis (über **Test senden** auf der Seite oder `POST /v1/webhooks/{id}/test`).
- Antworten Sie innerhalb von 10 Sekunden mit einem beliebigen `2xx`. Weiterleitungen werden nicht verfolgt.

## Signatur prüfen

Das Signing-Secret (`fgl_whsec_…`) wird einmal angezeigt, wenn Sie den Webhook anlegen oder sein Secret rotieren. Die Signatur lautet
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Berechnen Sie sie über den unveränderten Body, bevor Sie das JSON parsen, und lehnen Sie
ein `t` ab, das mehr als 5 Minuten von Ihrer Uhr abweicht.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyFigala(header, rawBody, secret, toleranceSeconds = 300) {
  const parts = Object.groupBy(header.split(","), (p) => p.slice(0, p.indexOf("=")));
  const t = Number(parts.t?.[0]?.slice(2));
  if (!Number.isInteger(t) || Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest();
  return (parts.v1 ?? []).some((p) => {
    const got = Buffer.from(p.slice(3), "hex");
    return got.length === expected.length && timingSafeEqual(got, expected);
  });
}
```

Nach einer Rotation des Secrets enthält jede Anfrage 24 Stunden lang zwei `v1`-Werte, einen mit dem neuen und einen mit dem
bisherigen Secret, sodass Sie umstellen können, ohne ein Ereignis zu verpassen.

## Wiederholungen

Eine Zustellung, die kein `2xx` erhält, wird etwa 1 Minute, 5 Minuten, 30 Minuten, 2 Stunden, 6 Stunden, 12 Stunden
und 24 Stunden nach dem Ereignis wiederholt (8 Versuche). Ein `429` mit `Retry-After` wird berücksichtigt. Nach 10 fehlgeschlagenen Zustellungen in Folge
wird der Kanal deaktiviert, und die Inhaber erhalten eine E-Mail; aktivieren Sie ihn auf der Seite wieder. Slack- und Discord-Kanäle werden
sofort deaktiviert, wenn das Ziel nicht mehr existiert (der Kanal wurde archiviert oder der Webhook gelöscht), Telegram-Kanäle, wenn der Bot
blockiert oder aus der Gruppe entfernt wurde. Die letzten 50 Zustellungen eines Kanals mit dem Antwortcode stehen auf der Seite
und unter `GET /v1/notification-channels/{id}/deliveries`; eine fehlgeschlagene Zustellung können Sie erneut senden.

## Webhook-Adressen

Die URL muss mit `https://` beginnen, darf keinen Benutzernamen und kein Passwort enthalten, muss Port 443 oder 1024-65535 verwenden und darf nur auf öffentliche
Adressen auflösen. Das wird beim Hinzufügen des Webhooks und erneut vor jeder Anfrage geprüft, und die Anfrage geht an die
geprüfte Adresse.

## Slack, Discord oder Telegram verbinden

- **Slack:** Legen Sie in Slack einen Incoming Webhook für den Kanal an (eine App mit aktivierten Incoming Webhooks), kopieren Sie seine
  URL und fügen Sie sie auf der Seite unter **Slack** ein.
- **Discord:** Legen Sie in den Kanaleinstellungen unter **Integrationen**, **Webhooks** einen Webhook an, kopieren Sie seine URL und fügen Sie sie unter
  **Discord** ein.
- **Telegram:** Wählen Sie unter **Telegram** die Option **Verbinden**. Der Link öffnet den Figala-Bot; tippen Sie auf **Starten** (oder wählen Sie eine Gruppe, der
  der Bot hinzugefügt werden soll). Der Link ist 30 Minuten gültig und funktioniert einmal.
