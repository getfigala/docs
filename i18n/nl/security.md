---
description: Hoe je een beveiligingslek in Figala, de CLI of de MCP-server meldt, wat we met de melding doen, welke CLI-versies fixes krijgen en waar de SBOM staat.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Beveiliging

Als je een kwetsbaarheid in Figala hebt gevonden, meld het dan eerst aan ons en geef ons tijd om het te verhelpen. Op deze pagina lees je hoe je dat doet en wat je
van ons kunt verwachten.

## Een kwetsbaarheid melden

Schrijf naar **support@figala.dev** met "Security" in het onderwerp. Vermeld:

- wat er getroffen is (figala.dev, het dashboard, de API, een adres onder `figala.app`, de CLI, de MCP-server, de
  agent-plugin) en de versie, als het om de CLI gaat;
- de stappen om het te reproduceren, en wat een aanvaller ermee wint;
- of je het aan iemand anders hebt verteld, en wanneer je van plan bent te publiceren.

Zet de details niet in een openbaar GitHub-issue.

| Wij | Binnen |
|---|---|
| bevestigen dat de melding is aangekomen | 2 werkdagen |
| laten je weten of we het kunnen reproduceren en hoe ernstig we het vinden | 10 werkdagen |
| verhelpen een probleem met ernst kritiek of hoog | zo snel als we kunnen, en we laten je de datum weten |
| publiceren een beveiligingsadvies en vermelden je naam, als je dat wilt | wanneer de fix uit is; standaard uiterlijk 90 dagen na je melding, eerder als er misbruik van wordt gemaakt |

Hetzelfde adres staat in [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Binnen de scope

- figala.dev, het dashboard, de API (`/v1`), de externe MCP-server (`/mcp`), het inloggen;
- de isolatie tussen klanten: vanuit je eigen project bij de app, database, bestanden, logs of build-cache van een andere
  klant komen is voor ons de belangrijkste categorie bugs;
- de `figala`-CLI en de bijbehorende MCP-server, de agent-plugin en de skills;
- de platformonderdelen van een app onder `figala.app`: routering, TLS, de wake-up-proxy, de foutpagina's.

**Buiten de scope:** de code van de apps die onze klanten op Figala draaien. Als een app onder `figala.app` of een eigen domein
kwetsbaar is, meld het dan aan de eigenaar; als de app wordt gebruikt voor phishing of malware, gebruik dan het [meldformulier](https://figala.dev/report).

## Testregels

We ondernemen geen juridische stappen tegen onderzoek dat te goeder trouw wordt gedaan en dat deze regels volgt:

- gebruik alleen je eigen account en projecten; het gratis abonnement is voor bijna alles genoeg;
- stop zodra je gegevens ziet die niet van jou zijn, bewaar ze niet en vertel ons wat je hebt gezien;
- geen denial of service, loadtests, spam, social engineering of fysieke aanvallen;
- geen geautomatiseerde scans van adressen onder `figala.app` of van eigen domeinen: die zijn van onze klanten.

## De CLI: ondersteunde versies en updates

- Beveiligingsfixes worden uitgebracht in een nieuwe release van de CLI. De nieuwste versie is gratis voor iedereen en draait op dezelfde systemen als
  de eerdere versies, dus we verhelpen problemen in de nieuwste versie en doen geen backports.
- We ondersteunen de CLI minstens vijf jaar met beveiligingsupdates: tot ten minste december 2031.
- De optie `--version` toont je versie. Update met `npm install -g figala@latest`, `brew upgrade figala` of het
  [installatiescript](https://figala.dev/install.sh).
- Beveiligingsadviezen worden gepubliceerd op GitHub onder [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Software bill of materials

Elke CLI-release heeft een SBOM in CycloneDX-formaat: `dist/figala.cdx.json` in het npm-pakket, en
`figala.cdx.json` en `figala-binaries.cdx.json` bij de release op GitHub. De checksums ervan staan in `SHA256SUMS`, dat
is voorzien van een attestatie van de buildherkomst.

## Hoe we je gegevens beschermen

De technische en organisatorische maatregelen staan in Bijlage 1 van de
[Verwerkersovereenkomst](https://figala.dev/legal/dpa). Wat klanten van elkaar scheidt, en wat we testen met de
datum van de laatste run, staat op [figala.dev/security](https://figala.dev/security). Het bedrijf, elke provider die met je
gegevens in aanraking komt en wat er nog ontbreekt, staan op [figala.dev/trust](https://figala.dev/trust). Secrets hebben een eigen pagina:
[Hoe secrets worden behandeld](secrets.md). De sandbox en de netwerklimieten van je apps staan op de [pagina over limieten](limits.md).
