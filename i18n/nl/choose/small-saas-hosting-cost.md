---
description: Eén kleine SaaS (web, worker, cron elk uur, Postgres met herstel naar een tijdstip, bestanden, 2,000 e-mails) doorgerekend bij zeven hostingplatforms, post voor post, plus de goedkoopste Postgres-abonnementen met herstel naar een tijdstip.
nav: Wat een kleine SaaS kost
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Wat het kost om een kleine SaaS te hosten

**Kort antwoord.** Voor een webservice, een worker, een cronjob die elk uur draait, Postgres met herstel naar een tijdstip, wat bestanden en 2,000
e-mails per maand komen we uit op 12 € bij Figala Pro, 15 € op je eigen server met Coolify, 20 tot 31 € bij Railway, 43 € bij Fly.io, 48 €
bij Render, 60 € bij Heroku en 75 tot 143 € bij Vercel met Neon. De database met herstel is meestal de grootste post. E-mail is
bij Figala inbegrepen en komt er bij de andere bij.

Deze pagina is geschreven door Figala. De berekening gebruikt de openbare prijslijsten van de aanbieders, gelezen op 22 december 2026 en vermeld
onder [Bronnen](sources.md#what-a-small-saas-costs). We lezen ze elke maand opnieuw.

## De workload

| Onderdeel | Omvang |
|---|---|
| Webservice, altijd aan | 0.5 vCPU, 512 MB |
| Worker, altijd aan | 0.25 vCPU, 256 MB |
| Cronjob | één minuut per uur |
| Postgres | 2 GB, dagelijkse back-ups en herstel naar een tijdstip |
| Bestanden | 5 GB |
| Verkeer | 50 GB uitgaand |
| E-mail | 2,000 berichten |
| Team | twee personen |
| Regio | in de EU |

## De rekening, per maand, zonder btw

| Platform | Totaal | In de valuta van de aanbieder | De grootste post | Herstelvenster | E-mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | het abonnement; alles zit erin | elke seconde van 14 dagen | inbegrepen, 2,500 |
| **Coolify Cloud** met een Hetzner-server | **14.67 €** | $5 + 9.99 € | de server; updates, back-ups en incidenten zijn jouw werk | alleen geplande dumps | extra |
| **Railway** Pro | **20.02 tot 31.38 €** | $21.40 tot $33.54 | web en database; hangt af van hoe druk de processor het heeft | ongeveer 4 weken | extra |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, met een standby-machine | 10 dagen | extra |
| **Render** Pro | **47.94 €** | $51.25 | de workspace voor twee personen, $25 | 7 dagen | extra |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | tot 4 dagen | extra |
| **Vercel** Pro met Neon | **75.20 tot 142.95 €** | $80.39 tot $152.81 | twee seats en de processortijd | 7 dagen | extra |

Omgerekend tegen de koers van de Europese Centrale Bank van 22 december 2026: 1 € = $1.069. E-mail die **extra** is, betekent een tweede aanbieder:
Resend is bijvoorbeeld gratis tot 100 e-mails per dag en kost daarboven $20 per maand.

Elke post, met de aanname die eronder ligt, staat op onze vergelijkingspagina's: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) en
[Coolify](https://figala.dev/compare/coolify). Ze laten ook een hobbyproject en een bureau met tien sites zien, en waar het andere
platform beter uitkomt.

## Hoe het totaal lager kan uitvallen

- **Zonder herstel naar een tijdstip.** Met alleen dagelijkse back-ups kost Heroku $23.12, en Fly.io veel minder met een Postgres die je
  zelf op een machine draait. Je kunt dan tot een dag aan gegevens verliezen.
- **In je eentje.** De workspace van Render voor één persoon heeft geen maandelijkse kosten: het totaal is dan ongeveer $29, met minder inbegrepen verkeer en
  een herstelvenster van 3 dagen.
- **Op je eigen server.** De server is goedkoop; jouw tijd is de prijs. Reken de updates mee, de back-up die je moet testen, en
  wie er wakker is als de schijf vol is.
- **Met een gratis abonnement.** Voor een test of een zijproject. Dat van Figala heeft een webservice, een cronjob en een Postgres met dagelijkse
  back-ups voor 0 €, maar geen aparte worker en geen eigen domein, en de app gaat in slaapstand als niemand hem bezoekt.

## Hoe het totaal hoger kan uitvallen

- **Verkeer.** 50 GB is weinig. Platforms die naar gebruik afrekenen en platforms met een inbegrepen hoeveelheid brengen elke GB daarboven in rekening. Zie
  [App-hosting met een vaste prijs](fixed-price-app-hosting.md).
- **Meer geheugen.** Bij vaste abonnementen stap je over naar een groter abonnement; bij afrekening naar gebruik volgt de rekening het geheugen.
- **Een tweede omgeving.** Een staging-kopie verdubbelt op de meeste platforms de webservice, de worker en de database.
- **Mensen.** Sommige platforms rekenen per seat.

## Postgres met herstel naar een tijdstip: de kleinste abonnementen

Een dagelijkse back-up geeft je de afgelopen nacht terug. Herstel naar een tijdstip geeft je de minuut vóór de verkeerde `DELETE` terug. Dit zijn de
kleinste abonnementen waarbij we het gedocumenteerd vonden:

| Database | Kleinste abonnement met deze functie | Prijs per maand | Hoe ver terug |
|---|---|---|---|
| **Neon** | Free | $0 | 6 uur |
| **Nodion** | 256 MB met de back-upoptie | 1.80 € | 7 dagen |
| **PlanetScale Postgres** | PS-5, één node | $5 | 2 dagen |
| **Render** | 256 MB in een Hobby-workspace | $6 | 3 dagen |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 dagen |
| **Crunchy Bridge** | Hobby-0 | $9 en opslag | 10 dagen |
| **UpCloud** | Developer, 1 GB | 9 € | 3 dagen |
| **Figala** Pro | 512 MB, in het abonnement met de app | 12 € | 14 dagen |
| **DigitalOcean** | één node, 1 GB | $15 | 7 dagen |
| **Sliplane** | PG Starter | 19 € | 7 dagen |
| **Ubicloud** | hobby-1 | $19.54 | 7 dagen |
| **Fly.io** | Managed Postgres Basic | $38 en opslag | 10 dagen |
| **Heroku** | Standard-0 | $50 | tot 4 dagen |
| **Aiven** | Startup | $75 | 2 dagen |
| **Supabase** | Pro met de add-on | $125 | 7 dagen |

Railway bewaart ongeveer vier weken zonder aparte kosten, maar brengt de gebruikte opslag in rekening; het staat standaard uit. Hostim.dev zegt
dat het dit niet heeft. Voor Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio en Ploi Cloud vonden we er niets over in hun
documentatie.

Stel nog drie vragen: komt het herstel **naast** de draaiende database of eroverheen, hoe lang duurt het, en heeft
iemand het geprobeerd. Bij Figala komt het in een nieuwe database naast de oude; je vergelijkt de twee en schakelt dan over. Eén keer per maand
herstellen we de back-up van elke betaalde Postgres in een tijdelijk cluster en tellen we de tabellen en rijen, en het resultaat staat op de
pagina van de database. [Databases](../databases.md)

## Vragen

### Waarom is de database zo duur?

Een beheerde Postgres is een machine op zichzelf, vaak met een standby, en iemand bewaart de back-ups. Bij Figala Pro heeft de
database 512 MB geheugen en geen standby; een standby op een tweede machine krijg je bij Business, 49 €.

### Is 12 € genoeg als de app groeit?

Pro heeft 1 GB geheugen en 2 vCPU voor de app, 5 GB database en 500 GB verkeer. Daarboven is de volgende stap Business,
of een add-on. De app krijgt niet vanzelf een factuur: hij bereikt een limiet, je krijgt een melding en jij beslist.

### Kan ik de cijfers controleren?

Ja. De [bronnen](sources.md#what-a-small-saas-costs) zijn openbaar, de aannames staan op de vergelijkingspagina's. Als je een fout vindt, schrijf dan naar support@figala.dev en we
corrigeren die.
