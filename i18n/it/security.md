---
description: Come segnalare una vulnerabilità di sicurezza in Figala, nella CLI o nel server MCP, cosa facciamo con la segnalazione, quali versioni della CLI ricevono correzioni e dove si trova la SBOM.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Sicurezza

Se hai trovato una vulnerabilità in Figala, comunicala prima a noi e dacci il tempo di correggerla. Questa pagina spiega come farlo e cosa puoi
aspettarti da noi.

## Segnalare una vulnerabilità

Scrivi a **support@figala.dev** con "Security" nell'oggetto. Includi:

- cosa è interessato (figala.dev, la dashboard, l'API, un indirizzo sotto `figala.app`, la CLI, il server MCP, il plugin
  per agenti) e la versione, se si tratta della CLI;
- i passaggi per riprodurla e cosa ottiene un attaccante;
- se ne hai parlato con qualcun altro e quando prevedi di pubblicarla.

Non inserire i dettagli in una issue pubblica su GitHub.

| Cosa facciamo | Entro |
|---|---|
| confermiamo che la segnalazione è arrivata | 2 giorni lavorativi |
| ti diciamo se riusciamo a riprodurla e quanto la riteniamo grave | 10 giorni lavorativi |
| correggiamo un problema di gravità critica o alta | il più rapidamente possibile, e ti comunichiamo la data |
| pubblichiamo un avviso di sicurezza e ti citiamo, se lo desideri | quando la correzione è disponibile; per impostazione predefinita al più tardi 90 giorni dopo la tua segnalazione, prima se la vulnerabilità viene sfruttata |

Lo stesso indirizzo è indicato in [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Nell'ambito

- figala.dev, la dashboard, l'API (`/v1`), il server MCP remoto (`/mcp`), l'accesso;
- l'isolamento tra i clienti: raggiungere l'app, il database, i file, i log o la cache di build di un altro cliente dal tuo
  progetto è per noi la classe di bug più importante;
- la CLI `figala` e il suo server MCP, il plugin per agenti e le skill;
- le parti di un'app sotto `figala.app` che appartengono alla piattaforma: routing, TLS, il proxy di riattivazione, le pagine di errore.

**Fuori ambito:** il codice delle app che i nostri clienti eseguono su Figala. Se un'app sotto `figala.app` o un dominio personalizzato è
vulnerabile, comunicalo al proprietario; se viene usata per phishing o malware, usa il [modulo di segnalazione](https://figala.dev/report).

## Regole per i test

Non intraprenderemo azioni legali contro ricerche svolte in buona fede che seguono queste regole:

- usa solo il tuo account e i tuoi progetti; il piano gratuito è sufficiente per quasi tutto;
- fermati non appena vedi dati che non sono tuoi, non conservarli e comunicaci cosa hai visto;
- niente denial of service, test di carico, spam, ingegneria sociale o attacchi fisici;
- niente scansioni automatizzate di indirizzi sotto `figala.app` o di domini personalizzati: appartengono ai nostri clienti.

## La CLI: versioni supportate e aggiornamenti

- Le correzioni di sicurezza vengono distribuite in una nuova versione della CLI. L'ultima versione è gratuita per tutti e funziona sugli stessi sistemi
  delle precedenti, quindi correggiamo l'ultima versione e non eseguiamo il backport.
- Supportiamo la CLI con aggiornamenti di sicurezza per almeno cinque anni: almeno fino a dicembre 2031.
- L'opzione `--version` mostra la tua versione. Aggiorna con `npm install -g figala@latest`, `brew upgrade figala` o lo
  [script di installazione](https://figala.dev/install.sh).
- Gli avvisi di sicurezza sono pubblicati su GitHub in [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Distinta base del software (SBOM)

Ogni versione della CLI ha una SBOM in formato CycloneDX: `dist/figala.cdx.json` all'interno del pacchetto npm, e
`figala.cdx.json` e `figala-binaries.cdx.json` con la release su GitHub. I loro checksum si trovano in `SHA256SUMS`, che
include un'attestazione di provenienza della build.

## Come proteggiamo i tuoi dati

Le misure tecniche e organizzative sono elencate nell'Allegato 1
dell'[Accordo sul trattamento dei dati](https://figala.dev/legal/dpa). Cosa separa i clienti l'uno dall'altro e cosa testiamo, con la
data dell'ultima esecuzione, si trova su [figala.dev/security](https://figala.dev/security). L'azienda, ogni fornitore che tratta i tuoi
dati e ciò che ancora manca si trovano su [figala.dev/trust](https://figala.dev/trust). I segreti hanno una pagina dedicata:
[Come vengono gestiti i segreti](secrets.md). La sandbox e i limiti di rete delle tue app si trovano nella [pagina dei limiti](limits.md).
