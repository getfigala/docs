---
description: Benachrichtigungen von Figala per E-Mail, Webhook, Slack, Discord und Telegram: die Ereignisse, die signierte Webhook-Anfrage und ihre Prüfung, Wiederholungen über 24 Stunden und wie Sie jeden Kanal verbinden.
nav: Benachrichtigungen und Webhooks
updated: 2026-12-23
source: webhooks.md
source_hash: 1c53cdead4126fec
translation: machine
---
# Benachrichtigungen und Webhooks

Figala informiert Sie, wenn etwas Ihre Aufmerksamkeit erfordert: Ein Deployment ist fehlgeschlagen, eine Domain ist live, ein Limit ist fast erreicht, ein
Backup schlägt fehl. Jedes Ereignis kann per E-Mail, als signierter Webhook an Ihren eigenen Endpunkt sowie an Slack, Discord oder
Telegram gesendet werden. Sie wählen dies pro Ereignis auf der Seite **Notifications** in den Einstellungen Ihrer Organisation oder über die
[API](/docs/api).

## Kanäle

| Kanal | So verbinden Sie ihn | Was ankommt |
|---|---|---|
| E-Mail | immer aktiv | eine Nachricht an alle Inhaber und Admins mit verifizierter Adresse |
| Webhook | eine https-URL von Ihnen | ein signierter JSON-`POST` für jedes Ereignis |
| Slack | eine Incoming-Webhook-URL (`https://hooks.slack.com/services/…`) | eine kurze Nachricht mit einem Link |
| Discord | eine Webhook-URL des Kanals (`https://discord.com/api/webhooks/…`) | eine kurze Nachricht mit einem Link; Erwähnungen sind deaktiviert |
| Telegram | ein einmaliger Link zum Figala-Bot, in einem privaten Chat oder einer Gruppe | eine kurze Nachricht mit einem Link |

Eine Organisation kann bis zu 10 Kanäle haben. Ein neuer Slack-, Discord- oder Telegram-Kanal erhält sofort eine Testnachricht.
Ziele werden verschlüsselt gespeichert; das Dashboard und die API zeigen nur den Host und die letzten vier Zeichen.

## Ereignisse

