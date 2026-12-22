---
description: Esporta un progetto Figala e passa a un altro fornitore o alla tua infrastruttura, oppure esci con la cancellazione dei dati (Data Act dell'UE): contenuto e formati dell'esportazione, comandi di ripristino, fasi del passaggio, limitazioni note e interfacce aperte.
nav: Esportazione e passaggio
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Esportazione e passaggio

Tutto ciò che esegui su Figala può essere portato via, gratuitamente, in qualsiasi momento e senza preavviso. Questa pagina è il piano di uscita
previsto dal Data Act dell'UE (Regolamento (UE) 2023/2854, articoli 25 e 26): la procedura, gli strumenti, i formati, le limitazioni
note e come stimare i tempi. L'aspetto contrattuale è descritto nelle [Condizioni di passaggio ed esportazione](/legal/switching).

## Avviare un'esportazione

Un'esportazione contiene l'intero progetto: ogni database, volume e variabile, le impostazioni e l'ultimo codice sorgente caricato.

| Dove | Come |
|---|---|
| Dashboard | Impostazioni del progetto, Esporta |
| CLI | `figala export --download ./export` (attende, poi salva ogni parte nella cartella) |
| API | `POST /v1/projects/{id}/export`, poi `GET /v1/exports/{id}` finché `status` non è `ready` |
| MCP | `export_project` |

Solo i proprietari e gli amministratori possono avviare un'esportazione, perché contiene tutti i segreti. Le parti vengono assemblate da snapshot recenti
e restano scaricabili per 7 giorni. `GET /v1/exports/{id}` restituisce un link firmato per ogni parte completata, valido per un'ora;
ogni richiesta genera nuovi link e viene registrata nel log di audit.

## Cosa contiene

| Percorso nell'esportazione | Contenuto | Formato e standard | Ripristino |
|---|---|---|---|
| `figala.toml` | servizi, database, volumi, archiviazione file, impostazioni dell'e-mail dell'app | TOML 1.0; lo schema è in [figala.toml](/docs/figala-toml) | letto da `figala deploy`, oppure traducilo nella configurazione della tua nuova piattaforma |
| `variables.json` | le variabili di ogni ambito, con i segreti | JSON (RFC 8259) | importale nell'archivio dei segreti della nuova piattaforma |
| `env/<service>.env` | le variabili di runtime risolte di ogni servizio | dotenv (`KEY=value`, una per riga) | `--env-file` in Docker, oppure caricalo nella shell con source |
| `databases/<name>.dump` | database Postgres | dump Postgres in formato custom | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | database MariaDB | dump SQL, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | database Valkey | file RDB (Valkey e Redis) | mettilo nella directory dei dati come `dump.rdb` prima dell'avvio |
| `volumes/<name>.tar.gz` | un volume | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (come root, proprietari e permessi vengono mantenuti) |
| `file-storage/<bucket>.json` | l'elenco degli oggetti di ogni bucket | JSON | copia gli oggetti con la chiave S3 del bucket (vedi sotto) |
| `source/` | l'ultimo codice sorgente caricato di ogni servizio | i file così come sono stati caricati | esegui la build sulla nuova piattaforma; il codice da GitHub resta nel tuo repository |
| `manifest.json`, `README.md` | le parti con le loro dimensioni, i passaggi descritti sopra | JSON, Markdown | |

Gli oggetti dell'archiviazione file non vengono copiati nell'esportazione: restano nel bucket finché l'account non viene eliminato, e
li copi direttamente con qualsiasi strumento S3. Ottieni la chiave del bucket con `GET /v1/buckets/{id}/credentials`, poi ad esempio:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Cos'altro puoi portare via

| Dati | Come |
|---|---|
| Immagine container della versione in esecuzione | su richiesta, gratuitamente: scrivi a support@figala.dev indicando il progetto e il servizio. Ricevi un archivio di immagine OCI (OCI Image Format Specification), caricabile con `docker load`, `podman load` o `skopeo copy oci-archive:...` |
| Log dell'app, delle build e dei deployment | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (entro il periodo di conservazione del piano) |
| Cronologia dei deployment, utilizzo, domini, membri e ruoli, impostazioni delle notifiche, log di audit | tramite l'API, in formato JSON ([API](/docs/api)) |
| Log di consegna dell'e-mail dell'app e lista di soppressione | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Fatture | PDF, nella pagina Fatturazione |

Non sono esportabili, perché riguardano solo il funzionamento interno della piattaforma: i log e le metriche interne dei
componenti della piattaforma stessa, la configurazione della nostra infrastruttura, le nostre regole di rilevamento degli abusi e il nostro software. Le chiavi
private che firmano l'e-mail della tua app restano a noi; il nuovo fornitore crea le proprie.

## Passaggio o uscita

Usa l'opzione di passaggio del modulo di disdetta (Fatturazione, Disdici i contratti qui), oppure
`POST /v1/orgs/{org}/cancellations` con `switching`, oppure scrivi a legal@figala.dev. Funziona per l'intero abbonamento o
per un singolo progetto.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Cosa succede |
|---|---|
| `provider` | passaggio a un altro fornitore: il periodo di preavviso (il resto del ciclo pagato, al massimo due mesi, anche con fatturazione annuale), poi la transizione che hai scelto (0-30 giorni) alla tariffa abituale |
| `on_premises` | trasferimento sulla tua infrastruttura: come per `provider` |
| `erase` | uscita senza passaggio: il contratto termina alla fine del periodo di preavviso e i dati vengono cancellati subito dopo (su richiesta possono essere ripristinati per 7 giorni); con `keep_data: true` restano invece scaricabili per 76 giorni |

Durante il passaggio:

- **Il passaggio è completato:** `POST /v1/orgs/{org}/cancellations/{id}/completed`, oppure il pulsante nella pagina Fatturazione. Il
  contratto termina quindi il prima possibile: alla fine del periodo di preavviso, oppure circa un'ora dopo se questo è già trascorso.
- **Non completato:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. Il contratto prosegue alla tariffa abituale finché
  non invii una nuova comunicazione di passaggio; nulla si ferma e nulla viene cancellato. Scrivi a support@figala.dev indicando cosa si è bloccato.
- **Più tempo:** `POST /v1/orgs/{org}/cancellations/{id}/transition` con `ends_at`. La transizione può essere prorogata una volta, di al massimo 12
  mesi, e accorciata fino alla fine del periodo di preavviso, fino a un'ora prima del suo termine.
- Senza alcun messaggio, il passaggio si considera completato alla fine della transizione; te lo chiediamo via e-mail sette giorni prima.

Dopo la cessazione, i corrispettivi già pagati per il periodo successivo vengono rimborsati con una nota di credito. Un progetto trasferito non
torna al piano gratuito a meno che tu non imposti `stay_free: true`; si ferma, e i suoi dati possono essere esportati per 76 giorni. Dopodiché i
dati vengono cancellati; su richiesta possono essere ripristinati per altri 7 giorni, poi vengono cancellati definitivamente, backup compresi, e te lo
confermiamo via e-mail. Le fatture vengono conservate come previsto dalla legge.

## La procedura

1. **Prepara la destinazione.** Crea i servizi, i database e i bucket sulla nuova piattaforma; `figala.toml` elenca ciò che ti serve.
2. **Esportazione di prova.** Esegui un'esportazione con anticipo: `manifest.json` mostra la dimensione di ogni parte e l'esportazione mostra quanto tempo ha richiesto.
   Questa è la tua stima dei tempi per l'esecuzione finale.
3. **Configura prima l'e-mail.** L'e-mail dell'app smette di funzionare quando i record del tuo dominio non puntano più a noi: configura il nuovo mittente prima
   di spostare il dominio.
4. **Blocca le scritture, esportazione finale.** Un'esportazione è uno snapshot: ciò che la tua app scrive dopo non è incluso. Metti l'app in
   modalità manutenzione o scalala a zero (`figala scale 0 --service <service>`), poi esporta di nuovo.
5. **Ripristina** con i comandi della tabella sopra e copia l'archiviazione file.
6. **Sposta i domini.** Abbassa il TTL del record DNS un giorno prima; i resolver possono usare il vecchio indirizzo finché il vecchio TTL non scade.
7. **Comunicaci** che il passaggio è completato.

## Stimare i tempi

Il tempo corrisponde per lo più alla dimensione dei dati divisa per la velocità dell'anello più lento: la nostra esportazione, il tuo download e il
ripristino sulla destinazione. Il `manifest.json` dell'esportazione indica la dimensione di ogni parte, e un'esportazione di prova indica la durata
dalla nostra parte (`started_at` e `finished_at` di `GET /v1/exports/{id}`). Il tempo di ripristino di Postgres dipende dagli indici; `pg_restore --jobs=<n>` ripristina le tabelle in parallelo. Per un'archiviazione
file di grandi dimensioni, copiare gli oggetti direttamente dal bucket con `rclone copy --transfers=<n>` è il modo più veloce.

## Eliminare un progetto e ripristinarlo

L'eliminazione di un progetto (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) ferma subito le sue app e rimuove
i suoi indirizzi pubblici, i suoi domini personalizzati, i suoi domini dell'e-mail dell'app e le sue credenziali SMTP. Volumi, database, archiviazione
file, variabili, immagini e backup vengono conservati per 7 giorni, e il progetto può essere ripristinato:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

Il progetto ripristinato ha i dati che aveva al momento dell'eliminazione, e le sue app ripartono. Aggiungi di nuovo i suoi domini personalizzati
(`figala domains add <host>`; restano riservati alla tua organizzazione per 30 giorni), e anche i domini dell'e-mail dell'app e le credenziali
SMTP. Un progetto a pagamento resta a pagamento se il periodo pagato non è terminato; altrimenti torna al piano gratuito se rientra nei suoi limiti,
oppure resta fermo finché non ordini di nuovo un piano.

Dopo 7 giorni il progetto viene eliminato definitivamente, backup compresi. Per cancellarlo subito, senza i 7 giorni:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`), oppure, per un progetto già
eliminato, `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). Namespace, volumi e
database vengono rimossi entro pochi minuti, l'archiviazione file e i backup entro un'ora, le immagini entro un giorno. L'operazione non può essere annullata.

Anche un servizio eliminato può essere ripristinato per 7 giorni, con il suo volume e il suo indirizzo: `figala services deleted`, poi
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Interfacce aperte e standard

| Interfaccia | Specifica |
|---|---|
| API REST | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | il protocollo frontend/backend di PostgreSQL, client standard e `pg_dump` |
| MariaDB | il protocollo client/server di MariaDB, client standard |
| Archiviazione file | l'API Amazon S3 (il sottoinsieme supportato da Cloudflare R2) |
| E-mail dell'app | SMTP (RFC 5321) con TLS |
| Immagini container | le specifiche OCI Image Format e Distribution |
| File di dati | JSON (RFC 8259), TOML 1.0, tar e gzip (RFC 1952), dotenv |

Sono tutte aperte e gratuite, per te e per il fornitore a cui passi.
