---
description: Hoe je een kwetsbaarheid in Figala, de CLI of de MCP-server meldt, wat we met de melding doen, welke CLI-versies fixes krijgen en waar de SBOM staat.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Beveiliging

Als je een kwetsbaarheid in Figala hebt gevonden, meld die dan eerst bij ons en geef ons tijd om haar te verhelpen. Op deze pagina staat hoe,
en wat je van ons kunt verwachten.

## Een kwetsbaarheid melden

Schrijf naar **support@figala.dev** met "Security" in het onderwerp. Vermeld:

- wat er getroffen is (figala.dev, het dashboard, de API, een adres onder `figala.app`, de CLI, de MCP-server, de agent-plugin)
  en de versie, als het om de CLI gaat;
- de stappen om het te reproduceren, en wat een aanvaller ermee wint;
- of je het aan iemand anders hebt verteld, en wanneer je van plan bent het te publiceren.

Zet de details alsjeblieft niet in een openbaar GitHub-issue.

| Wij | Binnen |
|---|---|
| bevestigen dat de melding is aangekomen | 2 werkdagen |
| laten je weten of we het kunnen reproduceren en hoe ernstig we het vinden | 10 werkdagen |
| verhelpen een probleem met kritieke of hoge ernst | zo snel als we kunnen, en we laten je de datum weten |
| publiceren een beveiligingsadvies en noemen je naam, als je dat wilt | wanneer de fix uit is; standaard uiterlijk 90 dagen na je melding, eerder als het wordt misbruikt |

Hetzelfde adres staat in [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Binnen scope

- figala.dev, het dashboard, de API (`/v1`), de remote MCP-server (`/mcp`), het inloggen;
- de isolatie tussen klanten: vanuit je eigen project bij de app, database, bestanden, logs of build-cache van een andere klant
  komen is voor ons de belangrijkste categorie bugs;
- de `figala`-CLI en de MCP-server ervan, de agent-plugin en de skills;
- de platformonderdelen van een app onder `figala.app`: routing, TLS, de wake-up-proxy, de foutpagina's.

**Buiten scope:** de code van de apps die onze klanten op Figala draaien. Als een app onder `figala.app` of een eigen domein
kwetsbaar is, meld dat dan aan de eigenaar; als die wordt gebruikt voor phishing of malware, gebruik dan het [meldformulier](https://figala.dev/report).

## Regels voor testen

We ondernemen geen juridische stappen tegen onderzoek dat te goeder trouw is uitgevoerd en zich aan deze regels houdt:

- gebruik alleen je eigen Account en projecten; het gratis abonnement is voor bijna alles genoeg;
- stop zodra je gegevens ziet die niet van jou zijn, bewaar ze niet en vertel ons wat je hebt gezien;
- geen denial of service, loadtests, spam, social engineering of fysieke aanvallen;
- geen geautomatiseerd scannen van adressen onder `figala.app` of van eigen domeinen: die zijn van onze klanten.

## De CLI: ondersteunde versies en updates

- Beveiligingsfixes verschijnen in een nieuwe release van de CLI. De nieuwste versie is gratis voor iedereen en draait op dezelfde systemen als
  de eerdere, dus we verhelpen problemen in de nieuwste versie en backporten niet.
- We ondersteunen de CLI minstens vijf jaar met beveiligingsupdates: tot minstens december 2031.
- De flag `--version` toont je versie. Update met `npm install -g figala@latest`, `brew upgrade figala` of het
  [installatiescript](https://figala.dev/install.sh).
- Beveiligingsadviezen worden op GitHub gepubliceerd onder [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Software bill of materials

Bij elke CLI-release hoort een SBOM in CycloneDX-formaat: `dist/figala.cdx.json` in het npm-pakket, en
`figala.cdx.json` en `figala-binaries.cdx.json` bij de release op GitHub. De checksums ervan staan in `SHA256SUMS`, waaraan
een build-provenance-attestatie is gekoppeld.

## Hoe we je gegevens beschermen

De technische en organisatorische maatregelen staan in bijlage 1 van de
[verwerkersovereenkomst](https://figala.dev/legal/dpa). De sandbox en de netwerklimieten van je apps staan op de
[pagina met limieten](limits.md).