| Ereignis | Wann | Standardmäßig per E-Mail |
|---|---|---|
| `deployment.failed` | ein Build oder ein Start ist fehlgeschlagen, in einer beliebigen Umgebung | ja |
| `deployment.succeeded` | ein neues Deployment ist in der Produktion live | nein |
| `deployment.rolled_back` | ein Rollback ist in der Produktion live | nein |
| `deployment.created` | ein Deployment wurde in die Warteschlange gestellt | nein |
| `preview.approval_required` | ein Pull Request aus einem Fork wartet auf Ihre Freigabe | ja |
| `job.finished` | ein einmaliger Job wurde abgeschlossen oder ist fehlgeschlagen | nein |
| `service.crashed` | ein Live-Service in der Produktion startet immer wieder neu: 3 Neustarts innerhalb von 10 Minuten oder 4 innerhalb von 30; `data.restarts` enthält die Anzahl und das Zeitfenster, `data.exit` den letzten Exit-Code | ja |
| `service.oom` | einem Live-Service in der Produktion ist der Arbeitsspeicher ausgegangen und er wurde neu gestartet; `data.memory.limit_mb` ist sein Limit, `data.memory.plan_limit_mb` der App-Arbeitsspeicher des Projekts in seinem Tarif, `data.memory.instances` die Anzahl der Instanzen, in denen er läuft (sie teilen sich diesen Arbeitsspeicher) | ja |
| `service.down` | eine Live-App eines kostenpflichtigen Projekts antwortet nicht mehr unter ihrer `figala.app`-Adresse (drei Prüfungen in Folge von außen: keine Verbindung oder ein 5xx); einmal pro Ausfall | ja |
| `service.recovered` | die App antwortet nach einem Ausfall wieder; `data.outage.down_minutes` ist die Dauer | ja |
| `service.errors` | viele Anfragen an eine Live-App eines kostenpflichtigen Projekts enden mit einem Serverfehler: mindestens 10 Antworten mit einem 5xx innerhalb von 5 Minuten und mindestens 20% aller Antworten; `data.errors` enthält die Anzahl, die Zahl der Anfragen und den Prozentsatz | ja |
| `domain.verified` | eine eigene Domain ist verifiziert und ihr Zertifikat wird ausgestellt | ja |
| `certificate.issued` | eine eigene Domain ist über HTTPS live | ja |
| `domain.failed` | die Einrichtung einer eigenen Domain hängt fest oder ihre Einträge sind nicht mehr vorhanden | ja |
| `domain.down` | eine eigene Domain, die live ist, antwortet nicht mehr (drei Prüfungen in Folge von außen: keine Verbindung oder ein 5xx); einmal pro Ausfall | ja |
| `domain.recovered` | die Domain antwortet nach einem Ausfall wieder; `data.domain.down_minutes` ist die Dauer | ja |
| `certificate.expiring` | das Zertifikat einer eigenen Domain, die live ist, läuft innerhalb von 7 Tagen ab (die Erneuerung hängt fest) | ja |
| `mail.domain_verified` | eine Absenderdomain für App-E-Mails ist bereit | ja |
| `mail.domain_failed` | eine Absenderdomain kann nicht senden (Einträge nicht mehr vorhanden, Einrichtung abgelaufen, pausiert) | ja |
| `mail.suspended` | der Versand von App-E-Mails wurde gesperrt oder die gemeinsam genutzte Adresse wurde für das Projekt geschlossen (Bounces oder Beschwerden über dem Schwellenwert) | ja |
| `quota.warning` | ein Limit ist zu 80% ausgeschöpft | ja |
| `quota.reached` | ein Limit ist erreicht | ja |
| `project.plan_changed` | ein Projekt ist in einen anderen Tarif gewechselt, zum Beispiel zurück in den kostenlosen Tarif, als ein kostenpflichtiger Vertrag endete | ja |
| `project.paused` | ein kostenloses Projekt wird nach 7 Tagen ohne echten Traffic pausiert | immer |
| `project.deletion_warning` | ein pausiertes kostenloses Projekt wird in 30 oder in 7 Tagen gelöscht; ein aktueller Export seiner Daten wird vorbereitet und kann nach Fertigstellung 7 Tage lang auf der Projektseite heruntergeladen werden | immer |
| `project.deleted` | ein pausiertes kostenloses Projekt wurde nach sechs Monaten gelöscht | immer |
| `billing.payment_failed` | eine Zahlung ist fehlgeschlagen | immer |
| `database.backup_failed` | das kontinuierliche Backup einer Datenbank schlägt fehl | ja |
| `database.restore_test_failed` | der monatliche Wiederherstellungstest einer Datenbank ist fehlgeschlagen | ja |
| `database.restored` | eine Wiederherstellung wurde abgeschlossen | nein |
| `security.scan_findings` | die Prüfung vor dem Bereitstellen hat ein Secret im Code, eine kritische Sicherheitslücke oder eine committete `.env` gefunden | immer |
| `maintenance.scheduled` | Figala hat eine Wartung der Plattform angekündigt: geplant mindestens 5 Tage im Voraus, eine dringende Sicherheitskorrektur mit kürzerer Frist; `data.maintenance` enthält den Titel, die Art, den Beginn, das Ende und die betroffenen Komponenten | immer |
| `maintenance.reminder` | die angekündigte Wartung beginnt in 24 Stunden | immer |
| `maintenance.canceled` | die angekündigte Wartung findet nicht statt; `data.maintenance.cancel_reason` gibt den Grund an | immer |

`service.crashed`, `service.oom` und `service.errors` werden höchstens einmal pro Stunde und Service gesendet, und jedes davon höchstens einmal
pro Tag für dasselbe Deployment; sie bleiben aus, während der Service bereitgestellt wird, schläft oder gestoppt ist. Ein Absturz während des Bereitstellens wird als
`deployment.failed` gemeldet.

Die Verfügbarkeitsprüfung ist ein `GET /` pro Minute von einer Maschine in Helsinki, außerhalb der Plattform. Eine App mit einer eigenen Domain, die live ist, wird
auf dieser Domain geprüft (`domain.down`, `domain.recovered`), jede andere App eines kostenpflichtigen Projekts unter ihrer `figala.app`-Adresse. Jede
Antwort unter 500 gilt als verfügbar, auch eine Anmeldeseite oder ein 404. Apps kostenloser Projekte werden nicht geprüft: Die Anfragen würden sie
wach halten.

