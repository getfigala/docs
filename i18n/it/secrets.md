---
description: Come Figala conserva i segreti. Cifratura delle variabili, chi può leggere un valore, dove viene mascherato e dove no, build, anteprime, agenti, rotazione dopo una fuga, esportazione ed eliminazione.
nav: Come vengono gestiti i segreti
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Come vengono gestiti i segreti

Un segreto è un valore di cui la tua app ha bisogno e che nessun altro dovrebbe vedere: una chiave API, una password, una chiave di firma. Su Figala è una
[variabile](variables.md), e ogni nuova variabile è un segreto, a meno che il suo nome non abbia un prefisso pubblico. Questa pagina spiega dove viene
conservato il valore, chi può leggerlo e cosa fare in caso di fuga.

## Dove viene conservato un valore

| Luogo | Come |
|---|---|
| Il database della piattaforma | Cifrato con AES-256-GCM. Ogni valore ha una propria chiave dati, e questa chiave è a sua volta cifrata con una chiave master (envelope encryption). Il valore cifrato è legato alla sua riga: se viene copiato in un'altra, non può essere decifrato |
| I backup di quel database | Gli stessi valori cifrati. La chiave master non si trova né nel database né nei suoi backup |
| Il cluster | Mentre l'app è in esecuzione, le sue variabili si trovano in un Secret di Kubernetes nel namespace del progetto, e il cluster conserva i Secret cifrati |
| La tua app | Variabili d'ambiente del processo, in chiaro, come si aspetta ogni app |
| I deployment passati | Ogni deployment conserva una copia cifrata dei valori con cui è stato eseguito, in modo che un rollback avvii l'app com'era |

La chiave master è custodita da Figala. Non esiste una chiave gestita dal cliente: i dati che Figala non deve poter leggere vanno cifrati
nel browser o dal tuo lato, con una chiave che non conservi mai qui.
[Chi gestisce Figala](https://figala.dev/trust) spiega che cosa significa.

## Chi può leggere un valore

| Chi | Che cosa ottiene |
|---|---|
| Chi elenca le variabili: la dashboard, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | I nomi. Il valore di un segreto è `null` per tutti, proprietari compresi |
| `figala run`, `figala db connect` | I valori, per un singolo comando locale o una singola connessione. Serve un proprietario o un amministratore, oppure un token con lo scope `admin`, e ogni utilizzo viene annotato nel registro di audit |
| `figala export` | I valori, in `variables.json` e `env/`. Solo proprietari e amministratori possono avviarlo, e ogni download viene annotato nel registro di audit |
| Il tuo agente tramite MCP | Mai un valore. Nessuno strumento ne restituisce uno, quindi non può finire in una conversazione |
| La tua app | Le proprie variabili. Un altro progetto non può raggiungerle |
| Il personale di Figala | L'area di amministrazione interna non mostra i valori |

Le modifiche sono nel registro di audit con i nomi delle variabili, senza i valori.

## Dove i valori vengono mascherati e dove no

I valori segreti noti vengono sostituiti con `[redacted]` in:

- il log della build,
- il log di una migrazione e di un job una tantum (`figala job`),
- l'estratto che viene inviato alla spiegazione AI di un deployment non riuscito. Lì vengono rimossi anche i formati di chiave più comuni, le password all'interno degli URL e
  gli indirizzi e-mail, anche se non sono mai stati impostati come variabile.

**Il log di runtime non viene mascherato.** Ciò che la tua app stampa mentre è in esecuzione viene conservato così com'è. Non stampare token, intere intestazioni
delle richieste o l'ambiente.

I valori più corti di 4 caratteri non vengono mascherati da nessuna parte: mascherarli renderebbe il log illeggibile.

## Segreti in una build

- Una build riceve solo le variabili contrassegnate per la fase di build (`--build`) e quelle con un prefisso pubblico.
- Il valore arriva alla build come file segreto montato, quindi non viene scritto in un layer dell'immagine. Un tuo passaggio di build
  può comunque copiarlo in un file: non farlo.
- `NEXT_PUBLIC_`, `VITE_` e gli altri [prefissi pubblici](variables.md#public-prefixes-and-build-time) sono per i valori che
  il browser riceve. Tutto ciò che ha un nome di questo tipo è pubblico.

## Anteprime

Un'anteprima riceve le variabili dell'organizzazione, del progetto e del proprio ambiente, mai quelle di produzione. Un'anteprima
di una pull request proveniente da un fork non riceve alcun segreto dell'organizzazione o del progetto, e la sua build non parte finché un proprietario o
un amministratore non la approva ([Anteprime](previews.md)).

## Impostare un segreto in modo sicuro

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Per un valore che nessuno deve conoscere, lascia che sia Figala a crearlo. In `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Non eseguire il commit dei segreti: `figala deploy` esclude i file `.env` dal caricamento.

## Quando un segreto trapela

1. **Crea la nuova chiave** presso il servizio che l'ha emessa.
2. **Impostala:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Ripeti il deployment:** `figala redeploy`. Fino ad allora le istanze in esecuzione mantengono il vecchio valore.
4. **Revoca la vecchia chiave** presso il servizio che l'ha emessa. È questo passaggio a fermare l'abuso. Un rollback a un deployment precedente ripristina
   il valore con cui quel deployment è stato eseguito, quindi una vecchia chiave non deve più funzionare.
5. **Controlla il registro di audit** nella dashboard, cercando `variables.reveal` e `variables.update`.

Che cosa si può sostituire su Figala:

| Credenziale | Come |
|---|---|
| Token API (`fgl_…`) | Revocalo nella dashboard e creane uno nuovo. I token scadono dopo al massimo 365 giorni, e ne viene conservato solo un hash |
| Credenziale SMTP | `figala mail smtp revoke <id>`, poi `figala mail smtp create` |
| Chiavi di un bucket | `POST /v1/buckets/{id}/keys`, oppure la pagina del bucket nella dashboard |
| Un segreto generato | `figala env set SESSION_SECRET --stdin` con un nuovo valore |
| Password di un database | Non ancora disponibile. L'accesso da internet è disattivato per impostazione predefinita, e `figala db public off` lo chiude subito; all'interno del cluster nessun altro progetto può raggiungere il database |

## Esportazione ed eliminazione

Un'esportazione contiene tutti i segreti, perché il progetto è tuo; le sue parti sono cifrate a riposo e si scaricano tramite link
che funzionano per un'ora ([Esportazione e cambio di fornitore](export.md)).

Quando un progetto viene eliminato, le sue variabili vengono conservate cifrate per 7 giorni, in modo che possa essere ripristinato, e poi vengono eliminate
definitivamente.

## Segnalare un problema

Se un segreto compare dove questa pagina dice che non può comparire, scrivici: [Sicurezza](security.md).
