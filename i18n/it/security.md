---
description: Come segnalare una vulnerabilità di sicurezza in Figala, nella CLI o nel server MCP, cosa facciamo con la segnalazione, quali versioni della CLI ricevono correzioni e dove si trova lo SBOM.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Sicurezza

Se hai trovato una vulnerabilità in Figala, avvisa prima noi e dacci il tempo di correggerla. Questa pagina spiega come fare
e cosa puoi aspettarti da noi.

## Segnalare una vulnerabilità

Scrivi a **support@figala.dev** con "Security" nell'oggetto. Includi:

- cosa è interessato (figala.dev, la dashboard, l'API, un indirizzo sotto `figala.app`, la CLI, il server MCP, il plugin
  per agenti) e la versione, se si tratta della CLI;
- i passaggi per riprodurla e cosa ottiene un attaccante;
- se l'hai comunicata a qualcun altro e quando intendi pubblicarla.

Non inserire i dettagli in una issue pubblica su GitHub.

| Noi | Entro |
|---|---|
| confermiamo che la segnalazione è arrivata | 2 giorni lavorativi |
| ti diciamo se riusciamo a riprodurla e quanto la riteniamo grave | 10 giorni lavorativi |
| correggiamo un problema di gravità critica o alta | il prima possibile, e ti comunichiamo la data |
| pubblichiamo un avviso di sicurezza e ti citiamo, se lo desideri | quando la correzione è disponibile; per impostazione predefinita al più tardi 90 giorni dopo la tua segnalazione, prima se la vulnerabilità viene sfruttata |

Lo stesso indirizzo è indicato in [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Cosa rientra nell'ambito

- figala.dev, la dashboard, l'API (`/v1`), il server MCP remoto (`/mcp`), l'accesso;
- l'isolamento tra clienti: raggiungere l'app, il database, i file, i log o la cache di build di un altro cliente dal tuo
  progetto è per noi la classe di bug più importante;
- la CLI `figala` e il suo server MCP, il plugin per agenti e le skill;
- le parti della piattaforma di un'app sotto `figala.app`: il routing, TLS, il proxy di risveglio, le pagine di errore.

**Fuori ambito:** il codice delle app che i nostri clienti eseguono su Figala. Se un'app sotto `figala.app` o su un dominio
personalizzato è vulnerabile, avvisa il suo proprietario; se viene usata per phishing o malware, usa il [modulo di segnalazione](https://figala.dev/report).

## Regole per i test

Non intraprenderemo azioni legali contro ricerche condotte in buona fede che rispettano queste regole:

- usa solo il tuo account e i tuoi progetti; il piano gratuito basta per quasi tutto;
- fermati non appena vedi dati che non sono tuoi, non conservarli e dicci cosa hai visto;
- niente denial of service, test di carico, spam, social engineering o attacchi fisici;
- niente scansioni automatiche degli indirizzi sotto `figala.app` o dei domini personalizzati: appartengono ai nostri clienti.

## La CLI: versioni supportate e aggiornamenti

- Le correzioni di sicurezza vengono rilasciate in una nuova release della CLI. L'ultima versione è gratuita per tutti e
  funziona sugli stessi sistemi delle precedenti, quindi correggiamo l'ultima versione e non facciamo backport.
- Supportiamo la CLI con aggiornamenti di sicurezza per almeno cinque anni: almeno fino a dicembre 2031.
- Il flag `--version` mostra la tua versione. Aggiorna con `npm install -g figala@latest`, `brew upgrade figala` o lo
  [script di installazione](https://figala.dev/install.sh).
- Gli avvisi di sicurezza vengono pubblicati su GitHub in [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Distinta base del software

Ogni release della CLI ha uno SBOM in formato CycloneDX: `dist/figala.cdx.json` nel pacchetto npm, e
`figala.cdx.json` e `figala-binaries.cdx.json` allegati alla release su GitHub. I loro checksum sono in `SHA256SUMS`, che
è accompagnato da un'attestazione di provenienza della build.

## Come proteggiamo i tuoi dati

Le misure tecniche e organizzative sono elencate nell'Allegato 1 dell'
[Accordo sul trattamento dei dati](https://figala.dev/legal/dpa). La sandbox e i limiti di rete delle tue app sono descritti nella
[pagina dei limiti](limits.md).
