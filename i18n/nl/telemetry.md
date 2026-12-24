---
description: Wat de Figala CLI en de MCP-servers versturen, en wat niet. Geen telemetrie, geen installatie-id, geen crashrapporten; de exacte headers, wat je map verlaat bij een deployment, en hoe lang het wordt bewaard.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Wat de CLI verstuurt

De Figala CLI heeft geen telemetrie. Hij verstuurt geen gebruiksgebeurtenissen, geen installatie-id en geen crashrapporten, en hij controleert niet op updates. Er is
niets om uit te schakelen.

Hij maakt verbinding met `api.figala.dev`, alleen wanneer een commando het platform nodig heeft: `figala help` en `figala --version` openen geen verbinding
(gemeten met versie 0.3.0 op 2026-12-24). In twee gevallen maakt hij ergens anders verbinding mee: een deployment vanuit een map uploadt het pakket naar het
adres dat de API geeft, en `figala db connect`, `figala db shell` en `figala run` openen een tunnel naar je database.

## Bij elk verzoek

- Een `User-Agent`-header: de versie van de CLI, het besturingssysteem en de versie van Node.js, bijvoorbeeld `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Je token, als je bent ingelogd, en de organisatie waarin je werkt.

Het verbindingslogboek (IP-adres, pad, tijd) wordt 30 dagen bewaard, voor beveiliging en probleemoplossing.

## Bij een deployment vanuit een map

- De bestanden van de map, behalve wat `.gitignore` en `.figalaignore` uitsluiten. `.git`, `node_modules`, `.figala` en elk `.env*`-bestand
  blijven altijd op je computer.
- Zonder account ([deployen vóór het inloggen](claim.md)) ook de versie van de CLI en de naam van de agent die hem uitvoert, als de agent dat
  aangeeft in een omgevingsvariabele (`claude-code`, `codex`, `cursor`), en anders `figala-cli`. Samen met je IP-adres dienen ze om de
  dagelijkse limiet af te dwingen, en ze worden na 30 dagen verwijderd.

## De MCP-servers

- **Lokaal** (`figala mcp`): dit is de CLI, dus al het bovenstaande geldt. Hij verstuurt je gesprek en je prompts niet; een toolaanroep
  verstuurt alleen zijn eigen parameters.
- **Gehost** (`mcp.figala.dev`): deze krijgt de toolaanroepen die je agent doet, met hun parameters, en de naam van de client die je
  hebt toegestaan. Hij kan je computer en het gesprek niet zien.

Wijzigingen door een persoon of door een agent staan een jaar in het auditlog van je organisatie: welke persoon of welk token, wat, wanneer, en vanaf welk
IP-adres.

## Op je computer

- `.figala/` in het project: bij welk project de map hoort. Vóór het inloggen ook het token van de tijdelijke app.
- Het inlogtoken in de sleutelhanger van het systeem; zonder sleutelhanger in een bestand dat alleen jij kunt lezen.

De broncode van de CLI en van de lokale MCP-server is openbaar: [github.com/getfigala/cli](https://github.com/getfigala/cli). De volledige lijst
van de gegevens die we verwerken staat in de [privacyverklaring](https://figala.dev/legal/privacy).
