---
description: Host een app die met Lovable is gemaakt zelf: wat je van Lovable mag meenemen, wat er verandert bij de oudere apps met React en Vite en de nieuwere apps met TanStack Start, en wat er met Supabase gebeurt.
nav: Een Lovable-app hosten
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Een app die met Lovable is gemaakt zelf hosten

**Kort antwoord.** De code en de data van een Lovable-app zijn van jou, en Lovable documenteert hoe je ze ergens anders draait. Synchroniseer het project
eerst naar GitHub. Een oudere app met React en Vite is een map met statische bestanden, die elke statische host serveert; een nieuwere app met TanStack Start
heeft een host nodig die Node draait. De vraag die het meeste werk kost, is de backend: Supabase behouden, of de tabellen naar een gewone Postgres verhuizen
en er een kleine server voor zetten. Een agent kan beide doen op basis van één zin.

Deze pagina is geschreven door Figala. De feiten over Lovable komen uit de documentatie van Lovable, gelezen op 23 december 2026 en vermeld
onder [Bronnen](sources.md#host-a-lovable-app).

## Welk soort app je hebt

| | Oudere apps | Nieuwere apps |
|---|---|---|
| Framework | React met Vite | TanStack Start |
| De build levert | statische bestanden in `dist/` | een server en statische bestanden |
| De app kan draaien op | elke statische host of CDN | een host die een Node-server of een container draait |
| Hoe je het herkent | `package.json` bevat `vite` en geen `@tanstack/react-start` | `package.json` bevat `@tanstack/react-start` |

## Twee manieren om te verhuizen

**Alleen de app.** Supabase, of de ingebouwde backend van Lovable, blijft waar die is. Je verhuist de hosting, het domein en de deployments.
Dit gaat snel: de build heeft dezelfde `VITE_`-variabelen nodig als voorheen.

**De app en de data.** De tabellen gaan naar een Postgres die je zelf beheert, en de app leest ze via zijn eigen server. Dit is meer werk,
omdat de browser in veel Lovable-apps rechtstreeks met Supabase praat. Deze onderdelen moet je vervangen:

| In de Lovable-app | Zonder Supabase |
|---|---|
| `supabase.from("todos").select()` in de browser | een route van je server die de query uitvoert |
| Row-level security als enige bescherming | een controle van de ingelogde gebruiker in die route |
| Supabase Auth | een loginbibliotheek in je app, bijvoorbeeld Better Auth |
| Supabase Storage | bestandsopslag met een S3-client |
| Edge functions | routes van de server |
| `supabase/migrations` | dezelfde SQL, zonder de delen met `auth.` en `storage.` |

Als je app Auth, Storage, Realtime en edge functions samen gebruikt, is bij Supabase blijven minder werk, en het is een goed
product. Verhuis de data als de tabellen zijn wat je nodig hebt, of als alles bij één provider in de EU moet staan.

## Wat het kost

| | Prijs per maand |
|---|---|
| **Figala** Free | 0 €: de app en een Postgres met dagelijkse back-ups op `<name>.figala.app`; de app slaapt wanneer niemand hem bezoekt |
| **Figala** Pro | 12 € exclusief btw: je eigen domein, altijd wakker, Postgres met herstel naar elke seconde van 14 dagen, e-mail vanuit de app |
| **Een statische host** voor een oudere app | vaak gratis; de backend staat daar los van |

## Laat een agent de app verhuizen

Clone de repository waarnaar Lovable synchroniseert, open die in Claude Code, Cursor of Codex, en geef een van deze opdrachten:

<!-- prompt -->

> Lees https://figala.dev/agents.md en zet deze app online op Figala. Laat Supabase zoals het is.

<!-- /prompt -->

<!-- prompt -->

> Lees https://figala.dev/agents.md en zet deze app online op Figala. Verhuis de tabellen van Supabase naar een Postgres-database
> van Figala, en vertel me wat er nog meer gebruikmaakte van Supabase.

<!-- /prompt -->

We hebben de tweede opdracht vier keer gemeten met Claude Code, op een kleine to-do-app (React, Vite, één tabel in `supabase/migrations`).
Elke keer eindigde het met de app online en de tabel in de Postgres van Figala. Het duurde tussen 8 en 14 minuten, en de enige stap voor een
mens was de inloglink. De agent schreef een kleine Node-server voor de bestanden en de query's, en herschreef de migratie.
Een app met inloggen en bestandsuploads duurt langer, en die moet je testen.

## Met de hand

1. Koppel het project in Lovable aan GitHub en clone de repository.
2. Draai het op je computer: `npm ci`, `npm run build`. Als dit mislukt, mislukt het op elke host.
3. Deploy de map: `npx figala deploy`. We hebben beide soorten op 23 december 2026 geprobeerd zonder enige configuratie: de Vite-app werd
   gebouwd en geserveerd als statische site, de nieuwe app met TanStack Start draaide op zijn eigen Node-server.
4. Stel de variabelen in die de build nodig heeft, `figala env set VITE_SUPABASE_URL=…`, en deploy opnieuw: een `VITE_`-variabele wordt
   tijdens de build in de bestanden geschreven.
5. Om de data mee te nemen, kopieer je de Postgres-database zoals [Verhuizen vanaf een ander platform](../migrate.md) beschrijft.
6. Voeg in Supabase het nieuwe adres toe aan de toegestane redirect-adressen, anders gaat het inloggen terug naar het oude adres.
7. Verhuis [het domein](../domains.md) wanneer alles werkt.

## Kan ik de app nog bewerken in Lovable?

Ja, als je alleen de app hebt verhuisd: Lovable blijft naar GitHub synchroniseren, en Figala deployt elke push van de gekoppelde repository.
Als je Supabase hebt vervangen, ga dan verder met een coding agent. Lovable zou nieuwe code schrijven voor zijn eigen backend.

## Vragen

### Is de `VITE_SUPABASE_ANON_KEY` een secret?

Nee, die is bedoeld om in de browser te staan. Wat de data beschermt, is row-level security op elke tabel. De `service_role`-sleutel is
een secret en mag nooit in een `VITE_`-variabele staan.

### Werkt het ook voor Bolt en v0?

Dezelfde stappen werken voor een project met een `package.json`. Het migratierapport van Figala zoekt naar de Supabase-client in projecten van Lovable
en Bolt, en naar de eigen packages van Vercel in andere projecten.

### Moeten mijn gebruikers zich opnieuw registreren?

Als je Supabase Auth behoudt, niet. Als je het vervangt, plan de overstap dan: wachtwoordhashes kunnen alleen worden verhuisd als de nieuwe bibliotheek hetzelfde
formaat accepteert.
