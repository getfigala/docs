---
description: Transaktionale E-Mails aus Ihrer App auf Figala: Aktivierung, die SMTP-Variablen, Ihre Absenderdomain mit drei CNAMEs und DMARC, die monatlichen Limits, Bounces und das Protokoll.
nav: App-E-Mail
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# App-E-Mail

Ihre App kann transaktionale E-Mails (Registrierungsbestätigungen, Passwortzurücksetzungen, Belege, Benachrichtigungen) von Ihrer eigenen
Domain über SMTP senden. Figala nimmt die Nachricht an, bewahrt sie auf, bis sie zugestellt ist, und erfasst Bounces und Beschwerden. Es
gibt keine Postfächer, keine Weiterleitung und keine Newsletter: App-E-Mail ist für Nachrichten gedacht, die eine einzelne Person erhält, weil sie
etwas in Ihrer App getan hat.

## Aktivieren

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Oder `figala mail enable` und `figala mail domains add example.com`; mit MCP: `mail_setup`. Jeder Service des Projekts
erhält dann über diese Variablen seine eigenen SMTP-Zugangsdaten:

| Variable | Wert |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS ab dem ersten Byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | die Zugangsdaten des Service |
| `SMTP_FROM` | `noreply@<your domain>`, sobald eine Absenderdomain aktiv ist; davor die gemeinsame Adresse, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Referenzieren Sie sie in `figala.toml` als `${{mail.SMTP_URL}}`. Die Zugangsdaten funktionieren nur aus der eigenen
Umgebung dieses Service; eine App an anderer Stelle kann sie nicht verwenden.

## Ihre Absenderdomain

Der Absender (`From` und der Envelope) muss auf einer Absenderdomain des Projekts oder einer Subdomain davon liegen. Fügen Sie die Stammdomain
(`example.com`) hinzu; Figala gibt drei `CNAME`-Einträge aus und einen `DMARC`-Eintrag, falls die Domain keinen hat:

| Typ | Name | Zeigt auf |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | einen Namen unter `dk.figala.app` (aus der Ausgabe) |
| `CNAME` | `ahasend2._domainkey.example.com` | einen Namen unter `dk.figala.app` (aus der Ausgabe) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (Bounces kommen hierher zurück) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, nur wenn Sie noch kein DMARC haben (eine Verschärfung liegt bei Ihnen) |

Die Ausgabe nennt Ihren DNS-Anbieter, verlinkt auf dessen DNS-Seite und gibt die Namen der Einträge so an, wie diese Seite sie verlangt
([Eigene Domains](domains.md) enthält mehr dazu). Belassen Sie diese `CNAME`-Einträge bei Cloudflare auf „DNS only“ (graue Wolke).

Ihre bestehende E-Mail (MX, SPF Ihres Postfachanbieters) ändert sich nicht. `figala mail domains status example.com` (oder
`mail_dns_status`) zeigt jeden Eintrag zusammen mit der aktuellen Antwort des DNS.

## Bevor Ihre Domain aktiv ist

Die App sendet von der gemeinsamen Adresse `<name>@apps.figala.app`, wobei `<name>` die figala.app-Adresse des Projekts ist, an beliebige
Empfänger. Antworten gehen an den Inhaber des Projekts, sofern die App kein eigenes `Reply-To` setzt. Die Regeln für diese Adresse sind
in jedem Tarif gleich:

- höchstens **50 Nachrichten pro Tag und 200 pro Monat** je Projekt;
- eine Spam-Beschwerde oder drei Bounces innerhalb von 30 Tagen sperren sie für das Projekt, weil sich alle Apps auf der Adresse deren
  Reputation teilen. In einem kostenpflichtigen Tarif sendet Ihre eigene Domain weiter; im kostenlosen Tarif wird der Versand angehalten, bis wir den Fall geprüft haben.

Im kostenlosen Tarif ist dies der einzige Absender: Eine eigene Absenderdomain erfordert einen kostenpflichtigen Tarif. In einem kostenpflichtigen Tarif gilt: Sobald Ihre Domain
aktiv ist, **stellen Sie erneut bereit**: Das Deployment trägt die neue Adresse in `SMTP_FROM` ein. Bis dahin kann die laufende App weiter
von der gemeinsamen Adresse senden.

## Limits

- **Pro Monat**, je nach Tarif: kostenlos 200 (höchstens 50 pro Tag), Pro 2.500, Business 5.000, Studio 5.000, Agency 15.000
  Nachrichten; mehr in Paketen zu 10.000 (nicht im kostenlosen Tarif). Bei 80 % erhalten Sie einen Hinweis; bei 100 % lehnt der Server neue Nachrichten ab (`550 [mail.quota]`), bis der nächste
  Monat beginnt oder ein Paket hinzukommt. Von der gemeinsamen Adresse höchstens 200 davon.
- **In den ersten 14 Tagen eines neuen Projekts**: höchstens 100 Nachrichten pro Tag in einem kostenpflichtigen Tarif (im kostenlosen Tarif bleibt es bei 50 pro Tag). Danach
  gibt es kein Tageslimit: Es zählt das Monatslimit, und höchstens ein Viertel davon geht innerhalb einer Stunde hinaus (darüber `451`).
- **Ein Empfänger pro Nachricht**, höchstens 10 MB.
- **Massenversand wird abgelehnt.** Wenn dieselbe Nachricht innerhalb einer Stunde an viele verschiedene Adressen geht (20 bei einem neuen
  Projekt), wird der Versand für das Projekt angehalten: So sieht ein gekapertes Kontaktformular aus.
- Eine vorübergehende Ablehnung ist `451`: Versuchen Sie es später erneut, wie es SMTP-Clients von selbst tun.

## Bounces, Beschwerden und das Protokoll

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Ein Hard Bounce oder eine Spam-Beschwerde setzt die Adresse auf die Sperrliste des Projekts: Nachrichten an sie werden mit
`550` abgelehnt, damit Ihre Absenderreputation intakt bleibt. Wenn die Adresse wieder funktioniert, entfernen Sie sie mit
`figala mail suppressions remove <address>`. Mit MCP: `mail_log`, `mail_suppressions`.

## Ausgehendes SMTP zu anderen Anbietern

Die Server lassen keine ausgehenden Verbindungen über die Ports 25, 465 und 587 ins Internet zu. Um über einen anderen
Anbieter zu senden (zum Beispiel einen Newsletter-Dienst), verwenden Sie dessen HTTP-API.
