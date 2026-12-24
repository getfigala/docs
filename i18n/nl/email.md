---
description: Transactionele e-mail vanuit je app op Figala: inschakelen, de SMTP-variabelen, je verzenddomein met drie CNAME's en DMARC, de maandlimieten, bounces en het logboek.
nav: App-e-mail
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# App-e-mail

Je app kan via SMTP transactionele e-mail (aanmeldbevestigingen, wachtwoordresets, betaalbewijzen, meldingen) versturen vanaf je eigen
domein. Figala neemt het bericht aan, bewaart het tot het is afgeleverd en registreert bounces en klachten. Er
zijn geen mailboxen, er is geen doorsturing en er zijn geen nieuwsbrieven: app-e-mail is voor berichten die één persoon krijgt omdat die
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
| `SMTP_FROM` | `noreply@<your domain>` zodra een verzenddomein actief is; daarvoor het gedeelde adres, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Verwijs ernaar in `figala.toml` als `${{mail.SMTP_URL}}`. De inloggegevens werken alleen vanuit de eigen omgeving van die
service; een app die ergens anders draait, kan ze niet gebruiken.

## Je verzenddomein

De afzender (`From`, en de envelop) moet op een verzenddomein van het project staan, of op een subdomein daarvan. Voeg het hoofddomein
(`example.com`) toe; Figala geeft drie `CNAME`-records, en een `DMARC`-record als het domein er geen heeft:

| Type | Naam | Verwijst naar |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | een naam onder `dk.figala.app` (uit de uitvoer) |
| `CNAME` | `ahasend2._domainkey.example.com` | een naam onder `dk.figala.app` (uit de uitvoer) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (bounces komen hier terug) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, alleen als je nog geen DMARC hebt (of je dit strenger instelt, bepaal je zelf) |

De uitvoer noemt je DNS-provider, linkt naar de DNS-pagina ervan en geeft de recordnamen zoals die pagina ze
vraagt ([Eigen domeinen](domains.md) vertelt meer). Laat deze `CNAME`-records bij Cloudflare op DNS only staan (grijze wolk).

Je bestaande e-mail (MX, SPF van je mailboxprovider) verandert niet. `figala mail domains status example.com` (of
`mail_dns_status`) toont elk record met wat DNS nu antwoordt.

## Voordat je domein actief is

De app verstuurt vanaf het gedeelde adres `<name>@apps.figala.app`, waarbij `<name>` het figala.app-adres van het project is, naar elke
ontvanger. Antwoorden gaan naar de eigenaar van het project, tenzij de app een eigen `Reply-To` instelt. De regels voor dit adres zijn
bij elk abonnement hetzelfde:

- maximaal **50 berichten per dag en 200 per maand** per project;
- één spamklacht of drie bounces in 30 dagen sluiten het adres af voor het project, omdat elke app op het adres dezelfde
  reputatie deelt. Met een betaald abonnement blijft je eigen domein versturen; met het gratis abonnement stopt het versturen tot wij het hebben beoordeeld.

Met het gratis abonnement is dit de enige afzender: voor een eigen verzenddomein is een betaald abonnement nodig. Met een betaald abonnement geldt: zodra je domein
actief is, **deploy je opnieuw**: de deployment zet het nieuwe adres in `SMTP_FROM`. Tot die tijd kan de draaiende app blijven versturen
vanaf het gedeelde adres.

## Limieten

- **Per maand**, bij het abonnement: gratis 200 (maximaal 50 per dag), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  berichten; meer in pakketten van 10,000 (niet bij het gratis abonnement). Bij 80% krijg je een melding; bij 100% weigert de server nieuwe berichten (`550 [mail.quota]`) tot de volgende
  maand of een pakket. Vanaf het gedeelde adres maximaal 200 hiervan.
- **In de eerste 14 dagen van een nieuw project**: maximaal 100 berichten per dag met een betaald abonnement (het gratis abonnement blijft op 50 per dag). Daarna
  is er geen daglimiet: de maandlimiet telt, en maximaal een kwart daarvan gaat in één uur de deur uit (`451` daarboven).
- **Eén ontvanger per bericht**, maximaal 10 MB.
- **Bulkverzending wordt geweigerd.** Als hetzelfde bericht binnen een uur naar veel verschillende adressen gaat (20 voor een nieuw
  project), stopt het versturen voor het project: zo ziet een gekaapt contactformulier eruit.
- Een tijdelijke weigering is `451`: probeer het later opnieuw, zoals SMTP-clients uit zichzelf doen.

## Bounces, klachten en het logboek

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Een harde bounce of een spamklacht zet het adres op de onderdrukkingslijst van het project: berichten ernaartoe worden geweigerd met
`550`, zodat je afzenderreputatie schoon blijft. Als het adres weer werkt, verwijder je het met
`figala mail suppressions remove <address>`. Met MCP: `mail_log`, `mail_suppressions`.

## Uitgaande SMTP naar andere providers

De servers staan geen uitgaande verbindingen naar het internet toe op de poorten 25, 465 en 587. Gebruik de HTTP-API van een andere
provider (bijvoorbeeld een nieuwsbriefdienst) om daarmee te versturen.
