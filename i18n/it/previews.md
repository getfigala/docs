---
description: Anteprime delle pull request su Figala: un ambiente con indirizzo e database propri per ogni pull request, protezione, fork, sospensione e limiti.
nav: Anteprime
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Anteprime

Con un repository GitHub collegato, ogni pull request ottiene un proprio ambiente: i servizi costruiti a partire dall'head
della pull request, con un proprio indirizzo e, se la produzione ha un database, un database vuoto tutto loro. Quando la pull
request viene chiusa, l'anteprima e il suo database vengono eliminati. Le anteprime sono incluse in Pro, Business, Studio e Agency.

| Cosa | Valore |
|---|---|
| Nome dell'ambiente | `pr-<number>` |
| Indirizzo | `<service>--<project>--pr-<number>.figala.app` |
| Dimensioni | 384 MB di memoria per l'app, 128 MB per il database |
| Attive contemporaneamente | Pro 1 per progetto, Business 3; Studio 2 e Agency 5 sull'intera organizzazione |
| Sospensione | dopo 24 ore senza richieste; la prima richiesta la riattiva |

La pull request riceve un unico commento, aggiornato con l'indirizzo e lo stato, un check e un deployment GitHub.

## Configurazione

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: il database dell'anteprima parte vuoto (`empty`); esegui le migrazioni e il seed in `predeploy`. Copiare i dati
  di produzione in un'anteprima non è ancora possibile.
- `protection`: chi può aprire un'anteprima. `none` (chiunque abbia l'indirizzo), `figala-login` (i membri dell'organizzazione,
  dopo aver effettuato l'accesso) oppure `password` (imposta la password con `figala previews protect <pr> password --stdin`, mai nel
  file).

## Variabili

Un'anteprima riceve le variabili dell'organizzazione, del progetto e del proprio ambiente, mai quelle di produzione.
Imposta i valori riservati alle anteprime con `--scope environment --env pr-12`, oppure a livello di progetto per tutte le anteprime.

## Pull request da fork

Da un fork non parte alcuna build finché un proprietario o un amministratore non la approva: con `figala previews approve <pr>`, con lo strumento
`approve_preview` (conferma una persona) oppure con un commento `/figala approve` da un account GitHub collegato a un utente con questo ruolo.
Ogni nuovo commit richiede una nuova approvazione. L'anteprima di un fork non riceve alcun segreto dell'organizzazione o del progetto.

## Comandi

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Con MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Per i database delle anteprime non viene
eseguito il backup.
