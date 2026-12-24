---
description: Draai je eigen Umami-webanalyse op servers in de EU: wat het nodig heeft, wat het kost naast Umami Cloud en PikaPods, de configuratie waarmee je het op Figala deployt, en wat het gratis abonnement ermee doet.
nav: Umami hosten
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Umami hosten op een Europese server

**Kort antwoord.** Umami is webanalyse zonder cookies, onder de MIT-licentie. Je eigen exemplaar heeft één container nodig met ongeveer
512 MB geheugen en een PostgreSQL-database. Op Figala start de template beide in ongeveer twee minuten op servers in Duitsland. Het
gratis abonnement is genoeg om het uit te proberen en voor een site met weinig bezoekers; neem voor een site waarop je vertrouwt Pro, 12 € per maand, waarbij Umami
nooit slaapt en een eigen domein heeft. Umami Cloud is de keuze als je Umami niet zelf wilt bijwerken, en PikaPods is
goedkoper als je zelf voor de back-ups zorgt.

Deze pagina is geschreven door Figala. De feiten over Umami komen uit de documentatie en de broncode van Umami, de prijzen van de
eigen pagina's van de aanbieders, gelezen op 24 december 2026 en vermeld onder [Bronnen](sources.md#host-umami).

## Wat Umami nodig heeft

| Nodig | Waarom |
|---|---|
| Een container met ongeveer 512 MB geheugen | het trackerscript, het verzameladres en het dashboard zijn één programma |
| PostgreSQL 12.14 of hoger | Umami 3 ondersteunt alleen PostgreSQL |
| Een vaste `APP_SECRET` | deze ondertekent de logins, en de anonieme sessienummers worden ermee gemaakt; Umami start niet zonder |
| `TWO_FACTOR_ENCRYPTION_KEY` | alleen voor inloggen met een tweede factor |
| Een openbaar HTTPS-adres | elke pagina van je site laadt het script vanaf dit adres en stuurt de bezoeken ernaartoe |

Het heeft geen volume en geen e-maildienst nodig.

## Wat het kost

Per maand, zonder btw, voor één Umami en de bijbehorende database:

