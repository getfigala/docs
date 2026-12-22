---
description: Distribuisci una cartella prima di avere un account Figala, poi prendi in carico l'app con un link di rivendicazione; i limiti di un deployment prima dell'accesso.
nav: Distribuire prima dell'accesso
updated: 2026-11-20
source: claim.md
source_hash: 54eeb118d927e7ed
translation: machine
---
# Distribuire prima dell'accesso

Puoi distribuire una cartella prima di avere un account. L'app viene compilata e avviata subito, ma solo chi la rivendica
può aprirla. È così che un agente ti mostra prima un'app online e ti chiede di registrarti dopo.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

Lo strumento `deploy` del server MCP locale restituisce direttamente il link di rivendicazione (`claim_url`).

## Cosa puoi fare prima dell'accesso

| Sì | No |
|---|---|
| distribuire la cartella, più e più volte | un dominio personalizzato |
| impostare variabili | e-mail dell'app |
| un database | un volume |
| leggere i log | rendere pubblica l'app |

L'indirizzo dell'app funziona da subito, ma finché l'app non viene rivendicata tutti, tranne chi la rivendica, vedono una pagina neutra.

## Le regole

- **Un'ora.** Un'app che nessuno rivendica viene eliminata dopo un'ora.
- **Un link di rivendicazione vale 15 minuti.** Chiederne uno nuovo (`figala claim`) annulla il precedente, quindi un agente
  lo crea quando sei pronto ad aprirlo.
- **Chi accetta il link ottiene l'app.** Non inoltrarlo; un agente te lo consegna invariato e non lo apre mai
  di persona.
- **Dopo la rivendicazione** l'app è un progetto gratuito nella tua organizzazione personale, all'indirizzo che scegli
  (`<name>.figala.app`); dopo un breve controllo dei contenuti chiunque può aprirla. Non serve una carta. L'accesso
  temporaneo dell'agente termina: per continuare, l'agente accede (`figala login`).
- **Un limite giornaliero** vale per ogni indirizzo di rete, e la piattaforma può rifiutare i deployment prima dell'accesso quando è
  sotto carico (`sandbox.daily_limit`, `sandbox.no_capacity`). I deployment effettuati dopo l'accesso non hanno questo limite.

## Per un agente

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

L'API sottostante: `POST https://api.figala.dev/v1/sandbox/deployments` senza autenticazione restituisce il deployment
e un `agent_token` temporaneo; `POST /v1/sandbox/deployments/{id}/claim` restituisce `claim_url`, `user_code`, `expires_in`
e `interval`. Interroga `GET /v1/sandbox/deployments/{id}` ogni `interval` secondi finché `status` non è `claimed`. La guida
completa all'accesso per gli agenti: `https://figala.dev/auth.md`.
