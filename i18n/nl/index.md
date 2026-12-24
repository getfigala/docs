---
description: Deploy je eerste app op Figala met je AI-agent of één commando, nog voordat je een account hebt, en claim de app daarna.
nav: Je eerste app deployen
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Je eerste app deployen

<!-- box: fit -->

### Waar Figala voor is

Complete apps: webservices, workers op de achtergrond, cronjobs, Postgres met herstel naar een tijdstip, bestandsopslag en
app-e-mail in één project, voor een vaste prijs per maand, met de data in de EU (Neurenberg). Je AI-agent kan dat allemaal doen.

### Waar het niet voor is

GPU-werk en het draaien van AI-modellen, edge-functies, mailboxen en nieuwsbrieven. Een request mag hoogstens 125 seconden
duren en een upload hoogstens 100 MB groot zijn.

<!-- /box -->

Deze pagina brengt je naar je eerste live app. Dat kan op twee manieren: je agent deployt de app, of je voert één commando
uit. Beide beginnen zonder account; aan het eind krijg je een link die het project in je account zet.

## 1. Koppel je agent

De lokale MCP-server maakt deel uit van het commando `figala`, dus installeer dat eerst (Node.js 22 of nieuwer):

```bash
npm i -g figala
```

Voeg de server daarna toe aan je agent:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

De gehoste server logt in met OAuth in de browser. Hij kan je computer niet zien, dus hij deployt repositories en
templates.

<!-- /tabs -->

Andere agents en de plug-ins met skills: [Je agent koppelen](agents.md).

## 2. Vraag je agent om te deployen

Open de map van de app in je agent en schrijf:

<!-- prompt -->

> Zet deze app op Figala.

<!-- /prompt -->

De agent leest de map, schrijft een `figala.toml` als de app er een nodig heeft, en deployt. Als de app een database nodig
heeft, maakt hij er een aan en geeft hij de app het adres ervan als variabele. De build start meteen, zonder account.

## 3. Claim het project

Aan het eind geeft de agent je een claimlink. Open die, log in met GitHub, Google of e-mail, en het project is van jou.

1. **Open de link.** Die laat zien wat er is gedeployd: de services, de database, het adres.
2. **Log in of maak een account aan.** Het project gaat als gratis project naar je persoonlijke organisatie, op `<name>.figala.app`.
   Je hebt geen creditcard nodig; een eigen domein en een app die nooit slaapt krijg je met Pro.
3. **Klaar.** Koppel GitHub, en elke push wordt gedeployd.

Een app die je vóór het inloggen hebt gedeployd, wacht één uur op je; een claimlink werkt 15 minuten, en `figala claim`
geeft je een nieuwe. Meer: [Deployen vóór het inloggen](claim.md).

## 4. Hetzelfde zonder agent

Vanuit de map van de app, zonder iets te installeren:

```bash
npx figala deploy
```

De CLI pakt de map in (zonder `.git`, `node_modules`, `.env*` en wat `.gitignore` uitsluit), maakt er een build van, wacht
tot de app live is en toont het adres. Elk commando heeft `--json`-uitvoer; onder een agent of in CI stelt de CLI nooit een
vraag. Als inloggen nodig is, stopt hij met exitcode 3 en staat de link in de uitvoer.

## Limieten voor de eerste dag

| Wat | Limiet | Wat je doet |
|---|---|---|
| Requestbody | 100 MB | Upload grote bestanden direct naar bestandsopslag met een presigned URL. |
| Responstijd | 125 s | Het antwoord moet binnen die tijd beginnen; werk dat langer duurt, hoort in een job of een worker. |
| Live verbinding | 30 s | SSE en WebSocket sturen minstens zo vaak een heartbeat. |
| Cookies onder `figala.app` | niet geïsoleerd | Zet nooit een cookie op het bovenliggende domein; gebruik voor een gevoelige app je eigen domein. |
| Secrets | niet in het bestand | Sleutels en wachtwoorden zet je in variabelen (`figala env set`), nooit in `figala.toml`. |

Alle limieten, eerlijk vermeld: [Limieten](limits.md).

## Hoe verder

<!-- next -->

- [Frameworks](frameworks/README.md): Next.js, Nuxt, React Router, Nitro en Astro, met de geteste configuratie.
- [figala.toml](figala-toml.md): services, databases en variabelen in één bestand.
- [Eigen domeinen](domains.md): de records die je instelt, per DNS-provider, met het apex-domein.

<!-- /next -->
