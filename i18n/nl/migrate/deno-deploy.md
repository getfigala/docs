---
description: Verhuis een app van Deno Deploy naar Figala voordat het in april 2027 stopt: Deno.serve zoals het is, Deno KV naar Postgres met een getest kopieerscript, Deno.cron als cronservice, variabelen, een Prisma Postgres-database en het domein.
nav: Vanaf Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Migreren vanaf Deno Deploy

Deno Deploy stopt in april 2027: op 9 oktober 2026 kondigde het Deno-team aan dat het zich aansluit bij Cloudflare en dat Deno Deploy
nog zes maanden blijft draaien. Betalende klanten krijgen van hen hulp bij een overstap naar Cloudflare Workers. Als je liever een serverproces
en `Deno.serve` houdt, is dit de weg naar Figala: de app draait in een container met dezelfde Deno-runtime.

De oude app blijft je gebruikers bedienen tot de laatste stap, dus je kunt op elk moment stoppen. Deze pagina is geschreven door Figala; wat er
over Deno Deploy staat, is op 24 december 2026 gelezen in de eigen documentatie van Deno ([bronnen](#sources)). Op dezelfde dag hebben we de voorbeeldapp van deze pagina met de bijbehorende database gedeployd
en het commando van de nachtelijke job in de container uitgevoerd.

## 1. Schrijf figala.toml

De code die verzoeken beantwoordt, blijft zoals die is. Een aanroep van `Deno.serve(handler)` luistert op poort 8000, dus geef die poort op aan Figala. De instellingen
komen uit de sleutel `deploy` van je `deno.json`, of uit de appconfiguratie in het dashboard:

| Op Deno Deploy | In `figala.toml` |
|---|---|
| Entrypoint | `start`, met de rechten uitgeschreven |
| Argumenten | aan het einde van `start` |
| Installatiecommando, buildcommando | `build`; laat het weg als het gedetecteerde commando klopt |
| Pre-deploy-commando | `predeploy` |
| App-map | `root` |
| `Deno.cron()` | een service met `type = "cron"` |
| Prisma Postgres | `[databases.db]` met `engine = "postgres"` |
| Deno KV | een tabel in dezelfde Postgres-database ([stap 3](#3-replace-deno-kv)) |
| Secrets, omgevingsvariabelen | `figala env set KEY=value` |
| Timelines (productie, branch, preview) | de productieomgeving, en [previews](../previews.md) op pull requests (Pro-abonnement en hoger) |

Een volledig voorbeeld, een app met een database, een migratie en een nachtelijke job:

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

Daarna `npx figala deploy`. Op Deno Deploy heeft de runtime een vaste set vlaggen; hier bepaal je het commando zelf, dus geef de app de rechten die die nodig heeft
(`--allow-read` voor bestanden, bijvoorbeeld) en verder niets.

## 2. Verhuis de variabelen

Kopieer de gewone waarden uit de sectie **Environment Variables** van de app naar een `.env`-bestand. Deno Deploy toont een secret niet opnieuw
nadat het is aangemaakt: haal die waarden op waar ze vandaan kwamen, of maak nieuwe aan. Laat `DATABASE_URL` en de `PG*`-waarden weg; die komen van de
eigen database van het project op Figala. Daarna:

```bash
figala env push .env
```

Elke waarde wordt als secret opgeslagen; met een agent is het `set_env`. `Deno.env.get` leest ze zoals voorheen. Code die `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` of `DENO_TIMELINE` leest, heeft een eigen waarde van jou nodig. Verwijder het `.env`-bestand als je klaar bent.

## 3. Vervang Deno KV

Sla deze stap over als de app `Deno.openKv` niet aanroept. De entries gaan naar één Postgres-tabel, en een kleine module geeft de code de
aanroepen die die al gebruikt: `get`, `set` met `expireIn`, `delete` en `list` op prefix.

`migrate.ts`, het pre-deploy-commando, maakt de tabel aan:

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

`kv.ts` vervangt de regel `const kv = await Deno.openKv()`; importeer `kv` daaruit:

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

Beide importeren `postgres`, dus voeg het toe aan `deno.json`: `"imports": { "postgres": "npm:postgres@^3" }`.

Wat dit niet dekt: een `atomic()`-transactie wordt een SQL-transactie (`sql.begin`), een teller wordt één `update`-statement, en
`watch` en queues vragen om een eigen ontwerp. `list` sorteert sleutels als tekst, dus het getal 10 komt vóór 9.

Verlopen rijen zijn niet zichtbaar voor de code, en de nachtelijke job uit het voorbeeld verwijdert ze. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Kopieer de entries

Deploy de app één keer, zodat de tabel bestaat. Voer daarna dit script uit op je computer. `kv-to-postgres.ts`:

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

Het toegangstoken maak je aan in de instellingen van de organisatie op Deno Deploy; `read` houdt het uit je shellgeschiedenis. `figala run`
geeft het script de `DATABASE_URL` van de app via een tunnel; er hoeft niets te worden opengezet naar het internet. Het script toont hoeveel entries het heeft gekopieerd, en je kunt het
opnieuw uitvoeren: een entry die er al is, wordt overschreven. Deno KV geeft niet aan wanneer een entry verloopt, dus de gekopieerde entries blijven staan tot je ze instelt of verwijdert.

We hebben het script uitgevoerd op een lokale Deno KV-database met 305 entries (strings, getallen, datums, tellers, bytes); het adres hierboven is het adres
dat Deno documenteert voor zijn gehoste databases.

## 4. Kopieer de Postgres-database

Kopieer op de pagina van de database in Deno Deploy de connection string (`DATABASE_URL`) van de productiedatabase. Daarna op je computer:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` voert de `psql` van je computer via een tunnel uit op de Figala-database; er hoeft niets te worden opengezet naar het
internet. Vergelijk daarna het aantal rijen van je belangrijkste tabellen: `figala db query "select count(*) from users"`.

De kopie is een momentopname: rijen die daarna naar de oude database worden geschreven, komen niet mee. Kopieer één keer om te testen, en nog eens vlak voor de overstap, naar een
nieuwe, lege database.

## 5. Maak van Deno.cron een cronservice

`Deno.cron()` heeft een draaiend proces nodig. Op het gratis abonnement slaapt de app als niemand die bezoekt, dus een schema binnen de app zou niet afgaan. Verplaats de
body van de handler naar een eigen bestand en geef dat een service, zoals `cleanup` in het voorbeeld. Het schema is in UTC met dezelfde vijf velden. `backoffSchedule` heeft geen
equivalent: een mislukte run wordt pas op het volgende geplande tijdstip herhaald, dus probeer het binnen het script opnieuw als het belangrijk is. Een run mag maximaal een uur duren.

Het gratis abonnement heeft één cronjob. Meer jobs delen een script, of hebben het Pro-abonnement nodig.

## 6. Controleer, en zet daarna het domein om

De app draait eerst op `<project>.figala.app`. Als daar alles werkt:

```bash
figala domains add www.example.com --migration
```

`--migration` bereidt het certificaat voor voordat het verkeer overgaat ([een live domein verhuizen](../domains.md#moving-a-live-domain-without-downtime)). Vervang bij je DNS-provider de
records van Deno Deploy door de records die Figala toont, en verwijder het oude `_acme-challenge`-record. Links naar een `*.deno.net`-adres hebben het nieuwe adres nodig.

Houd de oude app nog een paar dagen aan. Om terug te gaan, laat je het record weer naar het oude adres wijzen.

## Wat er anders is

- **De Deno-runtime zelf.** Het Deno-team heeft vanaf oktober 2026 een jaar lang maandelijkse releases met bugfixes en beveiligingsupdates beloofd; daarna
  stopt het met de ontwikkeling, en de runtime blijft open source. Als je er later van af wilt, draait een Hono-app op Node met `@hono/node-server`, op
  dezelfde service.
- **Eén regio**, Neurenberg in Duitsland. De gegevens worden daar opgeslagen; Deno KV bewaart zijn primaire kopie in Noord-Virginia.
- **Een vaste prijs per project.** Pro kost €12 per maand exclusief btw voor maximaal 3 services in 1 GB geheugen, met de database daarbij inbegrepen
  ([prijzen](https://figala.dev/pricing.md)).
- **Het gratis abonnement** draait één webservice, één cronjob en een Postgres-database zonder betaalkaart, ook voor commercieel gebruik; de app slaapt na 15
  minuten zonder verzoeken.
- **E-mail** is onderdeel van het platform: [app-e-mail](../email.md) via SMTP.

## Met een AI-agent

Plak dit in Claude Code, Codex, Cursor of een andere agent, in de repository van de app:

<!-- prompt -->

> Verhuis deze app van Deno Deploy naar Figala. Lees eerst https://figala.dev/agents.md en https://figala.dev/docs/migrate/deno-deploy.md. Schrijf
> figala.toml, vervang Deno KV en Deno.cron als de app ze gebruikt, deploy, en laat het me weten voordat je gegevens kopieert of DNS wijzigt.

<!-- /prompt -->

## Bronnen

Gelezen op 24 december 2026:

- [Deno sluit zich aan bij Cloudflare](https://deno.com/blog/cloudflare) (9 oktober 2026), en de melding in de [documentatie van Deno Deploy](https://docs.deno.com/deploy/)
- [Builds en appconfiguratie](https://docs.deno.com/deploy/reference/builds/)
- [Omgevingsvariabelen en contexten](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), met de regio's en de toegang van buitenaf
- [Databases](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domeinen](https://docs.deno.com/deploy/reference/domains/)
