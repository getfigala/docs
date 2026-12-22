---
description: "Previews voor pull requests op Figala: een omgeving met een eigen adres en database voor elke pull request, beveiliging, forks, slaapstand en de limieten."
nav: Previews
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Previews

Met een gekoppelde GitHub-repository krijgt elke pull request een eigen omgeving: de services die zijn gebouwd vanuit de head
van de pull request, met een eigen adres en, als productie een database heeft, een eigen lege database. Wanneer de pull
request wordt gesloten, worden de preview en de database ervan verwijderd. Previews zijn beschikbaar in Pro, Business, Studio en Agency.

| Wat | Waarde |
|---|---|
| Naam van de omgeving | `pr-<number>` |
| Adres | `<service>--<project>--pr-<number>.figala.app` |
| Grootte | 384 MB geheugen voor de app, 128 MB voor de database |
| Tegelijk wakker | Pro 1 per project, Business 3; Studio 2 en Agency 5 voor de hele organisatie |
| Slaapstand | na 24 uur zonder verzoek; het eerste verzoek maakt de preview wakker |

De pull request krijgt een check, een GitHub-deployment en één reactie die wordt bijgewerkt met het adres en de status.

## Configuratie

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: de database van de preview begint `empty`; voer je migraties en seed uit in `predeploy`. Productiedata
  naar een preview kopiëren is nog niet beschikbaar.
- `protection`: wie een preview kan openen. `none` (iedereen met het adres), `figala-login` (leden van de organisatie,
  na inloggen) of `password` (stel het wachtwoord in met `figala previews protect <pr> password --stdin`, nooit in het
  bestand).

## Variabelen

Een preview krijgt de variabelen van de organisatie, het project en zijn eigen omgeving, nooit die van productie.
Stel waarden die alleen voor een preview gelden in met `--scope environment --env pr-12`, of op projectniveau voor elke preview.

## Pull requests vanuit forks

Niets uit een fork wordt gebouwd totdat een eigenaar of beheerder het goedkeurt: `figala previews approve <pr>`, de tool
`approve_preview` (een persoon bevestigt) of een reactie `/figala approve` van een GitHub-account dat aan zo'n gebruiker is gekoppeld.
Elke nieuwe commit heeft een nieuwe goedkeuring nodig. De preview van een fork krijgt geen secrets van de organisatie of het project.

## Commando's

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Met MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Van previewdatabases worden
geen back-ups gemaakt.
