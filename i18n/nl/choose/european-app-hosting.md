---
description: Dertien platforms voor app-hosting die in Europa draaien, vergeleken op het bedrijf erachter, de eigenaar van de servers, Postgres-back-ups, achtergrondtaken en de instapprijs met een database.
nav: Europese app-hosting
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Europese platforms voor app-hosting vergeleken

**Kort antwoord.** Voor een app met een database die in de EU moet blijven, kijk je naar Scalingo en Clever Cloud (Frankrijk), Sliplane
en Nodion (Duitsland), Upsun en Scaleway (Frankrijk), Zerops (Tsjechië) en Figala (een Brits bedrijf met servers in
Duitsland). Als de servers niet van een Amerikaans bedrijf mogen zijn, bekijk dan eerst Scalingo, Clever Cloud in Parijs, Sliplane en
Hostim.dev, en vraag hun om de volledige lijst van subverwerkers. Het gedeelde platform van Northflank draait op Google Cloud en
Azure, en Figala gebruikt Cloudflare, een Amerikaans bedrijf, aan de edge van het netwerk.

Deze pagina is geschreven door Figala. De feiten over de andere platforms komen van hun eigen pagina's, gelezen op 23 december 2026 en vermeld
onder [Bronnen](sources.md#european-app-hosting). "Niet gedocumenteerd" betekent dat we geen uitspraak hebben gevonden, het betekent niet "nee".

## Wie het beheert, en op wiens servers

| Platform | Bedrijf | Waar je app en database draaien | Wiens servers | Verwerkersovereenkomst |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Verenigd Koninkrijk | Neurenberg, Duitsland | netcup (Duitsland); Cloudflare (VS) aan de edge van het netwerk en voor de opslag van bestanden en back-ups in zijn EU-jurisdictie | [openbaar](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, Frankrijk | Frankrijk | 3DS Outscale (Frankrijk) | openbaar |
| **Clever Cloud** | Clever Cloud SAS, Frankrijk | Parijs en andere regio's, ook buiten Europa | eigen servers in Parijs; elders OVHcloud, Scaleway, Ionos en andere | openbaar |
| **Sliplane** | Sliplane GmbH, Duitsland | Duitsland, Finland, ook de VS en Singapore | Hetzner in Europa | openbaar |
| **Nodion** | Nodion GmbH, Duitsland | Frankfurt, ook de VS en Singapore | Leaseweb | in het dashboard |
| **Hostim.dev** | HOSTIM.DEV UG, Duitsland | Falkenstein, Duitsland | Hetzner | openbaar |
| **Pethost** | een eenmanszaak, geregistreerd in Polen | in de EU, de plaats wordt niet genoemd | op verzoek genoemd | niet gedocumenteerd |
| **Scaleway** (Serverless Containers) | Scaleway SAS, Frankrijk | Parijs, Amsterdam, Warschau, Milaan | eigen servers | openbaar |
| **Upsun** | Platform.sh SAS, Frankrijk | per project gekozen | AWS, Google Cloud, Azure, IBM Cloud of OVHcloud | openbaar |
| **Northflank** | Northflank Ltd, Verenigd Koninkrijk | meerdere Europese regio's | Google Cloud; Azure voor het gratis abonnement; je eigen cloudaccount is mogelijk | niet gedocumenteerd |
| **Zerops** | Zerops s.r.o., Tsjechië | Praag, ook de VS | vshosting in Praag | openbaar |
| **Ploi Cloud** | Ploi Cloud B.V., Nederland | Amsterdam, Frankfurt, Londen, ook de VS | UpCloud (Finland) | niet gecontroleerd |
| **Deploio** | Nine Internet Solutions AG, Zwitserland | Zwitserland | eigen servers | niet gecontroleerd |

## Database, taken, e-mail en prijs

De prijs geldt voor één app die nooit slaapt, met 512 MB tot 1 GB geheugen, en de kleinste managed Postgres die geen gratis
testdatabase is, per maand, exclusief btw. Behalve bij Figala, Pethost en de rijen met één prijs is het onze eigen optelsom van de vermelde prijzen.

| Platform | Postgres-back-ups | Worker en cron | E-mail vanuit de app | App en Postgres |
|---|---|---|---|---|
| **Figala** Pro | naar elke seconde van de laatste 14 dagen, inbegrepen | ja, beide | 2,500 per maand inbegrepen | 12 €, met een eigen domein |
| **Scalingo** | dagelijks, en naar een tijdstip (7 dagen op Starter), inbegrepen | ja; de containers van de scheduler worden in rekening gebracht | niet inbegrepen | 21.60 € |
| **Clever Cloud** | dagelijks, 7 dagen bewaard; herstel naar een tijdstip via support | ja; geen workers in Docker-apps | betaalde add-on (MailPace) | ongeveer 10.90 € |
| **Sliplane** | naar een tijdstip, 7 dagen, inbegrepen | workers als services; cron niet gedocumenteerd | niet gedocumenteerd | 28 € |
| **Nodion** | zelf in te schakelen, 20% van de databaseprijs voor 7 dagen | ja, beide | eigen relay, 0.00025 € per bericht | 5 €, op basis van gebruik; 5.60 € met back-ups van 7 dagen |
| **Hostim.dev** | dagelijks, 7 dagen bewaard; geen herstel naar een tijdstip | ja | niet inbegrepen | 3.50 € |
| **Pethost** | elke nacht, 14 dagen bewaard | alles in Docker; cron van het platform niet gedocumenteerd | niet inbegrepen | 9.99 € voor een machine die apps en databases delen |
| **Scaleway** | dagelijks, 7 dagen bewaard | cron-triggers | apart product, 300 per maand gratis | ongeveer 26.60 € plus opslag |
| **Upsun** | dagelijks, standaard 2 dagen bewaard | ja, beide | inbegrepen, via SendGrid | vanaf 9 € per project plus de resources |
| **Northflank** | schema's per uur, dag of week | ja, beide | niet gedocumenteerd | ongeveer $25 |
| **Zerops** | dagelijks, wekelijks en maandelijks | cron inbegrepen | alleen poort 587 | op basis van gebruik; $3.60 voor 1 GB geheugen en een gedeelde CPU |
| **Ploi Cloud** | geautomatiseerd, bewaartermijn niet gedocumenteerd | een worker is een aparte betaalde app | niet gecontroleerd | 30.66 € |
| **Deploio** | dagelijks | ja, beide | niet gecontroleerd | 23 CHF |

De instapprijzen verhullen verschillen. Bij Sliplane kun je ook je eigen Postgres-container draaien op de server waarvoor je betaalt, zonder
extra kosten en zonder managed back-ups. Hostim.dev en Nodion zijn het goedkoopst voor één kleine app; Pethost voor veel kleine apps.

## Wat "in de EU" kan betekenen

Er zijn drie afzonderlijke vragen, en een platform kan ze elk anders beantwoorden:

1. **Waar worden de gegevens opgeslagen?** De regio van de app, van de database en van de back-ups. Alle platforms hierboven hebben een locatie in
   Europa; bij sommige moet je die kiezen wanneer je het project aanmaakt.
2. **Welk bedrijf verwerkt ze?** Een bedrijf buiten de EU heeft een rechtsgrondslag nodig voor de doorgifte. De EU heeft adequaatheidsbesluiten
   voor het Verenigd Koninkrijk en Zwitserland.
3. **Van wie is de infrastructuur eronder?** Een Amerikaanse eigenaar kan een bevel krijgen van een Amerikaanse autoriteit, ook als de
   server in Frankfurt staat. Of dat van belang is, beslis jij, of je klant.

Voor je AVG-administratie heb je de verwerkersovereenkomst en de lijst van subverwerkers nodig. Die van Figala zijn openbaar:
[overeenkomst](https://figala.dev/legal/dpa), [subverwerkers](https://figala.dev/legal/subprocessors).

## Wanneer kies je welk platform

- **Geen Amerikaans bedrijf in het pad van je gegevens:** vraag het na bij Scalingo, of bij Clever Cloud voor de regio Parijs. Figala past hier niet:
  Cloudflare staat voor de apps en slaat de back-ups op.
- **Een gecertificeerde omgeving voor de Franse publieke sector:** Scalingo heeft op verzoek een SecNumCloud-regio.
- **De laagste prijs voor één kleine app:** Hostim.dev of Nodion.
- **Veel kleine projecten voor één prijs:** Pethost, een Sliplane-server, of de abonnementen Studio en Agency van Figala.
- **Een vaste prijs inclusief database, herstel, e-mail en domein, beheerd door je AI-agent:** Figala.
- **Meerdere regio's, of een regio buiten Europa:** Clever Cloud, Northflank of Upsun.

## Vragen

### Is Figala een EU-bedrijf?

Nee. Figala Tech Ltd is geregistreerd in het Verenigd Koninkrijk. De apps, databases en builds draaien in Neurenberg, Duitsland, en de
back-ups worden in de EU opgeslagen.

### Welk platform heeft een gratis abonnement?

Figala heeft er een zonder tijdslimiet en zonder betaalkaart; de app slaapt wanneer niemand hem bezoekt. Northflank heeft een gratis sandbox
waarvoor een betaalkaart wordt gevraagd. Scalingo heeft een proefperiode van 30 dagen, Upsun 15 dagen, Hostim.dev en Ploi Cloud 5 dagen.

### Hoe stap ik over van Heroku, Render, Railway of Vercel?

[Migreren vanaf een ander platform](../migrate.md) beschrijft de stappen, en de [Docker Compose-converter](../docker-compose.md)
schrijft de configuratie op basis van je bestand.
