---
description: Quali piattaforme di hosting per app possono inviare le e-mail della tua app (link di accesso, ricevute), quanto costa e quali bloccano le porte SMTP 25, 465 e 587.
nav: Hosting che invia e-mail
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: 13ae849d9fe97449
translation: machine
---
# Hosting per app che può inviare e-mail

**Risposta breve.** La maggior parte delle piattaforme per app non invia e-mail e diverse bloccano le porte SMTP, quindi la tua app ha bisogno di un secondo provider con
un'API HTTP. L'e-mail dell'app fa parte del piano su Figala e Upsun. Nodion e Scaleway hanno un servizio proprio con un prezzo per
messaggio, Cloudflare include 3,000 messaggi in Workers Paid, Heroku e Clever Cloud la offrono come componente aggiuntivo.

Questa pagina è scritta da Figala. I dati sulle altre piattaforme provengono dalle loro pagine, lette il 23 dicembre 2026 ed elencate
in [Fonti](sources.md#hosting-that-sends-email). Riguarda le e-mail **transazionali**: un link di accesso, una ricevuta, una notifica. Le newsletter richiedono un
servizio per newsletter su ogni piattaforma.

## L'e-mail è inclusa nel piano?

| Piattaforma | E-mail dell'app | Prezzo |
|---|---|---|
| **Figala** | in ogni piano, tramite SMTP, dal tuo dominio in quelli a pagamento | 200 messaggi al mese con Free, 2,500 con Pro, 5,000 con Business |
| **Upsun** | nel piano, un relay tramite SendGrid; nessuna garanzia di consegna | incluso |
| **Nodion** | un proprio relay SMTP | 0.00025 € per messaggio consegnato |
| **Scaleway** | un servizio proprio, un prodotto separato | 300 messaggi gratuiti, poi 0.25 € ogni 1,000 |
| **Cloudflare** | un servizio proprio con Workers Paid, tramite API o SMTP | 3,000 al mese inclusi, poi $0.35 ogni 1,000 |
| **Clever Cloud** | un componente aggiuntivo (MailPace) | in base alla dimensione del componente aggiuntivo |
| **Heroku** | componenti aggiuntivi di altre aziende | stabilito da ciascuna azienda |
| **Scalingo**, **Hostim.dev** | no, lo dichiarano esplicitamente | |
| **Pethost** | non inclusa; indica le porte che funzionano con un altro provider | |

Per Render, Railway, Vercel, Fly.io, Sliplane, Northflank e Zerops non abbiamo trovato un servizio e-mail proprio nella loro
documentazione.

## Quali piattaforme bloccano SMTP

Se il tuo framework invia tramite SMTP, controlla prima questo: l'app funziona sul tuo computer, mentre sul server la connessione va in
timeout.

| Piattaforma | Porta 25 | Porta 465 | Porta 587 |
|---|---|---|---|
| **Figala** | chiusa | chiusa verso gli altri, aperta verso il proprio `smtp.figala.app` | chiusa |
| **DigitalOcean App Platform** | chiusa | chiusa | chiusa |
| **Pethost** | chiusa | chiusa | chiusa; 2525 e 2587 funzionano |
| **Railway** con Free, Trial e Hobby | chiusa | chiusa | chiusa; aperta a partire da Pro |
| **Render** sui servizi web gratuiti | chiusa | chiusa | chiusa; su quelli a pagamento è chiusa solo la 25 |
| **Scaleway** Serverless Containers | chiusa | chiusa | non presente nell'elenco delle porte chiuse |
| **Zerops** | chiusa | chiusa | aperta |
| **Vercel**, **Upsun** | chiusa | aperta | aperta |
| **Scalingo**, **Koyeb** | chiusa | non documentata | la porta consigliata |
| **Heroku** | chiusa sul Common Runtime | non documentata | non documentata |

Per Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev e Fly.io non abbiamo trovato un elenco delle porte chiuse.

Le piattaforme chiudono queste porte perché una sola app compromessa che invia spam rovina l'indirizzo di tutti quelli che si trovano sullo stesso server.

## Inviare e-mail dalla tua app su Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Dopo il deployment successivo ogni servizio dispone di `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` e
`SMTP_FROM`. Qualsiasi libreria che supporta SMTP funziona con queste variabili:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Per il tuo dominio aggiungi tre record `CNAME`; Figala firma i messaggi con DKIM e gestisce i messaggi respinti. La tua casella di posta presso Google
o Microsoft non cambia. Finché il dominio non è attivo, il piano gratuito invia da un indirizzo sotto `apps.figala.app` e un piano a
pagamento invia messaggi di prova al tuo team. Tutto il resto si trova in [E-mail dell'app](../email.md).

Può farlo anche il tuo agente:

<!-- prompt -->

> Attiva l'e-mail per questa app su Figala, invia il messaggio di reimpostazione della password da example.com e dimmi quali record DNS aggiungere.

<!-- /prompt -->

## Quando è meglio un provider e-mail separato

- **Più di circa 15,000 messaggi al mese,** oppure un indirizzo IP dedicato.
- **Newsletter e marketing.** Figala rifiuta gli invii massivi: se un messaggio è destinato a molti indirizzi, l'invio si interrompe.
- **Ricezione di e-mail.** Figala non riceve messaggi per la tua app.
- **Le altre tue app inviano già tramite lo stesso provider.** Usa la sua API HTTP su Figala; passa dalla porta 443, che è
  aperta.

## Domande

### Ho bisogno di SPF, DKIM e DMARC?

Sì, su ogni piattaforma. Senza, il messaggio finisce nella cartella dello spam. Su Figala i tre record `CNAME` contengono SPF e
DKIM, e ti mostriamo un record DMARC se il tuo dominio non ne ha uno.

### Cosa succede oltre il limite mensile?

Su Figala ricevi un avviso all'80%. Al 100% il server rifiuta i nuovi messaggi con un errore chiaro fino al mese successivo o finché non acquisti un
pacchetto da 10,000. Non c'è alcun addebito automatico.

### Posso vedere se un messaggio è arrivato?

`figala mail log --recipient anna@example.org` mostra che cosa è successo a ogni messaggio. Un indirizzo che ha respinto un messaggio viene inserito in un
elenco di soppressione, così il tuo dominio mantiene la sua reputazione.
