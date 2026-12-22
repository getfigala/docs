---
description: Transaktionale E-Mails aus Ihrer App auf Figala: Aktivierung, die SMTP-Variablen, Ihre Absenderdomain mit drei CNAMEs und DMARC, die monatlichen Limits, Bounces und das Protokoll.
nav: App-E-Mail
updated: 2026-12-05
source: email.md
source_hash: 523119124e08dc2e
translation: machine
---
# App-E-Mail

Ihre App kann transaktionale E-Mails (Registrierungsbestätigungen, Links zum Zurücksetzen von Passwörtern, Belege, Benachrichtigungen)
über SMTP von Ihrer eigenen Domain senden. Figala nimmt die Nachricht an, hält sie vor, bis sie zugestellt ist, und erfasst
Bounces und Beschwerden. Es gibt keine Postfächer, keine Weiterleitung und keine Newsletter: App-E-Mail ist für Nachrichten
gedacht, die eine Person erhält, weil sie in Ihrer App etwas getan hat.

## Aktivieren

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Oder `figala mail enable` und `figala mail domains add example.com`; mit MCP: `mail_setup`. Jeder Service des Projekts
erhält dann über diese Variablen eigene SMTP-Zugangsdaten:

| Variable | Wert |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS ab dem ersten Byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | die Zugangsdaten des Service |
| `SMTP_FROM` | `noreply@<your domain>`, sobald eine Absenderdomain aktiv ist; davor im kostenlosen Tarif `<name>@apps.figala.app`, in einem kostenpflichtigen Tarif der Testabsender |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

In `figala.toml` referenzieren Sie sie als `${{mail.SMTP_URL}}`. Die Zugangsdaten funktionieren nur aus der eigenen
Umgebung dieses Service; eine App an anderer Stelle kann sie nicht verwenden.

## Ihre Absenderdomain

Der Absender (`From` sowie der Envelope) muss auf einer Absenderdomain des Projekts oder einer ihrer Subdomains liegen. Fügen Sie die Root-Domain
(`example.com`) hinzu; Figala nennt Ihnen drei `CNAME`-Einträge und einen `DMARC`-Eintrag, falls die Domain noch keinen hat:

| Typ | Name | Zeigt auf |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | einen Namen unter `dk.figala.app` (aus der Ausgabe) |
| `CNAME` | `ahasend2._domainkey.example.com` | einen Namen unter `dk.figala.app` (aus der Ausgabe) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (hierhin kommen Bounces zurück) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, nur wenn Sie noch kein DMARC haben (eine Verschärfung liegt bei Ihnen) |

Ihre bestehende E-Mail-Einrichtung (MX, SPF Ihres Postfachanbieters) ändert sich nicht. `figala mail domains status example.com` (oder
`mail_dns_status`) zeigt jeden Eintrag zusammen mit der aktuellen Antwort des DNS.

Solange keine Domain aktiv ist:

- **Im kostenlosen Tarif** gibt es keine eigene Absenderdomain (eine eigene Domain erfordert einen kostenpflichtigen Tarif). Die App sendet von
  `<name>@apps.figala.app`, wobei `<name>` die figala.app-Adresse des Projekts ist, an beliebige Empfänger. Antworten gehen an den
  Inhaber des Projekts, sofern die App kein eigenes `Reply-To` setzt.
- **In einem kostenpflichtigen Tarif** kann die App Testnachrichten von `<project>@sandbox.figala.dev` senden, nur an die verifizierten Adressen
  des Projektteams (50 pro Tag und Projekt).

## Limits

- **Pro Monat**, je nach Tarif: kostenloser Tarif 200 (höchstens 50 pro Tag), Pro 2.500, Business 5.000, Studio 5.000, Agency 10.000
  Nachrichten; mehr in Paketen zu je 10.000 (nicht im kostenlosen Tarif). Bei 80 % erhalten Sie einen Hinweis; bei 100 % lehnt der Server neue Nachrichten ab (`550 [mail.quota]`), bis der nächste
  Monat beginnt oder ein Paket hinzukommt.
- **In den ersten 14 Tagen eines neuen Projekts**: höchstens 100 Nachrichten pro Tag in einem kostenpflichtigen Tarif (im kostenlosen Tarif bleibt es bei 50 pro Tag).
- **Ein Empfänger pro Nachricht**, höchstens 10 MB.
- **Massenversand wird abgelehnt.** Geht dieselbe Nachricht innerhalb einer Stunde an viele verschiedene Adressen (20 bei einem neuen
  Projekt), wird der Versand für das Projekt gestoppt: So sieht ein gekapertes Kontaktformular aus.
- Eine vorübergehende Ablehnung erfolgt mit `451`: Senden Sie später erneut, wie es SMTP-Clients von selbst tun.

## Bounces, Beschwerden und das Protokoll

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Ein Hard Bounce oder eine Spam-Beschwerde setzt die Adresse auf die Sperrliste des Projekts: Nachrichten an sie werden mit
`550` abgelehnt, sodass Ihre Absenderreputation sauber bleibt. Funktioniert die Adresse wieder, entfernen Sie sie mit
`figala mail suppressions remove <address>`. Mit MCP: `mail_log`, `mail_suppressions`.

## Ausgehendes SMTP zu anderen Anbietern

Die Server erlauben keine ausgehenden Verbindungen ins Internet auf den Ports 25, 465 und 587. Um über einen anderen
Anbieter zu senden (zum Beispiel einen Newsletter-Dienst), verwenden Sie dessen HTTP-API.
