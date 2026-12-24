---
description: Hoe Figala secrets opslaat. Versleuteling van variabelen, wie een waarde kan lezen, waar die wordt gemaskeerd en waar niet, builds, previews, agents, rotatie na een lek, export en verwijdering.
nav: Hoe met secrets wordt omgegaan
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Hoe met secrets wordt omgegaan

Een secret is een waarde die je app nodig heeft en die niemand anders mag zien: een API-sleutel, een wachtwoord, een ondertekeningssleutel. Op Figala is het een
[variabele](variables.md), en elke nieuwe variabele is een secret, tenzij de naam een publiek prefix heeft. Deze pagina beschrijft waar de
waarde wordt opgeslagen, wie die kan lezen en wat je moet doen als er een uitlekt.

## Waar een waarde wordt opgeslagen

| Plaats | Hoe |
|---|---|
| De database van het platform | Versleuteld met AES-256-GCM. Elke waarde heeft een eigen datasleutel, en die sleutel is versleuteld met een hoofdsleutel (envelope-encryptie). De versleutelde waarde is gebonden aan haar rij: gekopieerd naar een andere rij kan ze niet worden ontsleuteld |
| Back-ups van die database | Dezelfde versleutelde waarden. De hoofdsleutel staat niet in de database en ook niet in de back-ups ervan |
| Het cluster | Terwijl de app draait, staan de variabelen ervan in een Kubernetes Secret in de eigen namespace van het project, en het cluster slaat Secrets versleuteld op |
| Je app | Omgevingsvariabelen van het proces, in platte tekst, zoals elke app ze verwacht |
| Eerdere deployments | Elke deployment bewaart een versleutelde kopie van de waarden waarmee die draaide, zodat een rollback de app start zoals die was |

De hoofdsleutel wordt beheerd door Figala. Er is geen door de klant beheerde sleutel: gegevens die Figala niet mag kunnen lezen, versleutel je
in de browser of aan je eigen kant, met een sleutel die je hier nooit opslaat.
[Wie Figala beheert](https://figala.dev/trust) legt uit wat dat betekent.

## Wie een waarde kan lezen

| Wie | Wat ze krijgen |
|---|---|
| Variabelen opvragen: het dashboard, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | De namen. De waarde van een secret is `null` voor iedereen, ook voor eigenaren |
| `figala run`, `figala db connect` | De waarden, voor één lokaal commando of één lokale verbinding. Hiervoor is een eigenaar of beheerder nodig, of een token met de scope `admin`, en elk gebruik staat in het auditlog |
| `figala export` | De waarden, in `variables.json` en `env/`. Alleen eigenaren en beheerders kunnen de export starten, en elke download staat in het auditlog |
| Je agent via MCP | Nooit een waarde. Geen enkele tool geeft er een terug, dus een waarde kan niet in een gesprek terechtkomen |
| Je app | De eigen variabelen. Een ander project kan er niet bij |
| Medewerkers van Figala | De interne beheeromgeving heeft geen weergave van waarden |

Wijzigingen staan in het auditlog met de namen van de variabelen, zonder de waarden.

## Waar waarden worden gemaskeerd en waar niet

Bekende waarden van secrets worden vervangen door `[redacted]` in:

- het buildlog,
- het log van een migratie en van een eenmalige job (`figala job`),
- het fragment dat naar de AI-uitleg van een mislukte deployment gaat. Daar worden ook gangbare sleutelformaten, wachtwoorden in URL's en
  e-mailadressen verwijderd, zelfs als ze nooit als variabele zijn ingesteld.

**Het runtimelog wordt niet gemaskeerd.** Wat je app tijdens het draaien uitvoert, wordt ongewijzigd opgeslagen. Schrijf geen tokens, volledige requestheaders
of de omgevingsvariabelen naar het log.

Waarden korter dan 4 tekens worden nergens gemaskeerd: als dat wel gebeurde, zou het log onleesbaar worden.

## Secrets in een build

- Een build krijgt alleen de variabelen die zijn gemarkeerd voor gebruik tijdens de build (`--build`) en die met een publiek prefix.
- De waarde bereikt de build als een gemount secret-bestand en wordt dus niet naar een laag van de image geschreven. Een eigen buildstap
  kan de waarde nog steeds naar een bestand kopiëren: doe dat niet.
- `NEXT_PUBLIC_`, `VITE_` en de andere [publieke prefixen](variables.md#public-prefixes-and-build-time) zijn bedoeld voor waarden die de
  browser krijgt. Alles met zo'n naam is openbaar.

## Previews

Een preview krijgt de variabelen van de organisatie, het project en de eigen omgeving, nooit die van productie. Een preview
van een pull request vanuit een fork krijgt geen secrets van de organisatie of het project, en wordt pas gebouwd als een eigenaar of
beheerder die goedkeurt ([Previews](previews.md)).

## Een secret veilig instellen

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Een waarde die niemand hoeft te kennen, laat je door Figala aanmaken. In `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Commit geen secrets: `figala deploy` laat `.env`-bestanden buiten de upload.

## Als een secret uitlekt

1. **Maak de nieuwe sleutel aan** bij de dienst die de sleutel heeft uitgegeven.
2. **Stel die in:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Deploy opnieuw:** `figala redeploy`. Draaiende instanties houden tot dat moment de oude waarde.
4. **Trek de oude sleutel in** bij de dienst die de sleutel heeft uitgegeven. Deze stap stopt het misbruik. Een rollback naar een oudere deployment brengt
   de waarde terug waarmee die deployment draaide, dus een oude sleutel mag niet meer werken.
5. **Controleer het auditlog** in het dashboard op `variables.reveal` en `variables.update`.

Wat je op Figala kunt vervangen:

| Toegangsgegeven | Hoe |
|---|---|
| API-token (`fgl_…`) | Trek het in via het dashboard en maak een nieuw token aan. Tokens verlopen na maximaal 365 dagen, en alleen een hash ervan wordt opgeslagen |
| SMTP-toegangsgegevens | `figala mail smtp revoke <id>`, daarna `figala mail smtp create` |
| Sleutels van een bucket | `POST /v1/buckets/{id}/keys`, of de pagina van de bucket in het dashboard |
| Een gegenereerd secret | `figala env set SESSION_SECRET --stdin` met een nieuwe waarde |
| Wachtwoord van een database | Nog niet beschikbaar. Toegang vanaf het internet staat standaard uit, en `figala db public off` sluit die onmiddellijk af; binnen het cluster kan geen ander project de database bereiken |

## Export en verwijdering

Een export bevat elk secret, omdat het project van jou is; de onderdelen ervan worden versleuteld opgeslagen en gedownload via links
die één uur werken ([Export en overstappen](export.md)).

Als een project wordt verwijderd, blijven de variabelen ervan 7 dagen versleuteld bewaard, zodat het project kan worden hersteld, en worden ze daarna
definitief verwijderd.

## Een probleem melden

Als een secret opduikt op een plek waar dat volgens deze pagina niet kan, laat het ons weten: [Beveiliging](security.md).
