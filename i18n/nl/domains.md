---
description: Koppel je eigen domein aan een Figala-app: de DNS-records, het instellen ervan bij je DNS-provider, het apex-domein, een live domein verhuizen zonder downtime en de stappen per DNS-provider (Cloudflare, INWX, Rackhost en andere).
nav: Eigen domeinen
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Eigen domeinen

Elke app heeft een adres onder `figala.app`. Om de app op je eigen domein aan te bieden, voeg je het domein toe en stel je twee records in bij je
DNS-provider. Figala geeft het certificaat uit en vernieuwt het; je beheert je DNS-zone zelf, wij vertellen je alleen wat je moet
instellen.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

De uitvoer noemt je DNS-provider en linkt naar de DNS-pagina ervan. Met MCP: `add_domain`, daarna `domain_status`. In `figala.toml`: `domains = ["www.example.com"]` bij de service.

## De records

| Type | Naam | Waarde | Waarom |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (uit de uitvoer) | bewijst dat het domein van jou is |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (het doel van het project, uit de uitvoer) | stuurt het verkeer naar Figala |

Figala controleert de records elke minuut met drie openbare resolvers, daarna minder vaak. Als beide kloppen, wordt het
certificaat uitgegeven en gaat het domein live; bij een DNS-provider die snel publiceert duurde het 3 minuten van de
CNAME tot HTTPS (2026-11-06). Als er iets niet klopt, meldt `figala domains status` om welk record het gaat en wat DNS in plaats daarvan
toont.

- Verwijder een oud `A`- of `AAAA`-record op dezelfde naam. Een `CAA`-record moet een van `letsencrypt.org`,
  `pki.goog`, `ssl.com` of `digicert.com` toestaan; anders kan er geen certificaat worden uitgegeven, en de status meldt dat.
- Een achtergebleven `_acme-challenge` TXT-record van een vorige host kan het certificaat blokkeren; verwijder het.
- De mailrecords (MX, SPF, DKIM, DMARC) blijven ongemoeid.

## De records instellen bij je provider

Figala zoekt de nameservers van het domein op en herkent daaraan 35 DNS-providers. De pagina van het domein in het paneel,
`figala domains add` en `add_domain` geven dan:

- de naam van de provider en een link naar de pagina waar klanten van die provider DNS-records bewerken;
- de recordnamen zoals DNS-editors erom vragen, zonder het domein (`www` en `_figala.www`; `@` is het domein
  zelf);
- wat er bijzonder is bij die provider, bijvoorbeeld dat er een punt aan het einde van een `CNAME`-waarde moet staan.

### Met één klik

[Domain Connect](https://www.domainconnect.org/) is een open standaard die Cloudflare, GoDaddy, IONOS, Vercel en andere
providers ondersteunen. Waar de provider het template van Figala heeft goedgekeurd, brengt een knop je naar de eigen pagina van de provider. Je
logt daar in, bekijkt de records en keurt ze goed. Figala ziet je wachtwoord nooit, krijgt geen toegang tot je DNS-zone en
kan er later niets in wijzigen. De link is ondertekend, en de provider controleert de handtekening met de publieke sleutel in
de eigen DNS van Figala.

> [!NOTE]
> De templates van Figala zijn klaar en nog bij geen enkele provider live (24 december 2026): elke provider beoordeelt ze eerst.
> Zolang een provider ze niet heeft, verschijnen in plaats daarvan de link naar de DNS-pagina en de records. Figala vraagt het elke keer aan de provider,
> dus de knop verschijnt vanzelf zodra het template daar live is.

De methode met één klik is voor subdomeinen, inclusief `www`. Voor het apex-domein en een verhuizing met `--migration` heb je de stappen hieronder nodig.

## Het apex-domein (example.com)

De root van een zone kan geen CNAME hebben, dus het apex-domein hangt af van wat je DNS-provider biedt. Figala herkent de
provider aan de nameservers en geeft de bijbehorende records.

| Je DNS-provider | Records |
|---|---|
| heeft ALIAS of CNAME-flattening (Cloudflare, INWX, Namecheap, Gandi) | een `ALIAS` (of een `CNAME` met flattening) naar hetzelfde doel, de `_figala` TXT en nog één TXT die de uitvoer geeft |
| heeft dat niet | twee `A`-records naar de edge-adressen van Figala: de modus `redirect` stuurt `example.com` door naar `www.example.com`, de modus `serve` biedt de app erop aan |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> De modi met `A`-records zijn nog niet beschikbaar. Gebruik tot die tijd `www.example.com` als hoofdadres, of verhuis de
> DNS van het domein naar een provider met ALIAS (een gratis Cloudflare-account werkt); de mailrecords blijven zoals ze zijn.

## Een live domein verhuizen zonder downtime

Als het domein nu ergens anders een site aanbiedt, voeg het dan toe met `--migration`. Figala geeft eerst de TXT-records en geeft het
certificaat uit voordat je overschakelt; je wijzigt de CNAME (of ALIAS) als laatste, en de nieuwe host antwoordt vanaf het eerste verzoek
met een geldig certificaat.

```bash
figala domains add www.example.com --migration
```

## Per DNS-provider

### Cloudflare

- De `CNAME` mag geproxyd zijn (oranje wolk). Dan staat je eigen Cloudflare-zone voor de edge van Figala, en worden sommige
  instellingen van je zone (cache, regels) vóór die van ons toegepast.
- Het apex-domein werkt met CNAME-flattening: voeg `example.com` toe als `CNAME`.
- Gemeten op 2026-11-06 (één account): live met HTTPS in 150 seconden.

### INWX

- Het apex-domein gebruikt een `ALIAS`-record, samen met het extra TXT-record dat de uitvoer vermeldt; zonder die TXT ging het
  domein niet live, met die TXT in minder dan 2 minuten (2026-11-06).
- MX- en SPF-records op de apex blijven naast de ALIAS staan.
- De "URL redirect" van INWX antwoordt alleen op `http`: `https://example.com` zou niet openen, dus Figala gebruikt die niet.

### Rackhost

- Nameservers `ns1-4.dns24.hu`. Voeg de `CNAME` en de `TXT` voor een subdomein toe in de DNS-editor; gemeten op
  2026-11-06: live met HTTPS in 373 seconden.
- Het apex-domein: Rackhost heeft geen ALIAS, dus gebruik `www` of verhuis de DNS (zie de opmerking hierboven).

### Andere providers

De `CNAME` en de `TXT` werken bij elke provider. De meeste editors willen de naam zonder het domein (`www` en
`_figala.www`), en de uitvoer geeft de naam in die vorm; `figala domains status` toont wat DNS antwoordt, zodat je kunt zien of
het record op de juiste naam terecht is gekomen.

## Limieten

- Eigen domeinen horen bij een betaald abonnement: Pro 1 (meer met de add-on voor +1 domein), Business 5; het gratis abonnement heeft er geen,
  de app daarvan staat op `<name>.figala.app`. Een domein telt samen met zijn `www` en zijn andere subdomeinen als één.
- Een domein hoort bij één project. Na verwijdering wordt het 30 dagen vastgehouden voor je organisatie, zodat niemand anders het
  in de tussentijd kan claimen.
- Een domein toevoegen tijdens een deploy vóór het inloggen is niet mogelijk: claim eerst de app ([Deployen vóór het inloggen](claim.md)).
