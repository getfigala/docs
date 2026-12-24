---
description: Tredici piattaforme di hosting di app che funzionano in Europa, confrontate per azienda che le gestisce, proprietario dei server, backup di Postgres, job in background e prezzo d'ingresso con un database.
nav: Hosting di app in Europa
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Piattaforme europee di hosting di app a confronto

**Risposta breve.** Per un'app con un database che deve restare nell'UE, valuta Scalingo e Clever Cloud (Francia), Sliplane
e Nodion (Germania), Upsun e Scaleway (Francia), Zerops (Repubblica Ceca) e Figala (un'azienda britannica con server in
Germania). Se i server non devono appartenere a un'azienda americana, verifica prima Scalingo, Clever Cloud a Parigi, Sliplane e
Hostim.dev, e chiedi loro l'elenco completo dei sub-responsabili del trattamento. La piattaforma condivisa di Northflank funziona su Google Cloud e
Azure, e Figala usa Cloudflare, un'azienda americana, all'edge della rete.

Questa pagina è scritta da Figala. Le informazioni sugli altri provengono dalle loro pagine, lette il 23 dicembre 2026 ed elencate
in [Fonti](sources.md#european-app-hosting). "Non documentato" significa che non abbiamo trovato alcuna dichiarazione, non significa "no".

## Chi la gestisce, e sui server di chi

| Piattaforma | Azienda | Dove si trovano la tua app e il database | Di chi sono i server | Accordo sul trattamento dei dati |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Regno Unito | Norimberga, Germania | netcup (Germania); Cloudflare (USA) all'edge della rete e per l'archiviazione di file e backup nella sua giurisdizione UE | [pubblico](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, Francia | Francia | 3DS Outscale (Francia) | pubblico |
| **Clever Cloud** | Clever Cloud SAS, Francia | Parigi e altre regioni, anche fuori dall'Europa | propri a Parigi; altrove OVHcloud, Scaleway, Ionos e altri | pubblico |
| **Sliplane** | Sliplane GmbH, Germania | Germania, Finlandia, anche USA e Singapore | Hetzner in Europa | pubblico |
| **Nodion** | Nodion GmbH, Germania | Francoforte, anche USA e Singapore | Leaseweb | nella dashboard |
| **Hostim.dev** | HOSTIM.DEV UG, Germania | Falkenstein, Germania | Hetzner | pubblico |
| **Pethost** | un imprenditore individuale registrato in Polonia | nell'UE, il luogo non è indicato | indicato su richiesta | non documentato |
| **Scaleway** (Serverless Containers) | Scaleway SAS, Francia | Parigi, Amsterdam, Varsavia, Milano | propri | pubblico |
| **Upsun** | Platform.sh SAS, Francia | scelto per ogni progetto | AWS, Google Cloud, Azure, IBM Cloud o OVHcloud | pubblico |
| **Northflank** | Northflank Ltd, Regno Unito | diverse regioni europee | Google Cloud; Azure per il piano gratuito; è possibile usare il tuo account cloud | non documentato |
| **Zerops** | Zerops s.r.o., Repubblica Ceca | Praga, anche USA | vshosting a Praga | pubblico |
| **Ploi Cloud** | Ploi Cloud B.V., Paesi Bassi | Amsterdam, Francoforte, Londra, anche USA | UpCloud (Finlandia) | non verificato |
| **Deploio** | Nine Internet Solutions AG, Svizzera | Svizzera | propri | non verificato |

## Database, job, e-mail e prezzo

Il prezzo si riferisce a un'app che non va mai in sospensione, con una memoria da 512 MB a 1 GB, e al più piccolo Postgres gestito che non sia un database di prova
gratuito, al mese, IVA esclusa. Tranne che per Figala, Pethost e le righe con un prezzo unico, è una nostra somma dei prezzi di listino.

| Piattaforma | Backup di Postgres | Worker e cron | E-mail dall'app | App e Postgres |
|---|---|---|---|---|
| **Figala** Pro | a qualsiasi secondo degli ultimi 14 giorni, inclusi | sì, entrambi | 2,500 al mese incluse | 12 €, con un dominio personalizzato |
| **Scalingo** | giornalieri, e a un momento preciso (7 giorni con Starter), inclusi | sì; i container dello scheduler vengono fatturati | non incluse | 21.60 € |
| **Clever Cloud** | giornalieri, conservati per 7 giorni; a un momento preciso tramite l'assistenza | sì; nessun worker nelle app Docker | componente aggiuntivo a pagamento (MailPace) | circa 10.90 € |
| **Sliplane** | a un momento preciso, 7 giorni, inclusi | worker come servizi; cron non documentato | non documentato | 28 € |
| **Nodion** | da attivare, 20% del prezzo del database per 7 giorni | sì, entrambi | relay proprio, 0.00025 € a messaggio | 5 €, a consumo; 5.60 € con backup di 7 giorni |
| **Hostim.dev** | giornalieri, conservati per 7 giorni; nessun ripristino a un momento preciso | sì | non incluse | 3.50 € |
| **Pethost** | ogni notte, conservati per 14 giorni | qualsiasi cosa in Docker; cron della piattaforma non documentato | non incluse | 9.99 € per una macchina condivisa da app e database |
| **Scaleway** | giornalieri, conservati per 7 giorni | trigger cron | prodotto separato, 300 al mese gratuite | circa 26.60 € più l'archiviazione |
| **Upsun** | giornalieri, conservati per 2 giorni per impostazione predefinita | sì, entrambi | incluse, tramite SendGrid | da 9 € a progetto più le risorse |
| **Northflank** | pianificazioni orarie, giornaliere o settimanali | sì, entrambi | non documentato | circa $25 |
| **Zerops** | giornalieri, settimanali e mensili | cron incluso | solo porta 587 | a consumo; $3.60 per 1 GB di memoria e una CPU condivisa |
| **Ploi Cloud** | automatici, conservazione non documentata | un worker è un'app separata a pagamento | non verificato | 30.66 € |
| **Deploio** | giornalieri | sì, entrambi | non verificato | 23 CHF |

I prezzi d'ingresso nascondono delle differenze. Sliplane ti permette anche di eseguire un tuo container Postgres sul server che paghi, senza
costi aggiuntivi e senza backup gestiti. Hostim.dev e Nodion sono i più economici per una sola app piccola; Pethost per molte app piccole.

## Che cosa può significare "nell'UE"

Ci sono tre domande distinte, e una piattaforma può rispondere a ciascuna in modo diverso:

1. **Dove sono archiviati i dati?** La regione dell'app, del database e dei backup. Tutte le piattaforme qui sopra hanno una località in
   Europa; con alcune devi sceglierla quando crei il progetto.
2. **Quale azienda li tratta?** Un'azienda fuori dall'UE ha bisogno di una base giuridica per il trasferimento. L'UE ha decisioni di
   adeguatezza per il Regno Unito e la Svizzera.
3. **Chi possiede l'infrastruttura sottostante?** Un proprietario americano può ricevere un ordine da un'autorità americana anche se il
   server è a Francoforte. Se questo sia importante lo decidi tu, o il tuo cliente.

Per la tua documentazione GDPR ti servono l'accordo sul trattamento dei dati e l'elenco dei sub-responsabili del trattamento. Quelli di Figala sono pubblici:
[accordo](https://figala.dev/legal/dpa), [sub-responsabili del trattamento](https://figala.dev/legal/subprocessors).

## Quando scegliere quale

- **Nessuna azienda americana nel percorso dei tuoi dati:** chiedi a Scalingo, oppure a Clever Cloud per la sua regione di Parigi. Figala non è adatta:
  Cloudflare si trova davanti alle app e archivia i backup.
- **Un ambiente certificato per il settore pubblico francese:** Scalingo ha una regione SecNumCloud su richiesta.
- **Il prezzo più basso per una sola app piccola:** Hostim.dev o Nodion.
- **Molti progetti piccoli a un prezzo unico:** Pethost, un server Sliplane, oppure i piani Studio e Agency di Figala.
- **Un prezzo fisso che comprende database, ripristino, e-mail e dominio, con la gestione affidata al tuo agente IA:** Figala.
- **Più regioni, o una regione fuori dall'Europa:** Clever Cloud, Northflank o Upsun.

## Domande

### Figala è un'azienda dell'UE?

No. Figala Tech Ltd è registrata nel Regno Unito. Le app, i database e le build si trovano a Norimberga, in Germania, e i
backup sono archiviati nell'UE.

### Quale ha un piano gratuito?

Figala ne ha uno senza limite di tempo e senza carta; l'app va in sospensione quando nessuno la visita. Northflank ha una sandbox gratuita
che richiede una carta. Scalingo ha una prova di 30 giorni, Upsun di 15 giorni, Hostim.dev e Ploi Cloud di 5 giorni.

### Come faccio a passare da Heroku, Render, Railway o Vercel?

[Migrare da un'altra piattaforma](../migrate.md) descrive i passaggi, e il [convertitore Docker Compose](../docker-compose.md)
scrive la configurazione a partire dal tuo file.
