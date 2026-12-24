---
description: Zeventien hostingplatforms met een officiële MCP-server, vergeleken op wat een agent ermee kan doen: een lokale map deployen, logs lezen, terugdraaien, Postgres aanmaken en herstellen naar een tijdstip.
nav: Hosting met een MCP-server
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# App-hosting met een MCP-server die deployt, logs leest en terugdraait

**Kort antwoord.** Bijna elk app-platform heeft nu een officiële MCP-server, dus een agent zoals Claude Code, Cursor of
Codex kan op de meeste ervan deployen. Ze verschillen in wat er gebeurt als er iets misgaat. Voor het teruggaan naar een eerdere
versie vonden we een gedocumenteerde tool bij Vercel, Pethost en Figala. Voor het herstellen van een Postgres-database naar een tijdstip
vonden we er een bij Railway, Fly.io, Sliplane en Figala. Is je project een map zonder Git-repository, kijk dan naar Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev of Figala.

Deze pagina is geschreven door Figala. De feiten over de andere platforms komen uit hun eigen documentatie, repository's en gepubliceerde
packages, gelezen op 23 december 2026 en vermeld onder [Bronnen](sources.md#hosting-with-an-mcp-server).

## De vergelijking

**Ja** betekent dat er een tool of een uitspraak van de aanbieder voor bestaat. **Deels** betekent dat het werkt met een beperking, die
onder de tabellen wordt uitgelegd. **Niet gedocumenteerd** betekent dat we geen uitspraak in de ene of de andere richting vonden: het kan toch werken.

### Deployen, logs en teruggaan

| Platform | Deployt een lokale map | Runtime- en buildlogs | Gaat terug naar een eerdere versie |
|---|---|---|---|
| **Figala** | ja, de lokale server | beide | ja, `rollback` |
| **Vercel** | deels: bestandsinhoud, tot 300 bestanden en 4 MiB | beide | ja, `request_rollback` |
| **Netlify** | ja | requestlogs | niet gedocumenteerd |
| **Render** | niet gedocumenteerd | beide | niet gedocumenteerd |
| **Railway** | ja, de lokale server | beide | niet gedocumenteerd |
| **Fly.io** | niet gedocumenteerd | beide | deels: een eerdere commit of image deployen |
| **Heroku** | ja, de lokale server | runtime | niet gedocumenteerd |
| **Cloudflare** | niet gedocumenteerd | beide | ja voor Pages, via een algemene tool |
| **DigitalOcean** | niet gedocumenteerd | beide | niet gedocumenteerd |
| **Northflank** | niet gedocumenteerd | ja, `diagnose` | niet gedocumenteerd |
| **Koyeb** | ja | beide | niet gedocumenteerd |
| **Zeabur** | niet gedocumenteerd | beide | niet gedocumenteerd |
| **Sliplane** | niet gedocumenteerd | runtime | deels: een eerdere image-tag deployen |
| **Clever Cloud** | nee | runtime | deels: een eerdere commit deployen |
| **Pethost** | ja | beide | ja, `DeployProject` met een eerdere deployment |
| **Nodion** | deels: een push naar de Git-remote van Nodion | ja | niet gedocumenteerd |
| **Hostim.dev** | ja | beide | niet gedocumenteerd |

### Database en domein

| Platform | Maakt Postgres aan | Herstelt Postgres naar een tijdstip | Voegt een eigen domein toe |
|---|---|---|---|
| **Figala** | ja | ja, in een nieuwe database | ja |
| **Vercel** | niet gedocumenteerd | niet gedocumenteerd | ja |
| **Netlify** | deels: alleen instructies | niet gedocumenteerd | niet gedocumenteerd |
| **Render** | ja | niet gedocumenteerd | niet gedocumenteerd |
| **Railway** | ja | ja, met het Pro-abonnement, als het vooraf was ingeschakeld | ja, de lokale server |
| **Fly.io** | ja | ja, in een nieuw cluster | nee, certificaten zijn alleen-lezen |
| **Heroku** | deels: een algemene tool voor add-ons | niet gedocumenteerd | niet gedocumenteerd |
| **Cloudflare** | niet gedocumenteerd (D1 is SQLite) | niet gedocumenteerd voor Postgres | ja |
| **DigitalOcean** | ja | niet gedocumenteerd | ja |
| **Northflank** | ja | niet gedocumenteerd | niet gedocumenteerd |
| **Koyeb** | niet gedocumenteerd | niet gedocumenteerd | niet gedocumenteerd |
| **Zeabur** | deels: vanuit een template | niet gedocumenteerd | ja |
| **Sliplane** | ja | ja, in een nieuwe database | ja |
| **Clever Cloud** | ja, via een algemene tool | niet gedocumenteerd | ja, via een algemene tool |
| **Pethost** | ja | niet gedocumenteerd; het herstelt snapshots | ja |
| **Nodion** | ja | niet gedocumenteerd | niet gedocumenteerd |
| **Hostim.dev** | ja | nee | ja |

### Adressen

| Platform | Serveradres of commando |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp`, of `figala mcp` op je computer |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp`, of `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com`, of `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp`, of `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | geïnstalleerd vanuit de eigen repository |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

Voor Scalingo vonden we geen officiële MCP-server in de documentatie of in de GitHub-organisatie.

Een lijst met tools is niet het hele platform. Render heeft bijvoorbeeld rollbacks en herstel naar een tijdstip in het dashboard;
de tabellen zeggen alleen wat de gedocumenteerde MCP-tools doen. Railway heeft twee servers met verschillende tools. Cloudflare, Clever Cloud
en Northflank hebben ook een algemene tool die meer van hun API kan bereiken dan de tools met een eigen naam.

## Wat je controleert voordat je een agent laat deployen

1. **Ziet hij je bestanden?** Een externe server kan je computer niet lezen. Ofwel staat het project in een Git-repository, ofwel heb je
   een lokale server of een CLI nodig.
2. **Kan hij lezen waarom een deployment is mislukt?** Zonder de buildlog en de runtimelog gokt de agent.
3. **Kan hij iets ongedaan maken?** Zoek naar een rollback van de app en een herstel van de database. Dat zijn twee verschillende dingen: teruggaan
   naar de vorige versie brengt verwijderde rijen niet terug.
4. **Wie bevestigt een destructieve stap?** De agent moet het je vragen vóór een rollback, een herstel of een verwijdering.
5. **Wie kan geld uitgeven?** Bij facturering op basis van verbruik verandert een agent die services toevoegt of in een lus deployt je factuur.
6. **Bereiken secrets het model?** Alles wat een tool teruggeeft, komt in de context van het model.

## Hoe het werkt op Figala

De tools zijn op beide servers hetzelfde; de [MCP-referentie](../mcp.md) vermeldt ze allemaal met hun parameters.

| Stap | Tool |
|---|---|
| Een map, een repository of een template deployen | `deploy` |
| Op het resultaat wachten, de oorzaak van een fout lezen | `deployment_status`, `explain_failure` |
| De runtimelog of een buildlog lezen | `logs` |
| Teruggaan naar een eerdere deployment | `rollback` (jij bevestigt het) |
| Een database aanmaken, er alleen-lezen query's op uitvoeren | `add_database`, `query_database` |
| Herstellen naar een tijdstip, in een nieuwe database naast de oude | `restore_database` |
| Een domein toevoegen, e-mail vanuit de app instellen | `add_domain`, `mail_setup` |

- **Geld:** geen enkele Figala-tool kan betalen, het abonnement wijzigen of een project verwijderen. De agent geeft je in plaats daarvan een link. Een
  abonnement heeft een vaste prijs, dus een lus van deployments verandert de factuur niet.
- **Secrets:** geen enkel resultaat bevat de waarde van een secret, een wachtwoord of een token.
- **Voordat je een account hebt:** de lokale server deployt eerst de map en geeft je een link om de app te claimen.
  [Deployen vóór het inloggen](../claim.md).

Om het te proberen, installeer je de CLI en voeg je de server toe aan Claude Code:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Andere clients staan op [Je agent koppelen](../agents.md). Vraag daarna:

<!-- prompt -->

> Deploy deze app naar Figala met een Postgres-database en laat me weten wanneer hij live is.

<!-- /prompt -->

## Wanneer een ander platform beter past

- **Je app is een Next.js-frontend die een edge-netwerk of veel regio's nodig heeft:** Vercel. Figala draait in één regio,
  Neurenberg.
- **Je draait al op Railway, Render of Fly.io:** hun servers dekken deployments, logs en databases. Een MCP-server alleen is
  geen reden om over te stappen.
- **Je bouwt op Workers:** Cloudflare.
- **Je wilt één hele server voor veel kleine projecten:** Pethost verkoopt die voor een vaste prijs.

## Vragen

### Is een MCP-server beter dan een CLI voor een agent?

Voor een agent in een terminal ontlopen de twee elkaar weinig: hij kan een CLI met JSON-uitvoer net zo goed gebruiken. Een MCP-server helpt waar
geen terminal is (claude.ai, ChatGPT), en hij beschrijft zijn tools zelf aan het model. Figala heeft beide, met dezelfde
functies.

### Kan de agent zelf terugdraaien?

Op Figala kan hij de rollback starten, en jij bevestigt die. Claude Code vraagt het je bij elke aanroep; in een run zonder een persoon
weigert het de stap, en er verandert niets.

### Welke clients werken?

Elke client die MCP via HTTP of stdio ondersteunt. We hebben Figala gecontroleerd met Claude Code, Codex en claude.ai.
