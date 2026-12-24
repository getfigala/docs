---
description: Spostare un'app da Deno Deploy a Figala prima che chiuda ad aprile 2027: Deno.serve così com'è, da Deno KV a Postgres con uno script di copia testato, Deno.cron come servizio cron, variabili, un database Prisma Postgres e il dominio.
nav: Da Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Migrare da Deno Deploy

Deno Deploy chiude ad aprile 2027: il 9 ottobre 2026 il team di Deno ha annunciato che entra a far parte di Cloudflare e che Deno Deploy
resta attivo per altri sei mesi. I clienti paganti ricevono dal team assistenza per il passaggio a Cloudflare Workers. Se preferisci mantenere un processo
server e `Deno.serve`, questa è la strada verso Figala: l'app gira in un container con lo stesso runtime Deno.

La vecchia app continua a servire i tuoi utenti fino all'ultimo passaggio, quindi puoi fermarti in qualsiasi momento. Questa pagina è scritta da Figala; ciò che dice
su Deno Deploy è stato letto nella documentazione di Deno il 24 dicembre 2026 ([fonti](#sources)). Lo stesso giorno abbiamo distribuito l'app di esempio di questa pagina con il suo database
e abbiamo eseguito nel container il comando del suo job notturno.

## 1. Scrivi figala.toml

Il codice che risponde alle richieste resta com'è. Una chiamata `Deno.serve(handler)` ascolta sulla porta 8000, quindi indica a Figala quella porta. Le impostazioni
provengono dalla chiave `deploy` del tuo `deno.json` o dalla configurazione dell'app nella dashboard:

| Su Deno Deploy | In `figala.toml` |
|---|---|
| Entrypoint | `start`, con i permessi scritti per esteso |
| Argomenti | alla fine di `start` |
| Comando di installazione, comando di build | `build`; omettilo dove quello rilevato è corretto |
| Comando di pre-deploy | `predeploy` |
| Directory dell'app | `root` |
| `Deno.cron()` | un servizio con `type = "cron"` |
| Prisma Postgres | `[databases.db]` con `engine = "postgres"` |
| Deno KV | una tabella nello stesso database Postgres ([passaggio 3](#3-replace-deno-kv)) |
| Segreti, variabili d'ambiente | `figala env set KEY=value` |
| Timeline (produzione, branch, anteprima) | l'ambiente di produzione e le [anteprime](../previews.md) sulle pull request (dal piano Pro in su) |

Un esempio completo, un'app con un database, una migrazione e un job notturno:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "deno run --allow-net --allow-env main.ts"
predeploy = "deno run --allow-net --allow-env migrate.ts"
port = 8000
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "0 3 * * *"
command = "deno run --allow-net --allow-env cleanup.ts"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Poi `npx figala deploy`. Su Deno Deploy il runtime ha un insieme fisso di flag; qui il comando è tuo, quindi concedi ciò che serve all'app
(`--allow-read` per i file, per esempio) e nient'altro.

## 2. Sposta le variabili

Copia i valori in chiaro dalla sezione **Environment Variables** dell'app in un file `.env`. Deno Deploy non mostra più un segreto
dopo la sua creazione: recupera i segreti da dove provengono, oppure creane di nuovi. Ometti `DATABASE_URL` e i valori `PG*`, che provengono dal
database del progetto su Figala. Poi:

```bash
figala env push .env
```

Ogni valore viene salvato come segreto; con un agente è `set_env`. `Deno.env.get` li legge come prima. Il codice che legge `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` o `DENO_TIMELINE` ha bisogno di un valore definito da te. Elimina il file `.env` quando hai finito.

## 3. Sostituisci Deno KV

Salta questo passaggio se l'app non chiama `Deno.openKv`. Le voci vanno in un'unica tabella Postgres, e un piccolo modulo offre al codice le
chiamate che usa già: `get`, `set` con `expireIn`, `delete` e `list` per prefisso.

`migrate.ts`, il comando di pre-deploy, crea la tabella:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
await sql`
  create table if not exists kv (
    key text collate "C" primary key,
    value jsonb not null,
    expires_at timestamptz
  )`;
await sql.end();
```

`kv.ts` sostituisce la riga `const kv = await Deno.openKv()`; importa `kv` da questo file:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
type Key = (string | number | boolean)[];
const live = sql`(expires_at is null or expires_at > now())`;

export const kv = {
  async get<T>(key: Key) {
    const [row] = await sql`select value from kv where key = ${JSON.stringify(key)} and ${live}`;
    return { key, value: (row?.value ?? null) as T | null };
  },
  async set(key: Key, value: unknown, options?: { expireIn?: number }) {
    const expires = options?.expireIn ? new Date(Date.now() + options.expireIn) : null;
    await sql`
      insert into kv values (${JSON.stringify(key)}, ${sql.json(value as never)}, ${expires})
      on conflict (key) do update set value = excluded.value, expires_at = excluded.expires_at`;
  },
  async delete(key: Key) {
    await sql`delete from kv where key = ${JSON.stringify(key)}`;
  },
  async *list<T>({ prefix }: { prefix: Key }) {
    const start = JSON.stringify(prefix).slice(0, -1) + (prefix.length ? "," : "");
    for (const row of await sql`select key, value from kv where starts_with(key, ${start}) and ${live} order by key`) {
      yield { key: JSON.parse(row.key) as Key, value: row.value as T };
    }
  },
};
```

Entrambi i file importano `postgres`, quindi aggiungilo a `deno.json`: `"imports": { "postgres": "npm:postgres@^3" }`.

Che cosa non copre: una transazione `atomic()` diventa una transazione SQL (`sql.begin`), un contatore diventa una singola istruzione `update`, mentre
`watch` e le code richiedono una progettazione a parte. `list` ordina le chiavi come testo, quindi il numero 10 viene prima di 9.

Le righe scadute sono nascoste al codice, e il job notturno dell'esempio le elimina. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Copia le voci

Distribuisci l'app una volta, in modo che la tabella esista. Poi esegui questo script sul tuo computer. `kv-to-postgres.ts`:

```ts
// Copies every entry of a Deno KV database into the kv table.
import postgres from "npm:postgres@3";

const kv = await Deno.openKv(Deno.env.get("KV_URL"));
const sql = postgres(Deno.env.get("DATABASE_URL")!);

// JSON has no bigint, no counter and no bytes: numbers become strings, bytes become base64.
const plain = (x: unknown) =>
  JSON.stringify(x, (_, v) =>
    typeof v === "bigint" ? v.toString()
    : v instanceof Deno.KvU64 ? v.value.toString()
    : v instanceof Uint8Array ? v.toBase64()
    : v);

let copied = 0;
for await (const { key, value } of kv.list({ prefix: [] })) {
  await sql`
    insert into kv (key, value) values (${plain(key)}, ${plain(value)}::text::jsonb)
    on conflict (key) do update set value = excluded.value`;
  copied++;
}
const [{ rows }] = await sql`select count(*)::int as rows from kv`;
console.log(`${copied} entries copied, ${rows} rows in Postgres`);
await sql.end();
kv.close();
```

```bash
export KV_URL="https://api.deno.com/v2/databases/<Database ID>/connect"
read -rs DENO_KV_ACCESS_TOKEN && export DENO_KV_ACCESS_TOKEN
figala run -- deno run -A --unstable-kv kv-to-postgres.ts
```

Il token di accesso si crea nelle impostazioni dell'organizzazione su Deno Deploy; `read` lo tiene fuori dalla cronologia della shell. `figala run`
fornisce allo script la `DATABASE_URL` dell'app attraverso un tunnel; non occorre esporre nulla su internet. Lo script stampa quante voci ha copiato, e puoi eseguirlo
di nuovo: una voce già presente viene sovrascritta. Deno KV non indica quando scade una voce, quindi quelle copiate restano finché non le imposti o le elimini.

Abbiamo eseguito lo script su un database Deno KV locale con 305 voci (stringhe, numeri, date, contatori, byte); l'indirizzo riportato sopra è quello
che Deno documenta per i suoi database ospitati.

## 4. Copia il database Postgres

Nella pagina del database in Deno Deploy copia la stringa di connessione (`DATABASE_URL`) del database di produzione. Poi sul tuo computer:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` esegue lo `psql` del tuo computer sul database Figala attraverso un tunnel; non occorre esporre nulla su
internet. Al termine confronta il numero di righe delle tue tabelle più importanti: `figala db query "select count(*) from users"`.

La copia è un'istantanea: le righe scritte nel vecchio database dopo la copia non vengono trasferite. Copia una volta per fare una prova, e di nuovo subito prima del passaggio, in un
database nuovo.

## 5. Trasforma Deno.cron in un servizio cron

`Deno.cron()` ha bisogno di un processo in esecuzione. Nel piano gratuito l'app va in sospensione quando nessuno la visita, quindi una pianificazione interna all'app non scatterebbe. Sposta il
corpo dell'handler in un file separato e assegnagli un servizio, come `cleanup` nell'esempio. La pianificazione è in UTC con gli stessi cinque campi. `backoffSchedule` non ha
equivalenti: un'esecuzione fallita non viene ripetuta fino all'orario successivo, quindi, se è importante, gestisci i nuovi tentativi nello script. Un'esecuzione può durare fino a un'ora.

Il piano gratuito include un cron job. Se i job sono di più, devono condividere uno script oppure serve il piano Pro.

## 6. Verifica, poi sposta il dominio

L'app gira prima su `<project>.figala.app`. Quando lì funziona tutto:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara il certificato prima che il traffico si sposti ([spostare un dominio online](../domains.md#moving-a-live-domain-without-downtime)). Presso il tuo provider DNS sostituisci i
record di Deno Deploy con quelli stampati da Figala, ed elimina il vecchio record `_acme-challenge`. I link a un indirizzo `*.deno.net` devono essere aggiornati con quello nuovo.

Conserva la vecchia app per qualche giorno. Per tornare indietro, fai puntare di nuovo il record al vecchio indirizzo.

## Che cosa cambia

- **Il runtime Deno stesso.** Il team di Deno ha promesso un anno di release mensili con correzioni di bug e aggiornamenti di sicurezza a partire da ottobre 2026; dopo
  smetterà di svilupparlo, e il runtime resterà open source. Se in seguito vuoi abbandonarlo, un'app Hono gira su Node con `@hono/node-server`, sullo
  stesso servizio.
- **Una sola regione**, Norimberga in Germania. I dati sono conservati lì; Deno KV tiene la sua copia primaria in Virginia settentrionale.
- **Un prezzo fisso per progetto.** Pro costa €12 al mese IVA esclusa per un massimo di 3 servizi in 1 GB di memoria, database compreso
  ([prezzi](https://figala.dev/pricing.md)).
- **Il piano gratuito** esegue un servizio web, un cron job e un database Postgres senza carta, anche per uso commerciale; l'app va in sospensione dopo 15
  minuti senza richieste.
- **L'e-mail** fa parte della piattaforma: [e-mail dell'app](../email.md) tramite SMTP.

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nel repository dell'app:

<!-- prompt -->

> Sposta questa app da Deno Deploy a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/deno-deploy.md. Scrivi
> figala.toml, sostituisci Deno KV e Deno.cron se l'app li usa, distribuisci l'app (deploy) e avvisami prima di copiare dati o modificare il DNS.

<!-- /prompt -->

## Fonti

Lette il 24 dicembre 2026:

- [Deno entra a far parte di Cloudflare](https://deno.com/blog/cloudflare) (9 ottobre 2026), e l'avviso nella [documentazione di Deno Deploy](https://docs.deno.com/deploy/)
- [Build e configurazione dell'app](https://docs.deno.com/deploy/reference/builds/)
- [Variabili d'ambiente e contesti](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), con le regioni e l'accesso dall'esterno
- [Database](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domini](https://docs.deno.com/deploy/reference/domains/)
