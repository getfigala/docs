---
description: E-mail transazionali dalla tua app su Figala: attivazione, variabili SMTP, il tuo dominio di invio con tre CNAME e DMARC, limiti mensili, messaggi respinti e log.
nav: E-mail dell'app
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# E-mail dell'app

La tua app può inviare e-mail transazionali (conferme di registrazione, reimpostazioni della password, ricevute, notifiche) dal tuo
dominio tramite SMTP. Figala prende in carico il messaggio, lo conserva finché non viene consegnato e registra i messaggi respinti e le segnalazioni di spam. Non
ci sono caselle di posta, inoltri o newsletter: l'e-mail dell'app serve per i messaggi che una singola persona riceve perché ha fatto
qualcosa nella tua app.

## Attivazione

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
| `SMTP_FROM` | `noreply@<your domain>` quando un dominio di invio è attivo; prima di allora l'indirizzo condiviso, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

In `figala.toml` puoi farvi riferimento con `${{mail.SMTP_URL}}`. Le credenziali funzionano solo dall'ambiente di quello specifico
servizio; un'app che si trova altrove non può usarle.

## Il tuo dominio di invio

Il mittente (`From` e l'envelope) deve appartenere a un dominio di invio del progetto o a un suo sottodominio. Aggiungi il dominio radice
(`example.com`); Figala fornisce tre record `CNAME` e un record `DMARC` se il dominio non ne ha uno:

| Tipo | Nome | Punta a |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nome sotto `dk.figala.app` (dall'output) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nome sotto `dk.figala.app` (dall'output) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (i messaggi respinti tornano qui) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, solo se non hai ancora un DMARC (renderlo più restrittivo spetta a te) |

L'output indica il tuo provider DNS, contiene il link alla sua pagina DNS e riporta i nomi dei record nel formato richiesto da quella pagina
(maggiori dettagli in [Domini personalizzati](domains.md)). Su Cloudflare, lascia questi record `CNAME` su DNS only (nuvola grigia).

La tua posta esistente (MX, SPF del provider della tua casella) non cambia. `figala mail domains status example.com` (oppure
`mail_dns_status`) mostra ogni record con la risposta attuale del DNS.

## Prima che il tuo dominio sia attivo

L'app invia dall'indirizzo condiviso `<name>@apps.figala.app`, dove `<name>` è l'indirizzo figala.app del progetto, a qualsiasi
destinatario. Le risposte arrivano al proprietario del progetto, a meno che l'app non imposti un proprio `Reply-To`. Le regole di questo indirizzo sono le stesse
su ogni piano:

- al massimo **50 messaggi al giorno e 200 al mese** per progetto;
- una segnalazione di spam o tre messaggi respinti in 30 giorni lo chiudono per il progetto, perché tutte le app che usano l'indirizzo ne condividono
  la reputazione. Su un piano a pagamento il tuo dominio continua a inviare; sul piano gratuito l'invio si interrompe finché non abbiamo esaminato il caso.

Sul piano gratuito questo è l'unico mittente: per un tuo dominio di invio serve un piano a pagamento. Su un piano a pagamento, quando il tuo dominio è
attivo, **esegui di nuovo il deploy**: il deployment inserisce il nuovo indirizzo in `SMTP_FROM`. Fino ad allora l'app in esecuzione può continuare a inviare
dall'indirizzo condiviso.

## Limiti

- **Al mese**, in base al piano: gratuito 200 (al massimo 50 al giorno), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  messaggi; quantità maggiori in pacchetti da 10,000 (non sul piano gratuito). All'80% ricevi un avviso; al 100% il server rifiuta i nuovi messaggi (`550 [mail.quota]`) fino al mese
  successivo o all'acquisto di un pacchetto. Di questi, al massimo 200 dall'indirizzo condiviso.
- **Nei primi 14 giorni di un nuovo progetto**: al massimo 100 messaggi al giorno su un piano a pagamento (il piano gratuito resta a 50 al giorno). Dopo
  non c'è alcun limite giornaliero: conta quello mensile, e in un'ora ne viene inviato al massimo un quarto (`451` oltre questa soglia).
- **Un destinatario per messaggio**, al massimo 10 MB.
- **L'invio massivo viene rifiutato.** Se lo stesso messaggio è diretto a molti indirizzi diversi nell'arco di un'ora (20 per un nuovo
  progetto), l'invio si interrompe per il progetto: è così che si presenta un modulo di contatto compromesso.
- Un rifiuto temporaneo è `451`: riprova più tardi, come i client SMTP fanno da soli.

## Messaggi respinti, segnalazioni di spam e log

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Un messaggio respinto in modo definitivo (hard bounce) o una segnalazione di spam inserisce l'indirizzo nell'elenco di soppressione del progetto: i messaggi a quell'indirizzo vengono rifiutati con
`550`, così la tua reputazione di mittente resta buona. Se l'indirizzo torna a funzionare, rimuovilo con
`figala mail suppressions remove <address>`. Con MCP: `mail_log`, `mail_suppressions`.

## SMTP in uscita verso altri provider

I server non consentono connessioni in uscita verso internet sulle porte 25, 465 e 587. Per inviare tramite un altro
provider (ad esempio un servizio di newsletter), usa la sua API HTTP.
