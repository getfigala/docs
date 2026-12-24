---
description: Welke platforms voor app-hosting de e-mail van je app kunnen versturen (inloglinks, bonnetjes), wat het kost en welke de SMTP-poorten 25, 465 en 587 blokkeren.
nav: Hosting die e-mail verstuurt
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: dd3c73349aa08f5b
translation: machine
---
# App-hosting die e-mail kan versturen

**Kort antwoord.** De meeste app-platforms versturen geen e-mail en een aantal blokkeert de SMTP-poorten, dus je app heeft een tweede provider met
een HTTP-API nodig. Bij Figala en Upsun is e-mail vanuit de app onderdeel van het abonnement. Nodion en Scaleway hebben een eigen dienst met een prijs per
bericht, bij Cloudflare zijn 3,000 berichten inbegrepen in Workers Paid, Heroku en Clever Cloud bieden het als add-on aan.

Deze pagina is geschreven door Figala. De feiten over de anderen komen van hun eigen pagina's, gelezen op 23 december 2026 en vermeld
onder [Bronnen](sources.md#hosting-that-sends-email). Het gaat over **transactionele** e-mail: een inloglink, een bonnetje, een melding. Voor nieuwsbrieven heb je op elk platform een
nieuwsbriefdienst nodig.

## Zit e-mail in het abonnement?

| Platform | E-mail vanuit de app | Prijs |
|---|---|---|
| **Figala** | in elk abonnement, via SMTP, vanaf je eigen domein bij de betaalde abonnementen | 200 berichten per maand bij Free, 2,500 bij Pro, 5,000 bij Business |
| **Upsun** | in het abonnement, een relay via SendGrid; geen garantie op aflevering | inbegrepen |
| **Nodion** | eigen SMTP-relay | 0.00025 € per afgeleverd bericht |
| **Scaleway** | eigen dienst, een afzonderlijk product | 300 berichten gratis, daarna 0.25 € per 1,000 |
| **Cloudflare** | eigen dienst bij Workers Paid, via een API of SMTP | 3,000 per maand inbegrepen, daarna $0.35 per 1,000 |
| **Clever Cloud** | een add-on (MailPace) | afhankelijk van de grootte van de add-on |
| **Heroku** | add-ons van andere bedrijven | bepaald door elk bedrijf |
| **Scalingo**, **Hostim.dev** | nee, dat vermelden ze zelf | |
| **Pethost** | niet inbegrepen; het noemt de poorten die werken met een andere provider | |

Voor Render, Railway, Vercel, Fly.io, Sliplane, Northflank en Zerops hebben we in hun documentatie geen eigen e-maildienst
gevonden.

## Welke platforms blokkeren SMTP

Als je framework via SMTP verstuurt, controleer dit dan eerst: de app werkt op je computer, en op de server krijgt de verbinding een
time-out.

| Platform | Poort 25 | Poort 465 | Poort 587 |
|---|---|---|---|
| **Figala** | gesloten | gesloten naar anderen, open naar het eigen `smtp.figala.app` | gesloten |
| **DigitalOcean App Platform** | gesloten | gesloten | gesloten |
| **Pethost** | gesloten | gesloten | gesloten; 2525 en 2587 werken |
| **Railway** bij Free, Trial en Hobby | gesloten | gesloten | gesloten; open vanaf Pro |
| **Render** bij gratis webservices | gesloten | gesloten | gesloten; bij betaalde is alleen 25 gesloten |
| **Scaleway** Serverless Containers | gesloten | gesloten | niet in de lijst met gesloten poorten |
| **Zerops** | gesloten | gesloten | open |
| **Vercel**, **Upsun** | gesloten | open | open |
| **Scalingo**, **Koyeb** | gesloten | niet gedocumenteerd | de aanbevolen poort |
| **Heroku** | gesloten op de Common Runtime | niet gedocumenteerd | niet gedocumenteerd |

Voor Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev en Fly.io hebben we geen lijst met gesloten poorten gevonden.

Platforms sluiten deze poorten omdat één gekaapte app die spam verstuurt het adres verpest voor iedereen op dezelfde server.

## E-mail versturen vanuit je app op Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Na de volgende deployment heeft elke service `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` en
`SMTP_FROM`. Elke library die SMTP ondersteunt, werkt ermee:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Voor je eigen domein voeg je drie `CNAME`-records toe; Figala ondertekent de berichten met DKIM en handelt de bounces af. Je mailbox bij Google
of Microsoft verandert niet. Totdat het domein actief is, verstuurt de app vanaf een adres onder `apps.figala.app`, maximaal 50
berichten per dag en 200 per maand. Al het andere staat op [App-e-mail](../email.md).

Je agent kan het ook doen:

<!-- prompt -->

> Zet e-mail aan voor deze app op Figala, verstuur de wachtwoordreset vanaf example.com en vertel me welke DNS-records ik moet toevoegen.

<!-- /prompt -->

## Wanneer een aparte e-mailprovider beter is

- **Meer dan ongeveer 15,000 berichten per maand,** of een dedicated IP-adres.
- **Nieuwsbrieven en marketing.** Figala weigert bulkverzending: als één bericht naar veel adressen gaat, stopt het versturen.
- **E-mail ontvangen.** Figala ontvangt geen berichten voor je app.
- **Je andere apps versturen al via dezelfde provider.** Gebruik de HTTP-API ervan op Figala; die loopt via poort 443, en die is
  open.

## Vragen

### Heb ik SPF, DKIM en DMARC nodig?

Ja, op elk platform. Zonder deze records komt het bericht in de spammap terecht. Bij Figala bevatten de drie `CNAME`-records SPF en
DKIM, en we tonen een DMARC-record als je domein er geen heeft.

### Wat gebeurt er boven de maandelijkse limiet?

Bij Figala krijg je een melding bij 80%. Bij 100% weigert de server nieuwe berichten met een duidelijke foutmelding tot de volgende maand of totdat je een
pakket van 10,000 koopt. Er wordt niets automatisch in rekening gebracht.

### Kan ik zien of een bericht is aangekomen?

`figala mail log --recipient anna@example.org` toont wat er met elk bericht is gebeurd. Een adres dat een bounce gaf, komt op een
suppressielijst, zodat je domein zijn reputatie behoudt.
