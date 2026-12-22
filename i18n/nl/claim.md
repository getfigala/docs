---
description: Deploy een map voordat je een Figala-account hebt en neem de app daarna over met een claimlink; de limieten van een deployment vóór het inloggen.
nav: Deployen voordat je inlogt
updated: 2026-11-20
source: claim.md
source_hash: 54eeb118d927e7ed
translation: machine
---
# Deployen voordat je inlogt

Je kunt een map deployen voordat je een account hebt. De app wordt meteen gebouwd en gestart, maar alleen degene die hem claimt
kan hem openen. Zo laat een agent je eerst een live app zien en vraagt hij je daarna om je aan te melden.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

De tool `deploy` van de lokale MCP-server geeft de claimlink (`claim_url`) direct terug.

## Wat je kunt doen voordat je inlogt

| Ja | Nee |
|---|---|
| de map deployen, steeds opnieuw | een eigen domein |
| variabelen instellen | app-e-mail |
| een database | een volume |
| de logs lezen | de app openbaar maken |

Het adres van de app werkt vanaf het begin, maar iedereen behalve degene die de app claimt ziet een neutrale pagina totdat de app geclaimd is.

## De regels

- **Eén uur.** Een app die niemand claimt, wordt na één uur verwijderd.
- **Een claimlink werkt 15 minuten.** Als je een nieuwe aanvraagt (`figala claim`), vervalt de vorige; een agent maakt hem
  daarom pas aan als je klaar bent om hem te openen.
- **Wie de link accepteert, krijgt de app.** Stuur hem niet door; een agent geeft hem ongewijzigd aan je en opent hem nooit
  zelf.
- **Na het claimen** is de app een gratis project in je persoonlijke organisatie, op het adres dat je kiest
  (`<name>.figala.app`); na een korte controle van de inhoud kan iedereen hem openen. Je hebt geen betaalkaart nodig. De tijdelijke
  toegang van de agent eindigt: om verder te gaan, logt hij in (`figala login`).
- **Er geldt een daglimiet** per netwerkadres, en het platform kan deployments zonder inloggen weigeren als het
  druk is (`sandbox.daily_limit`, `sandbox.no_capacity`). Voor deployments na het inloggen geldt zo'n limiet niet.

## Voor een agent

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

De API erachter: `POST https://api.figala.dev/v1/sandbox/deployments` zonder authenticatie geeft de deployment
en een tijdelijke `agent_token` terug; `POST /v1/sandbox/deployments/{id}/claim` geeft `claim_url`, `user_code`, `expires_in`
en `interval` terug. Poll `GET /v1/sandbox/deployments/{id}` elke `interval` seconden totdat `status` gelijk is aan `claimed`. De volledige
inloghandleiding voor agents: `https://figala.dev/auth.md`.