| Waar | Prijs | Wat je moet weten |
|---|---|---|
| **Figala** Free | 0 € | slaapt zonder bezoekers ([wat dat betekent](#what-the-free-plan-does-with-it)); database van 500 MB, een dagelijkse back-up die 3 dagen wordt bewaard |
| **Figala** Pro | 12 € | slaapt nooit, je eigen domein; Postgres kan terug naar elke seconde van de laatste 14 dagen |
| **Umami Cloud** Hobby | $0 | 1 website, 100,000 events per maand, gegevens 6 maanden bewaard |
| **Umami Cloud** Pro | $20 | 20 websites, 1 miljoen events per maand, gegevens 2 jaar bewaard |
| **PikaPods** | vanaf $2.75 | updates inbegrepen; nachtelijke back-ups gaan naar een S3-opslag die je zelf meebrengt |
| **Sliplane** Starter-server | 9 € | je eigen Postgres-container op dezelfde server, zonder beheerde back-ups |

Umami Cloud en PikaPods bieden allebei een regio in de EU en een in de VS. Een eigen Umami heeft geen limiet op het aantal websites of op hoelang
de gegevens worden bewaard; de grootte van de database is de limiet.

## Deploy het op Figala

De template staat op [figala.dev/templates/umami](https://figala.dev/templates/umami). Met de CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Of zeg het tegen je agent:

<!-- prompt -->

> Deploy de Umami-template op Figala met een Postgres-database en geef me het adres.

<!-- /prompt -->

Dit is wat de template bevat, als je die liever in je eigen repository bewaart:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

De twee secrets worden één keer gegenereerd en blijven bij elke deployment gelijk. Toen we de template maten, was Umami na
98 seconden live, met de tabellen aangemaakt.

Daarna:

1. Open het adres. **Totdat je het voor iedereen openstelt, kan alleen je Figala-organisatie het zien:** een nieuwe Umami heeft de
   algemeen bekende login `admin` / `umami`, en vraagt bij de eerste keer inloggen om een nieuw wachtwoord.
2. Maak het adres openbaar op de pagina van het project, of met `figala protection off`. De bezoekers van je site kunnen het
   script pas daarna laden.
3. Voeg in Umami je website toe en kopieer de trackingcode naar de `<head>` van je pagina's:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` is belangrijk: je pagina wacht nooit op de statistieken.

## Wat het gratis abonnement ermee doet

Op het gratis abonnement valt een app in slaap na 15 minuten zonder bezoeker, en de database ook. Voor webanalyse betekent dit:

- **Het eerste bezoek na een rustige periode wekt Umami.** Het verzoek om het script wacht tot Umami antwoordt, maximaal 60 seconden.
  Je pagina wacht er niet op, maar een bezoeker die eerder vertrekt, wordt niet geteld.
- **Zoekmachines en bots wekken Umami niet.** Umami telt ze ook niet.
- **Een site die altijd bezoekers heeft, houdt Umami wakker.** Alle gratis apps van één account delen 750 uur per maand waarin ze wakker kunnen zijn, iets
  meer dan één app nodig heeft voor een hele maand.
- **Na 7 dagen zonder enige bezoeker wordt het project gepauzeerd.** Je start het weer in het paneel; de gegevens blijven bewaard.
- 10 GB verkeer per maand.

Als een ontbrekend bezoek een probleem is, gebruik dan Pro.

## Privacy

Umami plaatst geen cookies in de browser. Op Figala draait het in Neurenberg, Duitsland, en de dagelijkse back-ups staan in bestandsopslag in de EU.
Elk verzoek gaat door het netwerk van Cloudflare, een Amerikaans bedrijf, zoals bij elke app op Figala;
[Vertrouwen](https://figala.dev/trust) vermeldt de betrokken bedrijven. De documentatie van Umami zelf zegt dat het van je configuratie en gebruik afhangt of je aan de
AVG voldoet, en dat de noodzaak van een cookiemelding afhangt van de rest van je site.

Umami leest het adres en het land van de bezoeker uit de headers die Cloudflare toevoegt, dus je hoeft niets in te stellen voor de
landenstatistieken.

## Een bestaande Umami verhuizen

Vanaf een eigen server, als daarop Umami 2 of 3 op PostgreSQL draait:

1. Stel de oude secret in op de nieuwe Umami, `figala env set APP_SECRET`, zodat de logins geldig blijven en
   bezoekers die al eerder zijn gezien niet als nieuw worden geteld. Als de oude nooit een `APP_SECRET` had, is de waarde de oude `DATABASE_URL`.
2. Kopieer de database. `--clean --if-exists` vervangt de lege tabellen die de nieuwe Umami heeft aangemaakt:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Herstart Umami met `figala restart`. Bij het starten werkt Umami de tabellen van een oudere versie bij.
4. Wijzig het adres van het script op je site. Met je eigen domein op Pro kun je het oude adres houden en alleen het
   DNS-record verplaatsen.

Umami 1 en MySQL vereisen eerst nog een extra stap; de documentatie van Umami beschrijft beide. Vanuit Umami Cloud kun je elke website
als CSV-bestanden downloaden, maar de documentatie van Umami beschrijft alleen een import in Umami Cloud, dus op je eigen Umami begint de telling opnieuw.

## Wanneer Figala niet de juiste plek is

- **Je wilt dat iemand anders Umami bijwerkt.** Umami Cloud en PikaPods doen dat voor je. Op Figala wijzig je de versie zelf.
- **Je zoekt de laagste prijs en hebt je eigen back-upopslag.** PikaPods is goedkoper.
- **Er mag geen Amerikaans bedrijf bij betrokken zijn.** Op Figala gaat het verkeer via Cloudflare.

## Vragen

### Waarom verschijnen sommige bezoekers niet?

Adblockers blokkeren `script.js` en `/api/send` op veel adressen. Umami kan andere namen gebruiken: stel `TRACKER_SCRIPT_NAME` en
`COLLECT_API_ENDPOINT` in, deploy, en wijzig de trackingcode. Een adres onder je eigen domein helpt ook.

### Hoe werk ik Umami bij?

Wijzig de versie in `image` en deploy. Umami werkt de tabellen bij het starten bij. Lees eerst de release-opmerkingen van de nieuwe versie; als
er iets misgaat, herstel je de database naar de minuut vóór de update en ga je terug naar de vorige versie.

### Kan een AI-assistent mijn statistieken lezen?

Umami heeft een officiële MCP-server met alleen leestoegang voor clients zoals Claude, ChatGPT en Cursor.

### Groeit de database eindeloos door?

Ja, Umami bewaart alles totdat je het verwijdert. `figala db shell` opent de database als je oude events wilt verwijderen.
