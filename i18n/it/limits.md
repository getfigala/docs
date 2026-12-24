---
description: Tutti i limiti di Figala in un unico posto, con onestà: l'edge, la sandbox, le build, la memoria, i database, i log, le e-mail, i nomi e ciò che Figala non fa.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Limiti

Cosa Figala non può fare e i numeri entro cui la tua app deve stare. I limiti che crescono con il piano sono nella
[pagina dei prezzi](https://figala.dev/pricing.md); questa pagina elenca quelli che valgono ovunque e cosa fare per ciascuno.

## Richieste (l'edge)

Ogni richiesta passa per l'edge di Cloudflare e per un Cloudflare Tunnel verso i server a Norimberga.

| Cosa | Limite | Cosa fare |
|---|---|---|
| Corpo della richiesta | 100 MB | Carica i file di grandi dimensioni direttamente nell'[archiviazione file](storage.md#large-uploads) con un URL prefirmato. |
| Tempo fino al primo byte della risposta | 125 secondi | Invia la risposta in streaming, oppure sposta il lavoro in un [job](cli.md#figala-job) o in un worker ed esegui il polling. |
| SSE e WebSocket | restano aperti, ma invia un heartbeat almeno ogni 30 secondi | Una connessione inattiva viene chiusa dall'edge. |
| Cookie sotto `figala.app` | non isolati tra le app | `figala.app` non è ancora nella Public Suffix List: non impostare mai un cookie su `figala.app` stesso e usa un tuo dominio per un'app con accesso o pagamenti. |
| L'indirizzo del visitatore | `CF-Connecting-IP` | La prima voce di `X-Forwarded-For` è scritta dal visitatore e può essere falsificata. |

## La sandbox

Le app e le build girano sotto gVisor, una sandbox tra il tuo codice e il kernel del server.

- **Niente ICMP raw**: `ping` non funziona da un'app (un controllo di uptime via HTTP sì).
- **Niente Docker dentro l'app**, niente container privilegiati, niente moduli del kernel.
- **Le connessioni in uscita sono solo IPv4** e le porte 25, 465 e 587 sono chiuse verso internet: invia la posta tramite
  l'[e-mail dell'app](email.md) o l'API HTTP di un provider.
- **La memoria è un limite rigido.** Se lo supera, l'app viene riavviata (`deploy.oom`); la fattura non aumenta mai.
- **Le immagini compilate per musl (Alpine) sono più lente** sotto gVisor rispetto a quelle glibc (Debian, Ubuntu): preferisci un'immagine di base glibc.

## Build

| Cosa | Limite |
|---|---|
| Macchina | 2 vCPU e 2 GiB di memoria per build; una build che ne richiede di più fallisce con `build.oom` |
| Tempo | 15 minuti (`build.timeout`) |
| Caricamento (`figala deploy`) | 100 MB compresso, 1 GB decompresso, 100,000 file |
| Un caricamento attende | 24 ore la sua build |
| Minuti di build e build simultanee | in base al piano |

La cache delle dipendenze rende più veloce la build successiva; la prima build di un progetto parte a freddo.

## Servizi

- **La memoria** è condivisa tra i servizi di un progetto, calcolata come dimensione × istanze, entro il piano (gratuito 512 MB, Pro
  1 GB, Business 4 GB, ad esempio due istanze da 2 GB). Un servizio può avere `256mb`, `512mb`, `1gb`, `2gb` o `4gb` (`size` in `figala.toml`).
- **0-10 istanze** per servizio (`replicas`). Se non è impostato, decide il piano: su Business, nell'ambiente di produzione,
  un servizio web, statico o da immagine senza volume esegue **2 istanze su macchine separate**; tutto il resto ne esegue 1
  (anteprime, worker, cron, servizi con un volume, ogni altro piano). `replicas = 1` ne esegue una. Un servizio con un volume
  ha una sola istanza e una nuova versione la sostituisce con una breve interruzione.
- Le pianificazioni **cron** hanno cinque campi, in UTC.
- **Job una tantum**: al massimo tre alla volta per progetto, ciascuno della durata massima di un'ora.
- **Una sola regione**: Norimberga, Germania. Non esistono una seconda regione né edge function.

## Dati

- **Un database per ambiente** (Postgres; MariaDB e Valkey dal piano Pro). Il ripristino a un momento preciso è
  disponibile solo per Postgres; MariaDB ripristina l'ultimo dump giornaliero, Valkey l'ultimo snapshot orario.
- **I database delle anteprime** partono vuoti e non hanno backup.
- **Cinque bucket** per progetto.
- **I log** vengono conservati 30 giorni; il piano gratuito può cercare nell'ultimo giorno. Oltre il volume mensile di log del piano, viene conservata una riga su dieci
  fino alla fine del mese; l'app continua a funzionare.

## E-mail

Solo e-mail transazionali: niente caselle di posta, niente inoltro, niente newsletter o invii massivi. Un destinatario per messaggio, al massimo
10 MB e un numero mensile in base al piano. [E-mail dell'app](email.md#limits).

## Nomi

- Il nome di un progetto ha 3-24 caratteri, quello di un servizio e di un database 1-20: `[a-z0-9-]`, inizia con una lettera, senza
  `--`. Ogni nome è unico in tutto Figala, perché fa parte dell'indirizzo.
- Nomi come `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` sono riservati; lo è anche ogni nome di servizio che inizia
  con `pg-`.

## Supporto

Il supporto via e-mail si richiede a `support@figala.dev`, dall'indirizzo del tuo account Figala (è così che viene
riconosciuto il piano). Pro, Studio e Agency ricevono una risposta entro 1 giorno lavorativo, Business entro 4 ore lavorative e per primi nella
coda. L'orario lavorativo è dal lunedì al venerdì, 9:00-17:00 ora ungherese (Europe/Budapest), esclusi i giorni festivi ungheresi;
un giorno lavorativo corrisponde a 8 ore lavorative. Il piano gratuito non ha supporto via e-mail: ti aiutano la documentazione e la spiegazione dell'errore
(`figala deploy` la stampa quando un deployment fallisce; con MCP, `explain_failure`). L'assistenza esperta a pagamento si trova nella dashboard, accanto a un deployment fallito.

Nella pagina di un deployment fallito la dashboard può anche chiedere a un sistema di AI perché è fallito. È contrassegnato come AI e il
modello linguistico (Anthropic, negli Stati Uniti) riceve la parte finale dei log del deployment, le ultime 100 righe con i segreti del tuo
progetto rimossi, e la diagnosi basata su regole. Risponde nella tua lingua e può sbagliare. Una risposta per
deployment, al massimo 10 al mese per organizzazione senza abbonamento e 50 con abbonamento; il conteggio si azzera il 1° del
mese (UTC). Gli agenti usano `explain_failure`, basato su regole: sono essi stessi modelli linguistici.

## Cosa Figala non fa

GPU ed esecuzione di modelli di AI, edge function, container Windows, caselle di posta e inoltro delle e-mail, gestione della tua zona DNS
e supporto telefonico 24/7. Figala non acquista ancora domini per te.
