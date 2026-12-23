---
description: Hosting di app con un prezzo mensile fisso invece della fatturazione a consumo: che cosa è compreso nel prezzo, che cosa succede oltre il limite e quali prezzi "fissi" hanno comunque un costo per il traffico.
nav: Hosting di app a prezzo fisso
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# Hosting di app con un prezzo mensile fisso

**Risposta breve.** Figala, Pethost, Sliplane e Hostim.dev vendono hosting di app a un prezzo che non cresce con il traffico. Render
e DigitalOcean App Platform hanno prezzi fissi per istanza con un costo per il traffico oltre una quota inclusa, quindi la loro fattura può crescere.
Railway, Vercel, Fly.io, Northflank e Upsun fatturano ciò che usi. Con un prezzo fisso la domanda da porsi è: che cosa succede quando
si raggiunge il limite?

Questa pagina è scritta da Figala. I dati sugli altri provengono dalle loro pagine, lette il 23 dicembre 2026 ed elencate
in [Fonti](sources.md#fixed-price-app-hosting). I prezzi sono mensili, IVA esclusa.

## Prezzi che non crescono

| Piattaforma | Prezzo | Che cosa ottieni | Database | Al raggiungimento del limite |
|---|---|---|---|---|
| **Figala** Pro | 12 € a progetto | fino a 3 servizi in 1 GB di memoria e 2 vCPU, un dominio personalizzato, 2,500 e-mail, 25 GB di file, 500 GB di traffico | Postgres, MariaDB o Valkey inclusi, Postgres con ripristino a qualsiasi secondo nell'arco di 14 giorni | l'app rallenta o si riavvia; ricevi un avviso all'80%; nessun costo per il superamento |
| **Figala** Studio | 39 € | lo stesso per più progetti da un unico pool, 4 con un dominio personalizzato | incluso | lo stesso |
| **Pethost** Starter | 9.99 € | una macchina con 2 vCPU, 3 GB di memoria e 30 GB di disco, per qualsiasi numero di progetti che ci stiano | sulla stessa macchina | oltre una media giornaliera di 100 Mbit/s la macchina viene rallentata a 100 Mbit/s; nessun addebito extra |
| **Sliplane** server Starter | 9 € | 1 vCPU, 1 GB di memoria, 20 GB di disco, qualsiasi numero di servizi | un tuo container; Postgres gestito da 19 € | nessun tetto rigido al traffico; meno di 1 TB è "senz'altro accettabile", un eccesso prolungato viene discusso con te |
| **Hostim.dev** | da 2.50 € ad app | 1 vCPU, 1 GB di memoria | Postgres con 256 MB a 0 €, 1 GB a 1 € | il traffico non viene misurato; i termini consentono la sospensione per uso eccessivo, senza indicare un numero |
| **Coolify Cloud** | $5 per due server | il pannello di controllo; i server li porti tu | sul tuo server | le regole del tuo server |

## Prezzo fisso, con un costo oltre una quota inclusa

| Piattaforma | Prezzo | Traffico incluso | Oltre la quota |
|---|---|---|---|
| **Render** | $7 per un'app con 512 MB; Postgres da $6 | 5 GB su Hobby, 25 GB su Pro | $0.15 al GB |
| **DigitalOcean App Platform** | $5 per un'app con 512 MiB; un database di sviluppo a $7, uno gestito da $15 | 50 GiB | $0.02 al GiB |
| **Dokploy Cloud** Hobby | $19.99 con un server | 2 TB | $0.03 al GB |

**Heroku** si colloca tra i due gruppi: un dyno Basic costa $7 e un Postgres Essential-0 $5, e il traffico ha un limite flessibile di 2 TB
ad app; non abbiamo trovato alcun costo per GB. **Hostinger** offre app web da $3.99 al mese se paghi 48 mesi in anticipo, con rinnovo a
$16.99; il database è MySQL.

## Le tre domande

1. **La fattura può crescere da sola?** Traffico, minuti di build, archiviazione ed e-mail sono le voci abituali. Su Figala nessuna di
   queste può farla crescere: un piano più grande o un componente aggiuntivo è sempre una tua decisione, nel checkout.
2. **Che cosa fa l'app quando raggiunge il limite?** Può rallentare, riavviarsi, rispondere con errori o essere sospesa. È meglio
   conoscere ognuno di questi comportamenti prima della giornata di traffico intenso.
3. **Che cosa è escluso dal prezzo?** Aggiungi il database, i suoi backup, un secondo servizio, le e-mail e il dominio personalizzato, e
   confronta quella somma. [Quanto costa l'hosting di un piccolo SaaS](small-saas-hosting-cost.md) lo fa per un carico di lavoro.

## Prezzo fisso e agenti AI

Un agente che lavora sulla tua app esegue deploy spesso e può avviare servizi di propria iniziativa. Con la fatturazione a consumo ogni passaggio costa
qualcosa, e lo vedi più tardi. Con un prezzo fisso l'agente può raggiungere un limite, non una fattura più alta. Su Figala nessuno strumento
dell'agente può pagare o cambiare il piano: ti dà il link al checkout, e decidi tu.

## Quando la fatturazione a consumo è migliore

- **La tua app è in esecuzione pochi minuti al giorno:** paghi i minuti. Il piano gratuito di Figala è un'altra risposta: l'app va in sospensione quando nessuno
  la visita, e non costa nulla.
- **Il tuo carico ha picchi elevati:** le piattaforme a consumo aggiungono macchine da sole. Con un piano fisso acquisti la memoria per il
  picco.
- **Ti serve più di una regione.** Figala ne ha una.

## Domande

### Figala limita la velocità del traffico?

No. Con un piano a pagamento il traffico mensile è un valore indicativo: ricevi un avviso all'80% e, se lo superi in modo permanente, ti contattiamo e
ti proponiamo un piano adatto. Non ci sono costi extra né rallentamenti automatici. Con il piano gratuito è un limite rigido di 10 GB: oltre
questa soglia l'app mostra una pagina di avviso fino alla fine del mese.

### Il prezzo è per app o per account?

Con Free, Pro e Business è per progetto: web, worker, cron job, database, file ed e-mail insieme. Studio e Agency hanno
un prezzo unico per l'intera organizzazione.

### L'IVA è inclusa?

No. Tutti i prezzi in questa pagina sono netti. Su Figala un'azienda nell'UE con una partita IVA valida paga il prezzo netto; per un
privato il checkout mostra il totale con IVA prima dell'ordine.
