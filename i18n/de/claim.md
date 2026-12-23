---
description: Stellen Sie einen Ordner bereit, bevor Sie ein Figala-Konto haben, und übernehmen Sie die App danach mit einem Übernahme-Link; die Limits eines Deployments vor der Anmeldung.
nav: Bereitstellen vor der Anmeldung
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Bereitstellen vor der Anmeldung

Sie können einen Ordner bereitstellen, bevor Sie ein Konto haben. Die App wird sofort gebaut und ausgeführt, aber nur die Person, die sie übernimmt,
kann sie öffnen. So zeigt Ihnen ein Agent zuerst eine App, die live ist, und bittet Sie erst danach, sich zu registrieren.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

Das Tool `deploy` des lokalen MCP-Servers gibt den Übernahme-Link (`claim_url`) direkt zurück.

## Was Sie vor der Anmeldung tun können

| Ja | Nein |
|---|---|
| den Ordner bereitstellen, beliebig oft | eine eigene Domain |
| Variablen setzen | App-E-Mail |
| eine Datenbank | ein Volume |
| die Logs lesen | die App öffentlich machen |

Eine `figala.toml` im Ordner gilt auch hier, innerhalb dieser Limits: die Einstellungen eines Service, eine Postgres-Datenbank und die
Variablen. Was bis zu Ihrer Anmeldung wartet (weitere Services, Volumes, Dateispeicher, E-Mail, eigene Domains), wird ausgelassen, und
`config.warnings` im Ergebnis nennt jeden dieser Teile. Die CLI tut dies ab 0.3.0; frühere Versionen ignorieren die Datei vor der
Anmeldung.

Die Adresse der App funktioniert von Anfang an, aber bis zur Übernahme sehen alle außer der übernehmenden Person eine neutrale Seite.

## Die Regeln

- **Eine Stunde.** Eine App, die niemand übernimmt, wird nach einer Stunde gelöscht.
- **Ein Übernahme-Link funktioniert 15 Minuten lang.** Wenn Sie einen neuen anfordern (`figala claim`), wird der vorherige ungültig. Ein Agent
  erstellt ihn daher erst, wenn Sie bereit sind, ihn zu öffnen.
- **Wer den Link annimmt, erhält die App.** Leiten Sie ihn nicht weiter; ein Agent gibt ihn unverändert an Sie weiter und öffnet ihn nie
  selbst.
- **Nach der Übernahme** ist die App ein kostenloses Projekt in Ihrer persönlichen Organisation, unter der Adresse, die Sie wählen
  (`<name>.figala.app`); nach einer kurzen Inhaltsprüfung kann jeder sie öffnen. Es ist keine Karte erforderlich. Der temporäre
  Zugriff des Agenten endet: Um fortzufahren, meldet er sich an (`figala login`).
- **Ein Tageslimit** gilt pro Netzwerkadresse, und die Plattform kann Deployments vor der Anmeldung ablehnen, wenn sie
  ausgelastet ist (`sandbox.daily_limit`, `sandbox.no_capacity`). Für Deployments nach der Anmeldung gibt es kein solches Limit.

## Für einen Agenten

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

Die API dahinter: `POST https://api.figala.dev/v1/sandbox/deployments` ohne Authentifizierung gibt das Deployment
und ein temporäres `agent_token` zurück; `PUT /v1/projects/{project_id}/config` mit diesem Token wendet den Text einer
`figala.toml` an; `POST /v1/sandbox/deployments/{id}/claim` gibt `claim_url`, `user_code`, `expires_in`
und `interval` zurück. Fragen Sie `GET /v1/sandbox/deployments/{id}` alle `interval` Sekunden ab, bis `status` den Wert `claimed` hat. Die vollständige
Anleitung zur Anmeldung für Agenten: `https://figala.dev/auth.md`.
