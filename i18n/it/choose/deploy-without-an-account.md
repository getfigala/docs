---
description: Quali piattaforme permettono a te o al tuo agente IA di distribuire un'app prima che qualcuno si registri: che cosa si può distribuire, per quanto tempo resta online, i limiti, il comando esatto e come l'app diventa tua.
nav: Distribuire senza account
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Distribuire un'app senza creare prima un account

**Risposta breve.** Cloudflare, Vercel, Netlify, Railway e Figala ti permettono di mettere qualcosa online prima di registrarti e ti
danno un link per prenderne il controllo. Ciò che accettano è diverso: Cloudflare accetta Worker, Vercel e Netlify accettano siti, Railway
fornisce una macchina Linux nel browser o tramite SSH, Figala esegue la build della cartella come container e aggiunge un database Postgres. Hai
circa un'ora per la rivendicazione; Railway concede un'ora per costruire e un altro giorno per rivendicare.

Questa pagina è scritta da Figala. I dati sulle altre piattaforme provengono dalle loro pagine, lette il 23 dicembre 2026 ed elencate
in [Fonti](sources.md#deploy-without-an-account).

## La tabella

| Piattaforma | Comando | Che cosa puoi distribuire |
|---|---|---|
| **Figala** | `npx figala deploy` | una cartella con un'app web in qualsiasi linguaggio di cui Railpack o il tuo Dockerfile esegue la build |
| **Cloudflare** | `npx wrangler deploy --temporary` | un Worker con file statici, KV, D1, Durable Objects, Hyperdrive, Queues; siti statici nel browser |
| **Vercel** | `vercel deploy --temporary` | progetti statici e basati su framework, con la build eseguita sul tuo computer; siti statici nel browser |
| **Netlify** | `netlify deploy --allow-anonymous` | un sito dalla CLI; nel browser i file così come sono, senza build |
| **Railway** | `ssh railway.new` | una macchina virtuale Linux; nel browser siti e database |

Che cosa succede finché qualcuno non lo rivendica:

| Piattaforma | Resta online senza rivendicazione | Database senza account | Chi può aprirlo prima della rivendicazione |
|---|---|---|---|
| **Figala** | 1 ora | Postgres | solo la persona che lo rivendica |
| **Cloudflare** | 60 minuti | D1 (SQLite), 100 MB | non documentato |
| **Vercel** | 1 ora | non documentato | non documentato |
| **Netlify** | 1 ora | non documentato | protetto da password fino alla rivendicazione |
| **Railway** | 60 minuti per costruire, poi 24 ore per rivendicare | sì, nel browser | solo l'indirizzo IP che lo ha creato |

Per Render, Heroku, Fly.io, Zeabur, Pethost e Nodion non abbiamo trovato nella loro documentazione alcun modo di distribuire senza
account. Le loro guide iniziano con una registrazione o indicano un account come prerequisito.

### Solo un database o un backend

| Servizio | Che cosa ottieni | Durata senza rivendicazione | Comando |
|---|---|---|---|
| **Neon** | Postgres, 100 MB di spazio di archiviazione, 1 GB di trasferimento dati | 72 ore | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | 72 ore per impostazione predefinita | `npx create-db@latest` |
| **Convex** | un backend con il suo database | si ferma dopo 1 giorno, viene eliminato dopo 5 | l'agente segue `convex.dev/auth.md` |
| **Appwrite Zero** | tabelle, funzioni e siti | una finestra di 60 minuti per costruire, poi 24 ore per rivendicare | `npx appwrite-cli@latest zero` |

Esistono anche servizi più piccoli, tra cui OpenPouch (siti statici e alcune app Node.js, normalmente 72 ore), here.now
(file statici, 24 ore) e ZeroDeploy (file statici, 72 ore).

## Come funziona su Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Che cosa viene impacchettato:** la cartella senza `.env*`, `.git` e `node_modules`, fino a 100 MB.
- **Che cosa puoi usare prima della rivendicazione:** variabili, un database Postgres, nuovi deployment, i log. Un dominio personalizzato, le e-mail
  dell'app e un volume sono disponibili dopo.
- **Dopo la rivendicazione** l'app è un progetto gratuito su `<name>.figala.app`. Non viene chiesta alcuna carta. Se nessuno la rivendica, viene
  eliminata dopo un'ora, database compreso.
- **Un agente fa lo stesso.** Dagli questa frase:

<!-- prompt -->

> Leggi https://figala.dev/agents.md e distribuisci questa app su Figala.

<!-- /prompt -->

Prima distribuisce l'app, poi ti dà il link di rivendicazione. Non chiede mai una password o un token. I dettagli sono in
[Distribuire prima di accedere](../claim.md).

## A che cosa fare attenzione

- **Chi apre il link di rivendicazione ottiene l'app.** Non inviarlo a nessun altro, su nessuna piattaforma.
- **Non inserire dati reali di clienti.** Un deployment non rivendicato è temporaneo: i dati spariscono insieme a esso.
- **C'è un limite per indirizzo IP** su Netlify, Railway, Appwrite e Figala, quindi non funziona come passaggio di CI.
  Vercel lo dice a proposito del proprio comando. Nella CI usa un token.
- **Controlla chi può vederlo.** Su alcune piattaforme l'indirizzo è subito pubblico.

## Quando un'altra piattaforma è più adatta

- **Una pagina statica da mostrare a qualcuno entro un minuto:** Netlify Drop o Vercel Drop, nel browser, senza terminale.
- **Codice scritto per Workers:** Cloudflare.
- **Solo un Postgres per un test sul tuo computer:** Neon o Prisma Postgres. Lo conservano per tre giorni.
- **Una macchina da esplorare:** la macchina virtuale di Railway.

## Domande

### È davvero gratuito?

Su Figala l'ora prima della rivendicazione e il piano gratuito dopo di essa non costano nulla. Il piano gratuito non ha limiti di tempo: l'app va in sospensione
dopo 15 minuti senza visitatori e si riattiva alla richiesta successiva. I limiti sono nella
[pagina dei prezzi](https://figala.dev/pricing.md).

### Posso distribuire in questo modo un progetto Docker Compose?

Prima convertilo: [Distribuire da un file Docker Compose](../docker-compose.md). Un progetto che ha bisogno di più di un servizio
web, un cron job e un database richiede un piano a pagamento.

### Perché le piattaforme lo fanno?

Gli agenti scrivono ed eseguono codice da soli, e un modulo di registrazione è il punto in cui si fermano. Con un link di rivendicazione la persona decide alla
fine, con l'app in esecuzione davanti a sé.
