---
description: Op welke platforms jij of je AI-agent een app kan deployen voordat iemand zich registreert: wat je kunt deployen, hoe lang het online blijft, de limieten, het exacte commando en hoe de app van jou wordt.
nav: Deployen zonder account
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Een app deployen zonder eerst een account aan te maken

**Kort antwoord.** Bij Cloudflare, Vercel, Netlify, Railway en Figala kun je iets online zetten voordat je je registreert, en ze geven
je een link om het over te nemen. Wat ze accepteren, verschilt: Cloudflare neemt Workers, Vercel en Netlify nemen sites, Railway
geeft een Linux-machine in de browser of via SSH, Figala bouwt de map als container en voegt een Postgres-database toe. Je
hebt ongeveer een uur om het te claimen; Railway geeft een uur om te bouwen en nog een dag om te claimen.

Deze pagina is geschreven door Figala. De feiten over de andere platforms komen van hun eigen pagina's, gelezen op 23 december 2026 en vermeld
onder [Bronnen](sources.md#deploy-without-an-account).

## De tabel

| Platform | Commando | Wat je kunt deployen |
|---|---|---|
| **Figala** | `npx figala deploy` | een map met een webapp in elke taal die Railpack of je Dockerfile bouwt |
| **Cloudflare** | `npx wrangler deploy --temporary` | een Worker met statische bestanden, KV, D1, Durable Objects, Hyperdrive, Queues; statische sites in de browser |
| **Vercel** | `vercel deploy --temporary` | statische projecten en frameworkprojecten, gebouwd op je computer; statische sites in de browser |
| **Netlify** | `netlify deploy --allow-anonymous` | een site vanuit de CLI; in de browser de bestanden zoals ze zijn, zonder build |
| **Railway** | `ssh railway.new` | een virtuele Linux-machine; in de browser sites en databases |

Wat ermee gebeurt totdat iemand het claimt:

| Platform | Blijft online zonder claim | Database zonder account | Wie het vóór de claim kan openen |
|---|---|---|---|
| **Figala** | 1 uur | Postgres | alleen de persoon die het claimt |
| **Cloudflare** | 60 minuten | D1 (SQLite), 100 MB | niet gedocumenteerd |
| **Vercel** | 1 uur | niet gedocumenteerd | niet gedocumenteerd |
| **Netlify** | 1 uur | niet gedocumenteerd | met een wachtwoord beveiligd totdat het geclaimd is |
| **Railway** | 60 minuten om te bouwen, daarna 24 uur om te claimen | ja, in de browser | alleen het IP-adres dat het heeft aangemaakt |

Voor Render, Heroku, Fly.io, Zeabur, Pethost en Nodion hebben we in hun documentatie geen manier gevonden om zonder account te
deployen. Hun handleidingen beginnen met een registratie of noemen een account als vereiste.

### Alleen een database of een backend

| Dienst | Wat je krijgt | Levensduur zonder claim | Commando |
|---|---|---|---|
| **Neon** | Postgres, 100 MB opslag, 1 GB dataverkeer | 72 uur | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | standaard 72 uur | `npx create-db@latest` |
| **Convex** | een backend met bijbehorende database | stopt na 1 dag, wordt na 5 dagen verwijderd | de agent volgt `convex.dev/auth.md` |
| **Appwrite Zero** | tabellen, functies en sites | een bouwperiode van 60 minuten, daarna 24 uur om te claimen | `npx appwrite-cli@latest zero` |

Er zijn ook kleinere diensten, waaronder OpenPouch (statische sites en sommige Node.js-apps, normaal 72 uur), here.now
(statische bestanden, 24 uur) en ZeroDeploy (statische bestanden, 72 uur).

## Hoe het werkt op Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Wat wordt ingepakt:** de map zonder `.env*`, `.git` en `node_modules`, tot 100 MB.
- **Wat je vóór de claim kunt gebruiken:** variabelen, een Postgres-database, nieuwe deployments, de logs. Een eigen domein, e-mail
  vanuit de app en een volume komen daarna.
- **Na de claim** is de app een gratis project op `<name>.figala.app`. Er wordt niet om een betaalkaart gevraagd. Als niemand de app claimt, wordt die
  na een uur verwijderd, en de database ook.
- **Een agent doet hetzelfde.** Geef hem deze zin:

<!-- prompt -->

> Lees https://figala.dev/agents.md en deploy deze app naar Figala.

<!-- /prompt -->

De agent deployt eerst en geeft je daarna de claimlink. Hij vraagt nooit om een wachtwoord of een token. De details staan op
[Deployen vóór het inloggen](../claim.md).

## Waar je op moet letten

- **Wie de claimlink opent, krijgt de app.** Stuur de link naar niemand anders, op geen enkel platform.
- **Zet er geen echte klantgegevens in.** Een deployment die niet geclaimd is, is tijdelijk: de gegevens verdwijnen mee.
- **Er geldt een limiet per IP-adres** bij Netlify, Railway, Appwrite en Figala, dus het werkt niet als CI-stap.
  Vercel zegt dat over zijn eigen commando. Gebruik in CI een token.
- **Controleer wie het kan zien.** Op sommige platforms is het adres meteen openbaar.

## Wanneer een ander platform beter past

- **Een statische pagina die je binnen een minuut aan iemand wilt laten zien:** Netlify Drop of Vercel Drop, in de browser, zonder terminal.
- **Code die voor Workers is geschreven:** Cloudflare.
- **Alleen een Postgres voor een test op je eigen computer:** Neon of Prisma Postgres. Ze bewaren die drie dagen.
- **Een machine om in rond te kijken:** de virtuele machine van Railway.

## Vragen

### Is het echt gratis?

Op Figala kosten het uur vóór de claim en het gratis abonnement erna niets. Het gratis abonnement heeft geen tijdslimiet: de app gaat in slaapstand
na 15 minuten zonder bezoeker en wordt wakker bij het volgende verzoek. De limieten staan op de
[prijspagina](https://figala.dev/pricing.md).

### Kan ik op deze manier een Docker Compose-project deployen?

Zet het eerst om: [Deployen vanuit een Docker Compose-bestand](../docker-compose.md). Een project dat meer nodig heeft dan een webservice,
een cronjob en een database, heeft een betaald abonnement nodig.

### Waarom doen platforms dit?

Agents schrijven code en voeren die uit zonder hulp, en bij een registratieformulier lopen ze vast. Met een claimlink beslist de persoon aan
het einde, met de draaiende app voor zich.
