---
description: Apphosting met een vaste maandprijs in plaats van facturering op basis van gebruik: wat er in de prijs zit, wat er boven de limiet gebeurt en welke "vaste" prijzen toch verkeerskosten hebben.
nav: Apphosting met vaste prijs
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# Apphosting met een vaste maandprijs

**Kort antwoord.** Figala, Pethost, Sliplane en Hostim.dev verkopen apphosting voor een prijs die niet meegroeit met het verkeer. Render
en DigitalOcean App Platform hebben vaste prijzen per instance met verkeerskosten boven een inbegrepen hoeveelheid, dus hun factuur kan groeien.
Railway, Vercel, Fly.io, Northflank en Upsun factureren wat je gebruikt. Bij een vaste prijs is de vraag die je moet stellen: wat gebeurt er bij
de limiet?

Deze pagina is geschreven door Figala. De feiten over de anderen komen van hun eigen pagina's, gelezen op 23 december 2026 en vermeld
onder [Bronnen](sources.md#fixed-price-app-hosting). Prijzen zijn per maand, exclusief btw.

## Prijzen die niet groeien

| Platform | Prijs | Wat je krijgt | Database | Bij de limiet |
|---|---|---|---|---|
| **Figala** Pro | 12 € per project | tot 3 services in 1 GB geheugen en 2 vCPU, een eigen domein, 2,500 e-mails, 25 GB aan bestanden, 500 GB verkeer | Postgres, MariaDB of Valkey inbegrepen, Postgres met herstel naar elke seconde van 14 dagen | de app wordt trager of start opnieuw; je krijgt een melding bij 80%; geen kosten voor overschrijding |
| **Figala** Studio | 39 € | hetzelfde voor meerdere projecten uit één pool, 4 met een eigen domein | inbegrepen | hetzelfde |
| **Pethost** Starter | 9.99 € | een machine met 2 vCPU, 3 GB geheugen en 30 GB schijfruimte, voor zoveel projecten als erop passen | op dezelfde machine | boven een daggemiddelde van 100 Mbit/s wordt de machine vertraagd tot 100 Mbit/s; geen extra factuur |
| **Sliplane** Starter-server | 9 € | 1 vCPU, 1 GB geheugen, 20 GB schijfruimte, een willekeurig aantal services | je eigen container; beheerde Postgres vanaf 19 € | geen harde limiet op verkeer; onder 1 TB is "duidelijk prima", blijvende overschrijding wordt met je besproken |
| **Hostim.dev** | vanaf 2.50 € per app | 1 vCPU, 1 GB geheugen | Postgres met 256 MB voor 0 €, 1 GB voor 1 € | verkeer wordt niet gemeten; de voorwaarden staan opschorting bij buitensporig gebruik toe, zonder een getal te noemen |
| **Coolify Cloud** | $5 voor twee servers | het beheerpaneel; je brengt zelf de servers mee | op je server | de regels van je eigen server |

## Vaste prijs, met kosten boven een inbegrepen hoeveelheid

| Platform | Prijs | Inbegrepen verkeer | Daarboven |
|---|---|---|---|
| **Render** | $7 voor een app met 512 MB; Postgres vanaf $6 | 5 GB op Hobby, 25 GB op Pro | $0.15 per GB |
| **DigitalOcean App Platform** | $5 voor een app met 512 MiB; een ontwikkeldatabase voor $7, een beheerde vanaf $15 | 50 GiB | $0.02 per GiB |
| **Dokploy Cloud** Hobby | $19.99 met een server | 2 TB | $0.03 per GB |

**Heroku** zit tussen de twee in: een Basic-dyno kost $7 en een Essential-0 Postgres $5, en het verkeer heeft een zachte limiet van 2 TB
per app; we hebben geen kosten per GB gevonden. **Hostinger** biedt webapps aan vanaf $3.99 per maand als je 48 maanden vooruitbetaalt, met verlenging voor
$16.99; de database is MySQL.

## De drie vragen

1. **Kan de factuur vanzelf groeien?** Verkeer, buildminuten, opslag en e-mails zijn de gebruikelijke posten. Bij Figala kan geen
   daarvan dat: een groter abonnement of een add-on is altijd jouw beslissing, in de checkout.
2. **Wat doet de app bij de limiet?** De app kan trager worden, opnieuw starten, met fouten antwoorden of worden opgeschort. Elk daarvan
   kun je beter weten vóór de drukke dag.
3. **Wat valt buiten de prijs?** Tel de database, de back-ups ervan, een tweede service, e-mail en het eigen domein erbij op, en
   vergelijk die som. [Wat het hosten van een kleine SaaS kost](small-saas-hosting-cost.md) doet dat voor één workload.

## Vaste prijs en AI-agents

Een agent die aan je app werkt, deployt vaak en kan uit zichzelf services starten. Bij facturering op basis van gebruik kost elke stap
iets, en dat zie je pas later. Bij een vaste prijs kan de agent een limiet bereiken, geen hogere factuur. Bij Figala kan geen enkele tool van de
agent betalen of het abonnement wijzigen: de agent geeft je de link naar de checkout, en jij beslist.

## Wanneer facturering op basis van gebruik beter is

- **Je app draait een paar minuten per dag:** je betaalt voor minuten. Het gratis abonnement van Figala is een ander antwoord: de app slaapt wanneer niemand
  hem bezoekt, en kost niets.
- **Je belasting heeft hoge pieken:** platforms met facturering op basis van gebruik voegen zelf machines toe. Bij een vast abonnement koop je het geheugen voor de
  piek.
- **Je hebt meer dan één regio nodig.** Figala heeft er één.

## Vragen

### Knijpt Figala verkeer af?

Nee. Op een betaald abonnement is het maandelijkse verkeer een richtlijn: je krijgt een melding bij 80%, en als je er blijvend overheen gaat, nemen we contact met je op en
stellen we een passend abonnement voor. Er zijn geen extra kosten en er is geen automatische vertraging. Op het gratis abonnement is het een harde limiet van 10 GB: daarboven
toont de app een meldingspagina tot het einde van de maand.

### Geldt de prijs per app of per account?

Op Free, Pro en Business geldt de prijs per project: web, worker, cronjob, database, bestanden en e-mail samen. Studio en Agency hebben
één prijs voor de hele organisatie.

### Is btw inbegrepen?

Nee. Alle prijzen op deze pagina zijn netto. Een bedrijf in de EU met een geldig btw-nummer betaalt bij Figala de nettoprijs; voor een
particulier toont de checkout het totaal inclusief btw vóór de bestelling.
