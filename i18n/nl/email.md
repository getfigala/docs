---
description: Transactionele e-mail vanuit je app op Figala: inschakelen, de SMTP-variabelen, je verzenddomein met drie CNAME-records en DMARC, de maandelijkse limieten, bounces en het log.
nav: App-e-mail
updated: 2026-12-05
source: email.md
source_hash: 523119124e08dc2e
translation: machine
---
# App-e-mail

Je app kan transactionele e-mail (bevestigingen van aanmeldingen, wachtwoordresets, ontvangstbewijzen, meldingen) vanaf je eigen
domein via SMTP versturen. Figala neemt het bericht aan, bewaart het tot het is afgeleverd en registreert bounces en klachten. Er
zijn geen mailboxen, er is geen doorsturen en er zijn geen nieuwsbrieven: app-e-mail is voor berichten die één persoon krijgt omdat die
iets in je app heeft gedaan.

## Inschakelen

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Of `figala mail enable` en `figala mail domains add example.com`; met MCP: `mail_setup`. Elke service van het project
krijgt dan eigen SMTP-inloggegevens via deze variabelen:

| Variabele | Waarde |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS vanaf de eerste byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | de inloggegevens van de service |
| `SMTP_FROM` | `noreply@<your domain>` zodra een verzenddomein actief is; daarvoor op het gratis abonnement `<name>@apps.figala.app`, op een betaald abonnement de testafzender |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Verwijs ernaar in `figala.toml` als `${{mail.SMTP_URL}}`. De inloggegevens werken alleen vanuit de eigen
omgeving van die service; een app elders kan ze niet gebruiken.

## Je verzenddomein

De afzender (`From`, en de envelop) moet op een verzenddomein van het project liggen, of op een subdomein daarvan. Voeg het hoofddomein
(`example.com`) toe; Figala geeft drie `CNAME`-records, en een `DMARC`-record als het domein er nog geen heeft:

| Type | Naam | Verwijst naar |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | een naam onder `dk.figala.app` (uit de uitvoer) |
| `CNAME` | `ahasend2._domainkey.example.com` | een naam onder `dk.figala.app` (uit de uitvoer) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (bounces komen hier terug) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, alleen als je nog geen DMARC hebt (aanscherpen is aan jou) |

Je bestaande mail (MX, SPF van je mailboxprovider) verandert niet. `figala mail domains status example.com` (of
`mail_dns_status`) toont elk record met wat DNS er nu op antwoordt.

Zolang een domein niet actief is:

- **Op het gratis abonnement** is er geen eigen verzenddomein (een eigen domein vereist een betaald abonnement). De app verstuurt vanaf
  `<name>@apps.figala.app`, waarbij `<name>` het figala.app-adres van het project is, naar elke ontvanger. Antwoorden gaan naar de
  eigenaar van het project, tenzij de app een eigen `Reply-To` instelt.
- **Op een betaald abonnement** kan de app testberichten versturen vanaf `<project>@sandbox.figala.dev`, alleen naar de geverifieerde adressen
  van het team van het project (50 per dag per project).

## Limieten

- **Per maand**, afhankelijk van het abonnement: gratis 200 (maximaal 50 per dag), Pro 2.500, Business 5.000, Studio 5.000, Agency 10.000
  berichten; meer in pakketten van 10.000 (niet op het gratis abonnement). Bij 80% krijg je een melding; bij 100% weigert de server nieuwe berichten (`550 [mail.quota]`) tot de volgende
  maand of een pakket.
- **In de eerste 14 dagen van een nieuw project**: maximaal 100 berichten per dag op een betaald abonnement (het gratis abonnement blijft op 50 per dag).
- **Eén ontvanger per bericht**, maximaal 10 MB.
- **Bulkverzending wordt geweigerd.** Als hetzelfde bericht binnen een uur naar veel verschillende adressen gaat (20 bij een nieuw
  project), stopt het verzenden voor het project: zo ziet een gekaapt contactformulier eruit.
- Een tijdelijke weigering is `451`: probeer het later opnieuw, zoals SMTP-clients uit zichzelf doen.

## Bounces, klachten en het log

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Een harde bounce of een spamklacht zet het adres op de suppressielijst van het project: berichten aan dat adres worden geweigerd met
`550`, zodat je afzenderreputatie schoon blijft. Werkt het adres weer, verwijder het dan met
`figala mail suppressions remove <address>`. Met MCP: `mail_log`, `mail_suppressions`.

## Uitgaande SMTP naar andere providers

De servers staan geen uitgaande verbindingen naar het internet toe op de poorten 25, 465 en 587. Wil je via een andere
provider versturen (bijvoorbeeld een nieuwsbriefdienst), gebruik dan de HTTP-API van die provider.
