---
description: Mutați o aplicație de la Deno Deploy la Figala înainte de închiderea acestuia în aprilie 2027: Deno.serve așa cum este, Deno KV în Postgres cu un script de copiere testat, Deno.cron ca serviciu cron, variabilele, o bază de date Prisma Postgres și domeniul.
nav: De la Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Migrarea de la Deno Deploy

Deno Deploy se închide în aprilie 2027: la 9 octombrie 2026, echipa Deno a anunțat că se alătură Cloudflare și că Deno Deploy
mai funcționează șase luni. Clienții plătitori primesc ajutor din partea ei pentru mutarea la Cloudflare Workers. Dacă preferați să păstrați un proces
de server și `Deno.serve`, aceasta este calea către Figala: aplicația rulează într-un container cu același runtime Deno.

Aplicația veche continuă să vă deservească utilizatorii până la ultimul pas, așa că vă puteți opri în orice moment. Această pagină este scrisă de Figala; ce spune
despre Deno Deploy a fost citit în documentația proprie a Deno la 24 decembrie 2026 ([surse](#sources)). În aceeași zi am implementat (deploy) aplicația exemplu de pe această pagină, împreună cu baza ei de date,
și am rulat în container comanda jobului ei nocturn.

## 1. Scrieți figala.toml

Codul care răspunde la cereri rămâne așa cum este. Un apel `Deno.serve(handler)` ascultă pe portul 8000, așa că indicați acest port în Figala. Setările
provin din cheia `deploy` a fișierului `deno.json` sau din configurația aplicației din panoul de control:

| Pe Deno Deploy | În `figala.toml` |
|---|---|
| Punctul de intrare (Entrypoint) | `start`, cu permisiunile scrise explicit |
| Argumentele | la sfârșitul lui `start` |
| Comanda de instalare, comanda de build | `build`; omiteți-o acolo unde cea detectată este corectă |
| Comanda pre-deploy | `predeploy` |
| Directorul aplicației | `root` |
| `Deno.cron()` | un serviciu cu `type = "cron"` |
| Prisma Postgres | `[databases.db]` cu `engine = "postgres"` |
| Deno KV | un tabel în aceeași bază de date Postgres ([pasul 3](#3-replace-deno-kv)) |
| Secrete, variabile de mediu | `figala env set KEY=value` |
| Timelines (producție, ramură, previzualizare) | mediul de producție și [previzualizări](../previews.md) pentru pull requesturi (planul Pro și cele superioare) |

Un exemplu complet, o aplicație cu o bază de date, o migrare și un job nocturn:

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

Apoi `npx figala deploy`. Pe Deno Deploy, runtime-ul are un set fix de opțiuni; aici comanda vă aparține, așa că acordați ce îi trebuie aplicației
(`--allow-read` pentru fișiere, de exemplu) și nimic altceva.

## 2. Mutați variabilele

Copiați valorile în clar din secțiunea **Environment Variables** a aplicației într-un fișier `.env`. Deno Deploy nu mai afișează un secret
după ce a fost creat: luați-le pe acestea de acolo de unde provin sau creați altele noi. Omiteți `DATABASE_URL` și valorile `PG*`, care provin din
baza de date proprie a proiectului pe Figala. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, este `set_env`. `Deno.env.get` le citește ca înainte. Codul care citește `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` sau `DENO_TIMELINE` are nevoie de o valoare definită de dumneavoastră. Ștergeți fișierul `.env` când ați terminat.

## 3. Înlocuiți Deno KV

Omiteți acest pas dacă aplicația nu apelează `Deno.openKv`. Intrările ajung într-un singur tabel Postgres, iar un modul mic îi oferă codului
apelurile pe care le folosește deja: `get`, `set` cu `expireIn`, `delete` și `list` după prefix.

`migrate.ts`, comanda pre-deploy, creează tabelul:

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

`kv.ts` înlocuiește linia `const kv = await Deno.openKv()`; importați `kv` din el:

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

Ambele importă `postgres`, așa că adăugați-l în `deno.json`: `"imports": { "postgres": "npm:postgres@^3" }`.

Ce nu acoperă: o tranzacție `atomic()` devine o tranzacție SQL (`sql.begin`), un contor devine o singură instrucțiune `update`, iar
`watch` și cozile au nevoie de o proiectare proprie. `list` sortează cheile ca text, deci numărul 10 vine înaintea lui 9.

Rândurile expirate sunt ascunse pentru cod, iar jobul nocturn din exemplu le șterge. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Copiați intrările

Implementați (deploy) aplicația o dată, pentru ca tabelul să existe. Apoi rulați acest script pe calculatorul dumneavoastră. `kv-to-postgres.ts`:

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

Tokenul de acces se creează în setările organizației pe Deno Deploy; `read` îl ține în afara istoricului shell-ului. `figala run`
îi oferă scriptului variabila `DATABASE_URL` a aplicației printr-un tunel; nimic nu trebuie deschis către internet. Scriptul afișează câte intrări a copiat și îl puteți rula
din nou: o intrare care există deja este suprascrisă. Deno KV nu comunică momentul în care expiră o intrare, așa că cele copiate rămân până când le setați sau le ștergeți.

Am rulat scriptul pe o bază de date Deno KV locală cu 305 intrări (șiruri, numere, date calendaristice, contoare, octeți); adresa de mai sus este cea
pe care Deno o documentează pentru bazele sale de date găzduite.

## 4. Copiați baza de date Postgres

Pe pagina bazei de date din Deno Deploy, copiați șirul de conectare (`DATABASE_URL`) al bazei de date de producție. Apoi, pe calculatorul dumneavoastră:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` rulează `psql` de pe calculatorul dumneavoastră pe baza de date Figala, printr-un tunel; nimic nu trebuie deschis către
internet. Comparați apoi numărul de rânduri din cele mai importante tabele: `figala db query "select count(*) from users"`.

Copia este un instantaneu: rândurile scrise ulterior în baza de date veche nu sunt preluate. Copiați o dată pentru testare și încă o dată chiar înainte de comutare, într-o
bază de date nouă.

## 5. Transformați Deno.cron într-un serviciu cron

`Deno.cron()` are nevoie de un proces care rulează. În planul gratuit, aplicația intră în repaus când nu o vizitează nimeni, așa că o programare din interiorul aplicației nu s-ar declanșa. Mutați
corpul handlerului într-un fișier propriu și atribuiți-i un serviciu, precum `cleanup` din exemplu. Programarea este în UTC, cu aceleași cinci câmpuri. `backoffSchedule` nu are
echivalent: o rulare eșuată nu se repetă până la următoarea oră programată, așa că reîncercați în interiorul scriptului dacă este important. O rulare poate dura cel mult o oră.

Planul gratuit are un singur job cron. Mai multe joburi fie împart un script, fie au nevoie de planul Pro.

## 6. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte de mutarea traficului ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, înlocuiți
înregistrările Deno Deploy cu cele afișate de Figala și ștergeți vechea înregistrare `_acme-challenge`. Linkurile către o adresă `*.deno.net` au nevoie de adresa nouă.

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **Runtime-ul Deno în sine.** Echipa Deno a promis un an de versiuni lunare cu remedieri de erori și actualizări de securitate, începând din octombrie 2026; după
  aceea încetează să îl dezvolte, iar acesta rămâne open source. Dacă doriți să renunțați la el mai târziu, o aplicație Hono rulează pe Node cu `@hono/node-server`, pe
  același serviciu.
- **O singură regiune**, Nürnberg, în Germania. Datele sunt stocate acolo; Deno KV își păstrează copia primară în Virginia de Nord.
- **Un preț fix per proiect.** Pro costă €12 pe lună fără TVA pentru cel mult 3 servicii în 1 GB de memorie, în care intră și baza de date
  ([prețuri](https://figala.dev/pricing.md)).
- **Planul gratuit** rulează un serviciu web, un job cron și o bază de date Postgres fără card, inclusiv în scop comercial; aplicația intră în repaus după 15
  minute fără cereri.
- **E-mailul** face parte din platformă: [e-mailul aplicației](../email.md) prin SMTP.

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de la Deno Deploy la Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/deno-deploy.md. Scrie
> figala.toml, înlocuiește Deno KV și Deno.cron dacă aplicația le folosește, implementează (deploy) aplicația și anunță-mă înainte de a copia date sau de a modifica DNS-ul.

<!-- /prompt -->

## Surse

Citite la 24 decembrie 2026:

- [Deno se alătură Cloudflare](https://deno.com/blog/cloudflare) (9 octombrie 2026) și anunțul din [documentația Deno Deploy](https://docs.deno.com/deploy/)
- [Builduri și configurația aplicației](https://docs.deno.com/deploy/reference/builds/)
- [Variabile de mediu și contexte](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), cu regiunile și accesul din exterior
- [Baze de date](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domenii](https://docs.deno.com/deploy/reference/domains/)
