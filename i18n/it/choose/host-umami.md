---
description: Gestisci la tua istanza di Umami per la web analytics su server nell'UE: che cosa le serve, quanto costa rispetto a Umami Cloud e PikaPods, la configurazione che la distribuisce su Figala e come si comporta con il piano gratuito.
nav: Ospitare Umami
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Ospitare Umami su un server europeo

**Risposta breve.** Umami è uno strumento di web analytics senza cookie, con licenza MIT. Per averne una copia tua servono un container con circa
512 MB di memoria e un database PostgreSQL. Su Figala il template avvia entrambi su server in Germania in circa due minuti. Il
piano gratuito basta per provarlo e per un sito con pochi visitatori; per un sito su cui fai affidamento, scegli Pro, 12 € al mese, con cui Umami
non va mai in sospensione e ha un proprio dominio. Umami Cloud è la scelta giusta se non vuoi aggiornare Umami da te, e PikaPods costa
meno se ti occupi tu dei backup.

Questa pagina è scritta da Figala. Le informazioni su Umami provengono dalla sua documentazione e dal suo codice sorgente, i prezzi dalle
pagine dei fornitori stessi, consultate il 24 dicembre 2026 ed elencate in [Fonti](sources.md#host-umami).

## Che cosa serve a Umami

| Requisito | Perché |
|---|---|
| Un container con circa 512 MB di memoria | lo script di tracciamento, l'indirizzo di raccolta e la dashboard sono un unico programma |
| PostgreSQL 12.14 o successivo | Umami 3 supporta solo PostgreSQL |
| Un `APP_SECRET` fisso | firma gli accessi e serve a creare i numeri di sessione anonimi; senza, Umami non si avvia |
| `TWO_FACTOR_ENCRYPTION_KEY` | solo per l'accesso con un secondo fattore |
| Un indirizzo HTTPS pubblico | ogni pagina del tuo sito carica lo script da lì e lì invia le visite |

Non servono né un volume né un servizio e-mail.

## Quanto costa

Al mese, IVA esclusa, per un'istanza di Umami e il suo database:

| Dove | Prezzo | Che cosa sapere |
|---|---|---|
| **Figala** Free | 0 € | va in sospensione senza visitatori ([che cosa significa](#what-the-free-plan-does-with-it)); database da 500 MB, un backup giornaliero conservato 3 giorni |
| **Figala** Pro | 12 € | non va mai in sospensione, dominio tuo; Postgres può tornare a qualsiasi secondo degli ultimi 14 giorni |
| **Umami Cloud** Hobby | $0 | 1 sito web, 100,000 eventi al mese, dati conservati 6 mesi |
| **Umami Cloud** Pro | $20 | 20 siti web, 1 milione di eventi al mese, dati conservati 2 anni |
| **PikaPods** | da $2.75 | aggiornamenti inclusi; i backup notturni vanno in un'archiviazione S3 che fornisci tu |
| **Sliplane** server Starter | 9 € | un tuo container Postgres sullo stesso server, senza backup gestiti |

Umami Cloud e PikaPods offrono entrambi una regione UE e una regione USA. Un'istanza tua di Umami non ha limiti sul numero di siti web né sul tempo per cui
conserva i dati; il limite è la dimensione del database.

## Distribuirlo su Figala

Il template si trova su [figala.dev/templates/umami](https://figala.dev/templates/umami). Con la CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Oppure chiedilo al tuo agente:

<!-- prompt -->

> Distribuisci il template Umami su Figala con un database Postgres e dammi l'indirizzo.

<!-- /prompt -->

Ecco che cosa contiene il template, se preferisci tenerlo nel tuo repository:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

I due segreti vengono generati una sola volta e restano uguali a ogni deployment. Quando abbiamo misurato il template, Umami era online dopo
98 secondi, con le tabelle create.

Poi:

1. Apri l'indirizzo. **Finché non lo apri a tutti, può vederlo solo la tua organizzazione Figala:** una nuova istanza di Umami ha le
   credenziali universalmente note `admin` / `umami` e chiede una nuova password al primo accesso.
2. Rendi pubblico l'indirizzo nella pagina del progetto oppure con `figala protection off`. Solo dopo questo passaggio i visitatori del tuo sito possono caricare
   lo script.
3. In Umami, aggiungi il tuo sito web e copia il suo codice di tracciamento nell'elemento `<head>` delle tue pagine:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` è importante: la tua pagina non aspetta mai le statistiche.

## Come si comporta con il piano gratuito

Con il piano gratuito un'app va in sospensione dopo 15 minuti senza visitatori, e il suo database con lei. Per le statistiche questo significa:

- **La prima visita dopo un periodo di inattività riattiva Umami.** La richiesta dello script attende la risposta di Umami, fino a 60 secondi.
  La tua pagina non la aspetta, ma un visitatore che se ne va prima non viene conteggiato.
- **I motori di ricerca e i bot non lo riattivano.** Nemmeno Umami li conteggia.
- **Un sito che ha sempre visitatori tiene attivo Umami.** Tutte le app gratuite di un account condividono 750 ore di attività al mese, poco
  più di quelle che servono a una sola app per un mese intero.
- **Dopo 7 giorni senza alcun visitatore il progetto viene messo in pausa.** Lo riavvii dal pannello; i dati restano.
- 10 GB di traffico al mese.

Se una visita mancante è un problema, usa Pro.

## Privacy

Umami non imposta cookie nel browser. Su Figala viene eseguito a Norimberga, in Germania, e i backup giornalieri si trovano in un'archiviazione file nell'UE.
Ogni richiesta passa attraverso la rete di Cloudflare, un'azienda americana, come per ogni app su Figala;
la pagina [Fiducia](https://figala.dev/trust) elenca le aziende coinvolte. La documentazione stessa di Umami dice che la tua conformità al
GDPR dipende da come lo configuri e lo usi, e che la necessità di un avviso sui cookie dipende dal resto del tuo sito.

Umami legge l'indirizzo e il paese del visitatore dagli header aggiunti da Cloudflare, quindi non c'è nulla da configurare per le
statistiche per paese.

## Trasferire un'istanza di Umami esistente

Da un tuo server, se esegue Umami 2 o 3 su PostgreSQL:

1. Imposta il vecchio segreto sulla nuova istanza di Umami, `figala env set APP_SECRET`, così gli accessi restano validi e
   i visitatori già visti non vengono conteggiati come nuovi. Se la vecchia istanza non ha mai avuto un `APP_SECRET`, il valore è il vecchio `DATABASE_URL`.
2. Copia il database. `--clean --if-exists` sostituisce le tabelle vuote create dalla nuova istanza di Umami:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Riavvia Umami con `figala restart`. All'avvio aggiorna le tabelle di una versione precedente.
4. Cambia l'indirizzo dello script sul tuo sito. Con un dominio tuo su Pro, puoi mantenere il vecchio indirizzo e spostare solo il
   record DNS.

Umami 1 e MySQL richiedono un passaggio preliminare; la documentazione di Umami descrive entrambi i casi. Da Umami Cloud puoi scaricare ogni sito web
sotto forma di file CSV, ma la documentazione di Umami descrive un'importazione solo verso Umami Cloud, quindi sulla tua istanza di Umami il conteggio riparte da zero.

## Quando Figala non è il posto giusto

- **Vuoi che sia qualcun altro ad aggiornare Umami.** Umami Cloud e PikaPods lo fanno per te. Su Figala cambi la versione da te.
- **Cerchi il prezzo più basso e hai una tua archiviazione per i backup.** PikaPods costa meno.
- **Nessuna azienda americana può essere coinvolta.** Su Figala il traffico passa attraverso Cloudflare.

## Domande

### Perché alcuni visitatori non compaiono?

Gli ad blocker bloccano `script.js` e `/api/send` su molti indirizzi. Umami può usare altri nomi: imposta `TRACKER_SCRIPT_NAME` e
`COLLECT_API_ENDPOINT`, esegui il deploy e modifica il codice di tracciamento. Aiuta anche un indirizzo sotto un dominio tuo.

### Come aggiorno Umami?

Cambia la versione in `image` ed esegui il deploy. Umami aggiorna le proprie tabelle all'avvio. Leggi prima le note della nuova versione; se
qualcosa va storto, ripristina il database al minuto precedente l'aggiornamento e torna alla versione precedente.

### Un assistente AI può leggere le mie statistiche?

Umami ha un server MCP ufficiale, in sola lettura, per client come Claude, ChatGPT e Cursor.

### Il database cresce senza fine?

Sì, Umami conserva tutto finché non lo elimini. `figala db shell` apre il database se vuoi eliminare i vecchi eventi.