E-Mails können nicht deaktiviert werden für `billing.payment_failed`, `security.scan_findings`, die Ereignisse kostenloser Projekte
(`project.paused`, `project.deletion_warning`, `project.deleted`) und die Wartung der Plattform (`maintenance.*`; der aktuelle
Status und alle Vorfälle stehen auf https://status.getfigala.com). Ein neuer Webhook-, Slack-, Discord- oder Telegram-Kanal erhält
die fehlgeschlagenen und die live geschalteten Deployments, Ausfälle, Serverfehler, Abstürze und Neustarts wegen fehlenden Arbeitsspeichers in der Produktion, Previews, die auf Freigabe warten,
Domains, die Ereignisse kostenloser Projekte, fehlschlagende Backups und Wiederherstellungstests, Sicherheitsbefunde und die Wartung der Plattform; Sie können dies pro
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
- `ping` ist das Testereignis (über **Send test** auf der Seite oder `POST /v1/webhooks/{id}/test`).
- Antworten Sie innerhalb von 10 Sekunden mit einem beliebigen `2xx`. Weiterleitungen wird nicht gefolgt.

## Die Signatur prüfen

Das Signatur-Secret (`fgl_whsec_…`) wird einmal angezeigt, wenn Sie den Webhook erstellen oder sein Secret rotieren. Die Signatur ist
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Berechnen Sie sie über den unveränderten Body, bevor Sie das JSON parsen, und lehnen Sie ein
`t` ab, das mehr als 5 Minuten von Ihrer Uhr abweicht.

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
vorherigen Secret, sodass Sie umstellen können, ohne ein Ereignis zu verpassen.

## Wiederholungen

Eine Zustellung, die kein `2xx` erhält, wird etwa 1 Minute, 5 Minuten, 30 Minuten, 2 Stunden, 6 Stunden, 12 Stunden
und 24 Stunden nach dem Ereignis wiederholt (8 Versuche). Ein `429` mit `Retry-After` wird berücksichtigt. Nach 10 fehlgeschlagenen Zustellungen in Folge
wird der Kanal deaktiviert und die Inhaber erhalten eine E-Mail; aktivieren Sie ihn auf der Seite wieder. Slack- und Discord-Kanäle werden
sofort deaktiviert, wenn das Ziel nicht mehr existiert (der Kanal wurde archiviert oder der Webhook gelöscht), Telegram, wenn der Bot
blockiert oder aus der Gruppe entfernt wurde. Die letzten 50 Zustellungen eines Kanals finden Sie mit dem Antwortcode auf der Seite
und unter `GET /v1/notification-channels/{id}/deliveries`; eine fehlgeschlagene Zustellung kann erneut gesendet werden.

## Webhook-Adressen

Die URL muss mit `https://` beginnen, darf weder Benutzernamen noch Passwort enthalten, muss Port 443 oder 1024-65535 verwenden und darf nur zu öffentlichen
Adressen auflösen. Dies wird geprüft, wenn Sie den Webhook hinzufügen, und erneut vor jeder Anfrage, und die Anfrage geht an die
Adresse, die geprüft wurde.

## Slack, Discord oder Telegram verbinden

- **Slack:** Erstellen Sie in Slack einen Incoming Webhook für den Kanal (eine App, in der Incoming Webhooks aktiviert ist), kopieren Sie dessen
  URL und fügen Sie sie auf der Seite unter **Slack** ein.
- **Discord:** Erstellen Sie in den Kanaleinstellungen unter **Integrations**, **Webhooks** einen Webhook, kopieren Sie dessen URL und fügen Sie sie unter
  **Discord** ein.
- **Telegram:** Wählen Sie **Connect** unter **Telegram**. Der Link öffnet den Figala-Bot; drücken Sie **Start** (oder wählen Sie eine Gruppe aus, zu der
  Sie den Bot hinzufügen möchten). Der Link ist 30 Minuten gültig und funktioniert einmal.
