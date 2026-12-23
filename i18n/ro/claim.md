---
description: Implementați (deploy) un folder înainte de a avea un cont Figala, apoi preluați aplicația cu un link de revendicare; limitele unei implementări (deployment) înainte de autentificare.
nav: Implementare înainte de autentificare
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Implementare (deploy) înainte de autentificare

Puteți implementa (deploy) un folder înainte de a avea un cont. Aplicația trece prin build și rulează imediat, dar numai persoana care o revendică
o poate deschide. Astfel, un agent vă arată mai întâi o aplicație online și vă cere abia apoi să vă înregistrați.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

Instrumentul `deploy` al serverului MCP local returnează direct linkul de revendicare (`claim_url`).

## Ce puteți face înainte de autentificare

| Da | Nu |
|---|---|
| implementarea folderului, ori de câte ori este nevoie | un domeniu propriu |
| setarea variabilelor | e-mailul aplicației |
| o bază de date | un volum |
| citirea jurnalelor | a face aplicația publică |

Un fișier `figala.toml` din folder se aplică și aici, în aceste limite: setările unui singur serviciu, o singură bază de date Postgres și
variabilele. Ceea ce trebuie să aștepte până vă autentificați (alte servicii, volume, stocare de fișiere, e-mail, domenii proprii) este omis, iar
`config.warnings` din rezultat numește fiecare parte. CLI face acest lucru începând cu 0.3.0; versiunile anterioare ignoră fișierul înainte de
autentificare.

Adresa aplicației funcționează de la început, dar toți, cu excepția persoanei care o revendică, văd o pagină neutră până când aplicația este revendicată.

## Regulile

- **O oră.** O aplicație pe care nu o revendică nimeni este ștearsă după o oră.
- **Un link de revendicare funcționează 15 minute.** Solicitarea unuia nou (`figala claim`) îl anulează pe cel anterior, așa că un agent
  îl creează atunci când sunteți gata să îl deschideți.
- **Cine acceptă linkul primește aplicația.** Nu îl redirecționați; un agent vi-l transmite nemodificat și nu îl deschide niciodată
  el însuși.
- **După revendicare**, aplicația este un proiect gratuit în organizația dumneavoastră personală, la adresa pe care o alegeți
  (`<name>.figala.app`); după o scurtă verificare a conținutului, oricine o poate deschide. Nu este necesar un card. Accesul temporar al agentului
  se încheie: pentru a continua, acesta se autentifică (`figala login`).
- **O limită zilnică** se aplică pentru fiecare adresă de rețea, iar platforma poate refuza implementările înainte de autentificare atunci când este
  aglomerată (`sandbox.daily_limit`, `sandbox.no_capacity`). Implementările efectuate după autentificare nu au o astfel de limită.

## Pentru un agent

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

API-ul din spate: `POST https://api.figala.dev/v1/sandbox/deployments` fără autentificare returnează implementarea
și un `agent_token` temporar; `PUT /v1/projects/{project_id}/config` cu acest token aplică textul unui fișier
`figala.toml`; `POST /v1/sandbox/deployments/{id}/claim` returnează `claim_url`, `user_code`, `expires_in`
și `interval`. Interogați `GET /v1/sandbox/deployments/{id}` la fiecare `interval` secunde până când `status` este `claimed`. Ghidul complet
de autentificare pentru agenți: `https://figala.dev/auth.md`.
