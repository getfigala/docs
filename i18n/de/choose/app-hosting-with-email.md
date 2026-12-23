---
description: Welche App-Hosting-Plattformen die E-Mails Ihrer App senden können (Anmeldelinks, Belege), was das kostet und welche die SMTP-Ports 25, 465 und 587 sperren.
nav: Hosting mit E-Mail-Versand
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: 13ae849d9fe97449
translation: machine
---
# App-Hosting, das E-Mails senden kann

**Kurze Antwort.** Die meisten App-Plattformen senden keine E-Mails, und mehrere sperren die SMTP-Ports, sodass Ihre App einen zweiten Anbieter mit
einer HTTP-API benötigt. Bei Figala und Upsun ist E-Mail aus der App Teil des Tarifs. Nodion und Scaleway haben einen eigenen Dienst mit einem Preis pro
Nachricht, Cloudflare enthält 3,000 Nachrichten in Workers Paid, Heroku und Clever Cloud bieten E-Mail als Add-on an.

Diese Seite wurde von Figala verfasst. Die Angaben zu den anderen Anbietern stammen von deren eigenen Seiten, gelesen am 23. Dezember 2026 und aufgeführt
unter [Quellen](sources.md#hosting-that-sends-email). Es geht um **transaktionale** E-Mails: einen Anmeldelink, einen Beleg, eine Benachrichtigung. Newsletter benötigen
auf jeder Plattform einen Newsletter-Dienst.

## Ist E-Mail im Tarif enthalten?

| Plattform | E-Mail aus der App | Preis |
|---|---|---|
| **Figala** | in jedem Tarif, über SMTP, in den kostenpflichtigen Tarifen von Ihrer eigenen Domain | 200 Nachrichten pro Monat in Free, 2,500 in Pro, 5,000 in Business |
| **Upsun** | im Tarif, ein Relay über SendGrid; keine Zustellgarantie | enthalten |
| **Nodion** | eigenes SMTP-Relay | 0.00025 € pro zugestellter Nachricht |
| **Scaleway** | eigener Dienst, ein separates Produkt | 300 Nachrichten kostenlos, danach 0.25 € pro 1,000 |
| **Cloudflare** | eigener Dienst mit Workers Paid, über eine API oder SMTP | 3,000 pro Monat enthalten, danach $0.35 pro 1,000 |
| **Clever Cloud** | ein Add-on (MailPace) | nach Größe des Add-ons |
| **Heroku** | Add-ons anderer Unternehmen | vom jeweiligen Unternehmen festgelegt |
| **Scalingo**, **Hostim.dev** | nein, laut eigener Aussage | |
| **Pethost** | nicht enthalten; nennt die Ports, die mit einem anderen Anbieter funktionieren | |

Für Render, Railway, Vercel, Fly.io, Sliplane, Northflank und Zerops haben wir in deren Dokumentation keinen eigenen E-Mail-Dienst
gefunden.

## Welche Plattformen SMTP sperren

Wenn Ihr Framework über SMTP sendet, prüfen Sie dies zuerst: Die App funktioniert auf Ihrem Computer, und auf dem Server läuft die Verbindung in ein
Timeout.

| Plattform | Port 25 | Port 465 | Port 587 |
|---|---|---|---|
| **Figala** | gesperrt | zu anderen gesperrt, offen zum eigenen `smtp.figala.app` | gesperrt |
| **DigitalOcean App Platform** | gesperrt | gesperrt | gesperrt |
| **Pethost** | gesperrt | gesperrt | gesperrt; 2525 und 2587 funktionieren |
| **Railway** mit Free, Trial und Hobby | gesperrt | gesperrt | gesperrt; offen ab Pro |
| **Render** bei kostenlosen Web-Services | gesperrt | gesperrt | gesperrt; bei kostenpflichtigen ist nur 25 gesperrt |
| **Scaleway** Serverless Containers | gesperrt | gesperrt | nicht in der Liste der gesperrten Ports |
| **Zerops** | gesperrt | gesperrt | offen |
| **Vercel**, **Upsun** | gesperrt | offen | offen |
| **Scalingo**, **Koyeb** | gesperrt | nicht dokumentiert | der empfohlene Port |
| **Heroku** | in der Common Runtime gesperrt | nicht dokumentiert | nicht dokumentiert |

Für Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev und Fly.io haben wir keine Liste gesperrter Ports gefunden.

Plattformen sperren diese Ports, weil eine einzige gekaperte App, die Spam sendet, den Ruf der Adresse für alle auf demselben Server ruiniert.

## E-Mails aus Ihrer App auf Figala senden

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Nach dem nächsten Deployment verfügt jeder Service über `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` und
`SMTP_FROM`. Jede Bibliothek, die SMTP spricht, funktioniert damit:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Für Ihre eigene Domain fügen Sie drei `CNAME`-Einträge hinzu; Figala signiert die Nachrichten mit DKIM und verarbeitet die Bounces. Ihr Postfach bei Google
oder Microsoft ändert sich nicht. Bis die Domain aktiv ist, sendet der kostenlose Tarif von einer Adresse unter `apps.figala.app`, und ein kostenpflichtiger
Tarif sendet Testnachrichten an Ihr Team. Alles Weitere finden Sie unter [App-E-Mail](../email.md).

Ihr Agent kann das ebenfalls erledigen:

<!-- prompt -->

> Aktiviere E-Mail für diese App auf Figala, sende die E-Mail zum Zurücksetzen des Passworts von example.com und sag mir, welche DNS-Einträge ich hinzufügen muss.

<!-- /prompt -->

## Wann ein separater E-Mail-Anbieter besser ist

- **Mehr als etwa 15,000 Nachrichten pro Monat** oder eine dedizierte IP-Adresse.
- **Newsletter und Marketing.** Figala lehnt Massenversand ab: Wenn eine Nachricht an viele Adressen geht, wird der Versand gestoppt.
- **E-Mails empfangen.** Figala empfängt keine Nachrichten für Ihre App.
- **Ihre anderen Apps senden bereits über denselben Anbieter.** Verwenden Sie dessen HTTP-API auf Figala; sie läuft über Port 443, der
  offen ist.

## Fragen

### Benötige ich SPF, DKIM und DMARC?

Ja, auf jeder Plattform. Ohne sie landet die Nachricht im Spam-Ordner. Bei Figala enthalten die drei `CNAME`-Einträge SPF und
DKIM, und wir zeigen einen DMARC-Eintrag an, wenn Ihre Domain keinen hat.

### Was passiert oberhalb des monatlichen Limits?

Bei Figala erhalten Sie bei 80% einen Hinweis. Bei 100% lehnt der Server neue Nachrichten mit einer eindeutigen Fehlermeldung ab, bis der nächste Monat beginnt oder bis Sie ein
Paket mit 10,000 Nachrichten kaufen. Es gibt keine automatische Abbuchung.

### Kann ich sehen, ob eine Nachricht angekommen ist?

`figala mail log --recipient anna@example.org` zeigt, was mit jeder Nachricht geschehen ist. Eine Adresse, bei der ein Bounce aufgetreten ist, kommt auf eine
Sperrliste, damit Ihre Domain ihre Reputation behält.
