---
description: Deploy een map voordat je een Figala-account hebt en neem de app daarna over met een claimlink; de limieten van een deployment vóór het inloggen.
nav: Deployen vóór het inloggen
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Deployen vóór het inloggen

Je kunt een map deployen voordat je een account hebt. De app wordt meteen gebouwd en draait direct, maar alleen de persoon die de app claimt,
kan deze openen. Zo kan een agent je eerst een live app laten zien en je daarna vragen om je te registreren.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

De tool `deploy` van de lokale MCP-server geeft de claimlink (`claim_url`) direct terug.

## Wat je kunt doen vóór het inloggen

| Ja | Nee |
|---|---|
| de map deployen, zo vaak als je wilt | een eigen domein |
| variabelen instellen | app-e-mail |
| een database | een volume |
| de logs lezen | de app openbaar maken |

Een `figala.toml` in de map geldt ook hier, binnen deze limieten: de instellingen van één service, één Postgres en de
variabelen. Wat moet wachten tot je inlogt (extra services, volumes, bestandsopslag, e-mail, eigen domeinen), wordt weggelaten, en
`config.warnings` in het resultaat noemt elk onderdeel. De CLI doet dit vanaf 0.3.0; eerdere versies negeren het bestand vóór
het inloggen.

Het adres van de app werkt vanaf het begin, maar iedereen behalve degene die de app claimt, ziet een neutrale pagina totdat de app is geclaimd.

## De regels

- **Eén uur.** Een app die niemand claimt, wordt na één uur verwijderd.
- **Een claimlink werkt 15 minuten.** Als je een nieuwe aanvraagt (`figala claim`), vervalt de vorige. Een agent
  maakt de link daarom pas aan wanneer je klaar bent om hem te openen.
- **Wie de link accepteert, krijgt de app.** Stuur de link niet door; een agent geeft hem ongewijzigd aan jou en opent hem nooit
  zelf.
- **Na het claimen** is de app een gratis project in je persoonlijke organisatie, op het adres dat je kiest
  (`<name>.figala.app`); na een korte inhoudscontrole kan iedereen de app openen. Er is geen betaalkaart nodig. De tijdelijke
  toegang van de agent eindigt: om verder te gaan, logt de agent in (`figala login`).
- **Een daglimiet** geldt per netwerkadres, en het platform kan deployments vóór het inloggen weigeren wanneer het
  druk is (`sandbox.daily_limit`, `sandbox.no_capacity`). Voor deployments na het inloggen geldt zo'n limiet niet.

## Voor een agent

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

De API erachter: `POST https://api.figala.dev/v1/sandbox/deployments` zonder authenticatie geeft de deployment
en een tijdelijk `agent_token` terug; `PUT /v1/projects/{project_id}/config` met dat token past de tekst van een
`figala.toml` toe; `POST /v1/sandbox/deployments/{id}/claim` geeft `claim_url`, `user_code`, `expires_in`
en `interval` terug. Poll `GET /v1/sandbox/deployments/{id}` elke `interval` seconden totdat `status` de waarde `claimed` heeft. De volledige
inloghandleiding voor agents: `https://figala.dev/auth.md`.
