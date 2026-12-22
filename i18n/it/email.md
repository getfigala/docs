---
description: E-mail transazionali dalla tua app su Figala: come attivarle, le variabili SMTP, il tuo dominio di invio con tre CNAME e DMARC, i limiti mensili, i bounce e il log.
nav: E-mail dell'app
updated: 2026-12-05
source: email.md
source_hash: 523119124e08dc2e
translation: machine
---
# E-mail dell'app

La tua app può inviare e-mail transazionali (conferme di registrazione, reimpostazioni della password, ricevute, notifiche) dal tuo
dominio tramite SMTP. Figala prende in carico il messaggio, lo conserva finché non viene consegnato e registra bounce e segnalazioni. Non
ci sono caselle di posta, inoltri né newsletter: l'e-mail dell'app serve per i messaggi che una persona riceve perché ha fatto
qualcosa nella tua app.

## Attivala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Oppure `figala mail enable` e `figala mail domains add example.com`; con MCP: `mail_setup`. Ogni servizio del progetto
riceve poi una propria credenziale SMTP tramite queste variabili:

| Variabile | Valore |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS dal primo byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | la credenziale del servizio |
| `SMTP_FROM` | `noreply@<your domain>` quando un dominio di invio è attivo; prima di allora, sul piano gratuito `<name>@apps.figala.app`, su un piano a pagamento il mittente di prova |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

In `figala.toml` puoi farvi riferimento come `${{mail.SMTP_URL}}`. La credenziale funziona solo dall'ambiente di quel
servizio; un'app che gira altrove non può usarla.

## Il tuo dominio di invio

Il mittente (`From` e quello della busta) deve trovarsi su un dominio di invio del progetto o su un suo sottodominio. Aggiungi il dominio
radice (`example.com`); Figala fornisce tre record `CNAME` e un record `DMARC` se il dominio non ne ha uno:

| Tipo | Nome | Punta a |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nome sotto `dk.figala.app` (dall'output) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nome sotto `dk.figala.app` (dall'output) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (qui tornano i bounce) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, solo se non hai ancora un DMARC (renderlo più restrittivo spetta a te) |

La tua posta esistente (MX, SPF del tuo provider di posta) non cambia. `figala mail domains status example.com` (o
`mail_dns_status`) mostra ogni record insieme a ciò che il DNS risponde in questo momento.

Finché un dominio non è attivo:

- **Sul piano gratuito** non hai un dominio di invio tuo (un dominio personalizzato richiede un piano a pagamento). L'app invia da
  `<name>@apps.figala.app`, dove `<name>` è l'indirizzo figala.app del progetto, a qualsiasi destinatario. Le risposte vanno al
  proprietario del progetto, a meno che l'app non imposti un proprio `Reply-To`.
- **Su un piano a pagamento** l'app può inviare messaggi di prova da `<project>@sandbox.figala.dev`, solo agli indirizzi verificati
  del team del progetto (50 al giorno per progetto).

## Limiti

- **Al mese**, in base al piano: gratuito 200 (al massimo 50 al giorno), Pro 2.500, Business 5.000, Studio 5.000, Agency 10.000
  messaggi; altri in pacchetti da 10.000 (non sul piano gratuito). All'80% ricevi un avviso; al 100% il server rifiuta i nuovi messaggi (`550 [mail.quota]`) fino al
  mese successivo o all'aggiunta di un pacchetto.
- **Nei primi 14 giorni di un nuovo progetto**: al massimo 100 messaggi al giorno su un piano a pagamento (il piano gratuito resta a 50 al giorno).
- **Un destinatario per messaggio**, al massimo 10 MB.
- **L'invio massivo viene rifiutato.** Se lo stesso messaggio va a molti indirizzi diversi entro un'ora (20 per un nuovo
  progetto), l'invio si interrompe per l'intero progetto: è così che si presenta un modulo di contatto dirottato.
- Un rifiuto temporaneo è `451`: riprova più tardi, come fanno da soli i client SMTP.

## Bounce, segnalazioni e log

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Un hard bounce o una segnalazione di spam inserisce l'indirizzo nella lista di soppressione del progetto: i messaggi verso quell'indirizzo vengono rifiutati con
`550`, così la tua reputazione come mittente resta pulita. Se l'indirizzo torna a funzionare, rimuovilo con
`figala mail suppressions remove <address>`. Con MCP: `mail_log`, `mail_suppressions`.

## SMTP in uscita verso altri provider

I server non consentono connessioni in uscita verso internet sulle porte 25, 465 e 587. Per inviare tramite un altro
provider (per esempio un servizio di newsletter), usa la sua API HTTP.
