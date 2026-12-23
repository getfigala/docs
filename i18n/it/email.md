---
description: E-mail transazionali dalla tua app su Figala: come attivarle, le variabili SMTP, il tuo dominio di invio con tre CNAME e DMARC, i limiti mensili, i bounce e il log.
nav: E-mail dell'app
updated: 2026-12-23
source: email.md
source_hash: d0e09d7578c55a34
translation: machine
---
# E-mail dell'app

La tua app può inviare e-mail transazionali (conferme di registrazione, reimpostazioni della password, ricevute, notifiche) dal tuo
dominio tramite SMTP. Figala prende in carico il messaggio, lo conserva finché non viene consegnato e registra bounce e segnalazioni di spam. Non
ci sono caselle di posta, inoltri o newsletter: l'e-mail dell'app serve per i messaggi che una singola persona riceve perché ha fatto
qualcosa nella tua app.

## Attivarla

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Oppure `figala mail enable` e `figala mail domains add example.com`; con MCP: `mail_setup`. Ogni servizio del progetto
riceve quindi le proprie credenziali SMTP tramite queste variabili:

| Variabile | Valore |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS dal primo byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | le credenziali del servizio |
| `SMTP_FROM` | `noreply@<your domain>` quando un dominio di invio è attivo; prima di allora, nel piano gratuito `<name>@apps.figala.app`, in un piano a pagamento il mittente di prova |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Fai riferimento a queste variabili in `figala.toml` come `${{mail.SMTP_URL}}`. Le credenziali funzionano solo dall'ambiente
di quello stesso servizio; un'app che si trova altrove non può usarle.

## Il tuo dominio di invio

Il mittente (`From` e l'envelope) deve appartenere a un dominio di invio del progetto o a un suo sottodominio. Aggiungi il dominio radice
(`example.com`); Figala fornisce tre record `CNAME` e un record `DMARC` se il dominio non ne ha uno:

| Tipo | Nome | Punta a |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nome sotto `dk.figala.app` (dall'output) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nome sotto `dk.figala.app` (dall'output) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (i bounce tornano qui) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, solo se non hai ancora un DMARC (renderlo più restrittivo spetta a te) |

La tua posta esistente (MX, SPF del provider delle tue caselle di posta) non cambia. `figala mail domains status example.com` (o
`mail_dns_status`) mostra ogni record con la risposta attuale del DNS.

Finché un dominio non è attivo:

- **Nel piano gratuito** non è disponibile un dominio di invio proprio (un dominio personalizzato richiede un piano a pagamento). L'app invia da
  `<name>@apps.figala.app`, dove `<name>` è l'indirizzo figala.app del progetto, a qualsiasi destinatario. Le risposte arrivano al
  proprietario del progetto, a meno che l'app non imposti un proprio `Reply-To`.
- **In un piano a pagamento** l'app può inviare messaggi di prova da `<project>@sandbox.figala.dev`, solo agli indirizzi verificati
  del team del progetto (50 al giorno per progetto).

## Limiti

- **Al mese**, in base al piano: gratuito 200 (al massimo 50 al giorno), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  messaggi; altri in pacchetti da 10,000 (non nel piano gratuito). All'80% ricevi un avviso; al 100% il server rifiuta i nuovi messaggi (`550 [mail.quota]`) fino al
  mese successivo o all'acquisto di un pacchetto.
- **Nei primi 14 giorni di un nuovo progetto**: al massimo 100 messaggi al giorno in un piano a pagamento (il piano gratuito resta a 50 al giorno).
- **Un destinatario per messaggio**, al massimo 10 MB.
- **L'invio massivo viene rifiutato.** Se lo stesso messaggio viene inviato a molti indirizzi diversi nell'arco di un'ora (20 per un nuovo
  progetto), l'invio si interrompe per il progetto: è così che si presenta un modulo di contatto compromesso.
- Un rifiuto temporaneo è `451`: riprova più tardi, come i client SMTP fanno da soli.

## Bounce, segnalazioni di spam e log

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Un hard bounce o una segnalazione di spam inserisce l'indirizzo nell'elenco di soppressione del progetto: i messaggi a quell'indirizzo vengono rifiutati con
`550`, così la tua reputazione di mittente resta pulita. Se l'indirizzo torna a funzionare, rimuovilo con
`figala mail suppressions remove <address>`. Con MCP: `mail_log`, `mail_suppressions`.

## SMTP in uscita verso altri provider

I server non consentono connessioni in uscita verso internet sulle porte 25, 465 e 587. Per inviare tramite un altro
provider (ad esempio un servizio di newsletter), usa la sua API HTTP.
