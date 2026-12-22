---
description: "Postgres, MariaDB e Valkey su Figala: creare un database, le variabili che riceve l'app, backup, ripristino a un momento preciso, tunnel, query in sola lettura e accesso pubblico."
updated: 2026-11-20
source: databases.md
source_hash: c0ec5bb47fce182e
translation: machine
---
# Database

Ogni ambiente di un progetto può avere un database: **Postgres** (17 o 18, il predefinito è 18), **MariaDB** (12) o
**Valkey** (9). Postgres è incluso in tutti i piani; MariaDB e Valkey sono inclusi in Pro, Studio e Agency ([prezzi](https://figala.dev/pricing.md)).
Il database gira accanto all'app, nello stesso progetto, e la sua dimensione è determinata dal piano.

## Crearne uno

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Oppure in `figala.toml`, dove viene creato al deployment successivo:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Con MCP: `add_database`, poi `database_status` con `wait_seconds: 50` finché non è `ready`.

## Le variabili che riceve l'app

Quando viene creato un database, l'ambiente riceve una variabile che punta a esso, se non ne ha già una:
`DATABASE_URL` (Postgres, MariaDB) o `REDIS_URL` (Valkey). È un riferimento, `${{db.DATABASE_URL}}`, quindi il valore è
sempre quello attuale. Le altre chiavi si possono referenziare allo stesso modo:

| Motore | Chiavi |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Sono tutte segreti: i loro valori non vengono mai restituiti dall'API, dalla CLI o da uno strumento MCP. L'indirizzo è
all'interno della rete del progetto; la connessione è TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrazioni

Inserisci il comando di migrazione in `predeploy`. Viene eseguito una volta prima che la nuova versione riceva traffico; se fallisce, la
versione precedente continua a girare.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Backup e ripristino

| Motore | Backup | Ripristino |
|---|---|---|
| Postgres | continuo (il write-ahead log ogni 60 secondi) e un backup di base giornaliero, nell'archiviazione file UE; nel piano gratuito un backup giornaliero conservato per 3 giorni | a qualsiasi secondo entro la finestra del piano (Pro 14 giorni, Business 30); nel piano gratuito all'ultimo backup giornaliero |
| MariaDB | un dump giornaliero | all'ultimo dump (al massimo un giorno di dati persi) |
| Valkey | uno snapshot orario | all'ultimo snapshot (al massimo un'ora) |

Un ripristino non sovrascrive mai il database in esecuzione. Ne crea uno nuovo accanto; tu lo verifichi, poi lo metti al suo posto:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

I database delle anteprime non hanno backup.

## Collegarti dal tuo computer

Non ti serve l'accesso pubblico per raggiungere il database: la CLI apre un tunnel (un WebSocket verso la piattaforma) su una
porta locale.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Query

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

Una query è in sola lettura, a meno che tu non passi `--write` (admin, chiede prima conferma). Restituisce 200 righe per impostazione predefinita, al massimo 5000
(`--limit`), e si interrompe dopo 15 secondi. Con MCP è `query_database`, sempre in sola lettura. Solo Postgres.

## Solo Postgres

- **Estensioni** (`extensions` in `figala.toml`, oppure `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  seleziona l'immagine PostGIS, quindi va scelta quando si crea il database.
- **Pool di connessioni:** `figala db pool on` mette davanti PgBouncer (in modalità transaction); a quel punto `DATABASE_URL` punta
  a PgBouncer, mentre `DATABASE_URL_DIRECT` punta ancora al database. Dopo, esegui `figala redeploy`.
- **Accesso pubblico:** `figala db public on --allow 203.0.113.0/24` apre `<db>--<project>.db.figala.app` agli
  indirizzi che indichi. Collegati con la verifica completa del certificato: `figala db ca` salva la CA del database
  (`sslmode=verify-full`).
