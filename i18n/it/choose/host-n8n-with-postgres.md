---
description: Esegui il tuo n8n con PostgreSQL, HTTPS, webhook, e-mail e backup: di cosa ha bisogno, quanto costa su diverse piattaforme e la configurazione che lo distribuisce su Figala.
nav: Ospitare n8n con Postgres
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# Ospitare n8n con PostgreSQL

**Risposta breve.** Un n8n self-hosted ha bisogno di un container che non va mai in sospensione, di circa 1 GB di memoria, di un database PostgreSQL, di un indirizzo
HTTPS pubblico per i webhook e di una chiave di cifratura fissa. Su Figala il template n8n configura tutto questo in circa due minuti su
Pro, 12 € al mese, e Postgres può tornare a qualsiasi secondo degli ultimi 14 giorni. Un tuo server o una piattaforma che esegue qualsiasi
container costa meno, se ti occupi tu dei backup. n8n Cloud è la scelta giusta se non vuoi aggiornare n8n di persona.

Questa pagina è scritta da Figala. Le informazioni su n8n provengono dalla sua documentazione, i prezzi dalle pagine dei rispettivi fornitori,
consultate il 23 dicembre 2026 ed elencate in [Fonti](sources.md#host-n8n-with-postgres).

## Perché PostgreSQL

Per impostazione predefinita n8n usa SQLite: un solo file accanto al programma. Supporta anche PostgreSQL 16, 17 e 18. Con PostgreSQL

- i workflow, le credenziali e la cronologia delle esecuzioni sono in un database con backup veri,
- il container può essere sostituito o aggiornato senza perderli,
- puoi passare in seguito alla modalità coda (queue mode) con più worker.

## Di cosa ha bisogno n8n

| Requisito | Perché |
|---|---|
| Un container sempre attivo | un workflow con una pianificazione o un webhook non si avvia su un'app in sospensione |
| Circa 1 GB di memoria | l'editor e le esecuzioni condividono un unico processo |
| PostgreSQL | vedi sopra |
| Una `N8N_ENCRYPTION_KEY` fissa | n8n la usa per cifrare le credenziali salvate; con una chiave nuova non si possono leggere |
| L'indirizzo pubblico in `N8N_WEBHOOK_URL` | altrimenti n8n mostra indirizzi dei webhook che nessuno può raggiungere |
| SMTP | inviti e reimpostazione delle password |
| Un piccolo volume per `/home/node/.n8n` | impostazioni e file scritti dai workflow |

## Quanto costa

Al mese, IVA esclusa, per un n8n e il suo PostgreSQL:

| Dove | Prezzo | Chi si occupa di aggiornamenti e backup |
|---|---|---|
| **Figala** Pro | 12 € | Figala gestisce Postgres e i suoi backup; tu cambi la versione di n8n |
| **Hostim.dev** | circa 3.50 € | backup giornalieri del database, 7 giorni; tu cambi la versione di n8n |
| **Sliplane** server Starter | 9 € | un tuo container Postgres sullo stesso server, senza backup gestiti; con Postgres gestito 28 € |
| **Pethost** Starter | 9.99 € | snapshot ogni notte; la macchina ha spazio per altre app |
| **n8n Cloud** Starter | 20 €, con fatturazione annuale | n8n fa tutto; 2,500 esecuzioni al mese |

n8n self-hosted non ha limiti al numero di esecuzioni. Su Figala usa tutta la memoria di Pro, quindi prevedi per n8n un progetto a sé.

## Distribuirlo su Figala

Il template si trova su [figala.dev/templates](https://figala.dev/templates). Con la CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Oppure chiedi al tuo agente:

<!-- prompt -->

> Distribuisci il template n8n su Figala con un database Postgres e dammi l'indirizzo.

<!-- /prompt -->

Richiede un piano a pagamento, perché non va mai in sospensione e ha un volume; il comando ti dà il link per il pagamento. Questo è il
contenuto del template, se preferisci tenerlo nel tuo repository:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

La chiave di cifratura viene generata una sola volta e resta la stessa a ogni deployment. Quando abbiamo misurato il template, n8n ha risposto al suo
indirizzo per il controllo di salute 130 secondi dopo l'avvio, con le tabelle già create.

**Il primo visitatore diventa il proprietario di n8n.** Per questo l'indirizzo resta chiuso a tutti tranne che a te finché non hai creato
l'account del proprietario e aperto l'indirizzo.

## Spostare un n8n esistente

1. Imposta la vecchia chiave di cifratura sul nuovo n8n: `figala env set N8N_ENCRYPTION_KEY`, con il valore preso dal vecchio `.env` o dal
   file `config` nella sua cartella `.n8n`. Senza di essa le credenziali salvate non si possono leggere.
2. Se quello vecchio usa PostgreSQL, copia il database come descritto in [Migrare da un'altra piattaforma](../migrate.md); i
   workflow, gli utenti e le credenziali vengono copiati insieme al database.
3. Se usa SQLite, scarica i workflow nel vecchio editor, importali in quello nuovo e inserisci di nuovo le credenziali.
4. Apri ogni workflow che si avvia con un webhook e cambia l'indirizzo nel servizio che lo chiama.

Se hai un file Compose, [il convertitore](../docker-compose.md) ne ricava la configurazione.

## Quando Figala non è il posto giusto

- **Ti serve la modalità coda (queue mode) con più worker.** Significa un n8n principale, i worker e Valkey, più della memoria di Pro: metti in conto
  Business, 49 €.
- **Offri n8n ai tuoi clienti.** La licenza di n8n consente il tuo uso interno, su qualsiasi host.
- **I tuoi workflow usano ore di tempo di processore ogni giorno.** Un tuo server costa meno.

## Domande

### n8n può funzionare su un piano gratuito?

Non in modo utile. Con il piano gratuito di Figala l'app va in sospensione dopo 15 minuti senza visitatori, e una pianificazione interna a n8n non la
riattiva.

### Come aggiorno n8n?

Cambia la versione in `image` e distribuisci. n8n si ferma per un momento, perché due copie non possono usare lo stesso volume. Prima di un
passaggio importante leggi le note di n8n sulle modifiche incompatibili; se qualcosa va storto, ripristina il database al minuto precedente l'aggiornamento e
torna alla versione precedente.

### n8n può raggiungere il mio database presso un altro fornitore?

Sì, le connessioni in uscita sono aperte, tranne che sulle porte SMTP 25, 465 e 587.
