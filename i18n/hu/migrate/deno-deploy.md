---
description: Egy app átköltöztetése a Deno Deployról a Figalára, mielőtt a Deno Deploy 2027 áprilisában leáll: a Deno.serve változatlanul, a Deno KV Postgresbe egy kipróbált másolószkripttel, a Deno.cron időzített szolgáltatásként, a változók, egy Prisma Postgres-adatbázis és a domain.
nav: Deno Deployról
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Költözés a Deno Deployról

A Deno Deploy 2027 áprilisában leáll: 2026. október 9-én a Deno csapata bejelentette, hogy csatlakozik a Cloudflare-hez, és hogy a Deno Deploy
még hat hónapig működik. A fizető ügyfeleknek ők segítenek a Cloudflare Workersre való átállásban. Ha inkább megtartanád a szerverfolyamatot
és a `Deno.serve` hívást, ez az út vezet a Figalára: az app egy konténerben fut, ugyanazzal a Deno futtatókörnyezettel.

A régi app az utolsó lépésig kiszolgálja a felhasználóidat, így bármelyik ponton megállhatsz. Ezt az oldalt a Figala írta; amit a Deno Deployról
állít, azt 2026. december 24-én olvastuk a Deno saját dokumentációjában ([források](#sources)). Ugyanezen a napon telepítettük az oldal példaappját az adatbázisával együtt,
és lefuttattuk a konténerben az éjszakai feladatának parancsát.

## 1. Írd meg a figala.toml fájlt

A kéréseket megválaszoló kód marad, ahogy van. A `Deno.serve(handler)` hívás a 8000-es porton figyel, ezért ezt a portot add meg a Figalának. A beállítások
a `deno.json` fájlod `deploy` kulcsából vagy az irányítópulton lévő appkonfigurációból származnak:

| A Deno Deployon | A `figala.toml` fájlban |
|---|---|
| Entrypoint | `start`, a jogosultságokkal együtt kiírva |
| Arguments | a `start` végén |
| Install command, Build command | `build`; hagyd ki, ha a felismert parancs megfelelő |
| Pre-deploy command | `predeploy` |
| App directory | `root` |
| `Deno.cron()` | egy szolgáltatás `type = "cron"` beállítással |
| Prisma Postgres | `[databases.db]`, `engine = "postgres"` beállítással |
| Deno KV | egy tábla ugyanabban a Postgres-adatbázisban ([3. lépés](#3-replace-deno-kv)) |
| Titkok, környezeti változók | `figala env set KEY=value` |
| Timeline-ok (éles, ág, előnézet) | az éles környezet, és [előnézetek](../previews.md) a pull requestekhez (a Pro csomagtól felfelé) |

Egy teljes példa, egy app adatbázissal, migrációval és éjszakai feladattal:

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

Ezután jöhet az `npx figala deploy`. A Deno Deployon a futtatókörnyezet rögzített kapcsolókészlettel működik; itt te írod a parancsot, ezért azt engedélyezd, amire az appnak szüksége van
(például fájlokhoz az `--allow-read` kapcsolót), és semmi mást.

## 2. Vidd át a változókat

A sima értékeket másold ki az app **Environment Variables** szakaszából egy `.env` fájlba. A Deno Deploy a titkokat a létrehozásuk után
nem mutatja meg újra: ezeket vedd onnan, ahonnan eredetileg származnak, vagy hozz létre újakat. Hagyd ki a `DATABASE_URL` és a `PG*` értékeket, ezek a Figalán
a projekt saját adatbázisából jönnek. Ezután:

```bash
figala env push .env
```

Minden érték titokként tárolódik; ügynökkel ez a `set_env`. A `Deno.env.get` ugyanúgy olvassa őket, mint eddig. Ha a kód a `DENO_DEPLOY`,
a `DENO_DEPLOYMENT_ID` vagy a `DENO_TIMELINE` változót olvassa, ahhoz saját értéket kell megadnod. Ha kész vagy, töröld a `.env` fájlt.

## 3. Váltsd ki a Deno KV-t

Hagyd ki ezt a lépést, ha az app nem hívja a `Deno.openKv` függvényt. A bejegyzések egyetlen Postgres-táblába kerülnek, és egy kis modul biztosítja a kódnak
a már használt hívásokat: `get`, `set` az `expireIn` opcióval, `delete` és `list` előtag szerint.

A táblát a `migrate.ts`, a telepítés előtti parancs hozza létre:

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

A `kv.ts` a `const kv = await Deno.openKv()` sor helyére lép; importáld belőle a `kv` objektumot:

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

Mindkettő importálja a `postgres` modult, ezért vedd fel a `deno.json` fájlba: `"imports": { "postgres": "npm:postgres@^3" }`.

Amire nem terjed ki: az `atomic()` tranzakcióból SQL-tranzakció lesz (`sql.begin`), a számlálóból egyetlen `update` utasítás,
a `watch` és a várólisták pedig saját megoldást igényelnek. A `list` szövegként rendezi a kulcsokat, így a 10-es szám a 9 elé kerül.

A lejárt sorokat a kód nem látja, és a példa éjszakai feladata törli őket. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Másold át a bejegyzéseket

Telepítsd egyszer az appot, hogy a tábla létezzen. Ezután futtasd ezt a szkriptet a saját gépeden. `kv-to-postgres.ts`:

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

A hozzáférési tokent a Deno Deployon, a szervezet beállításaiban hozhatod létre; a `read` miatt nem kerül be a shell előzményeibe. A `figala run`
egy alagúton keresztül adja át a szkriptnek az app `DATABASE_URL` értékét; semmit nem kell megnyitni az internet felé. A szkript kiírja, hány bejegyzést másolt át, és újra
is futtathatod: a már meglévő bejegyzést felülírja. A Deno KV nem közli, mikor jár le egy bejegyzés, ezért az átmásoltak megmaradnak, amíg új értéket nem adsz nekik, vagy nem törlöd őket.

A szkriptet egy helyi Deno KV-adatbázison futtattuk le 305 bejegyzéssel (karakterláncok, számok, dátumok, számlálók, bájtok); a fenti cím az,
amelyet a Deno a nála futó adatbázisokhoz dokumentál.

## 4. Másold át a Postgres-adatbázist

A Deno Deployon az adatbázis oldalán másold ki az éles adatbázis kapcsolati karakterláncát (`DATABASE_URL`). Ezután a saját gépeden:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

A `figala db shell` a gépeden lévő `psql` programot futtatja a Figala-adatbázison egy alagúton keresztül; semmit nem kell megnyitni az
internet felé. Utána hasonlítsd össze a legfontosabb tábláid sorainak számát: `figala db query "select count(*) from users"`.

A másolat egy pillanatkép: a régi adatbázisba utána írt sorok már nem kerülnek át. Másolj egyszer a teszteléshez, majd közvetlenül az átállás előtt még egyszer,
egy friss adatbázisba.

## 5. Alakítsd a Deno.cron hívást időzített szolgáltatássá

A `Deno.cron()` hívásnak futó folyamatra van szüksége. Az ingyenes csomagban az app elalszik, ha senki sem látogatja, így az appon belüli ütemezés nem indulna el. Tedd
a kezelőfüggvény törzsét külön fájlba, és adj hozzá egy szolgáltatást, ahogy a példában a `cleanup` is működik. Az ütemezés UTC szerinti, ugyanazzal az öt mezővel. A `backoffSchedule` opciónak nincs
megfelelője: a sikertelen futás a következő időpontjáig nem ismétlődik meg, ezért ha ez számít, a szkripten belül próbálkozz újra. Egy futás legfeljebb egy óráig tarthat.

Az ingyenes csomagban egy időzített feladat van. Több feladat vagy közös szkripten osztozik, vagy a Pro csomagot igényli.

## 6. Ellenőrizd, aztán állítsd át a domaint

Az app először a `<project>.figala.app` címen fut. Ha ott minden működik:

```bash
figala domains add www.example.com --migration
```

A `--migration` már a forgalom átállása előtt előkészíti a tanúsítványt ([élő domain átköltöztetése](../domains.md#moving-a-live-domain-without-downtime)). A DNS-szolgáltatódnál cseréld le
a Deno Deploy rekordjait azokra, amelyeket a Figala kiír, és töröld a régi `_acme-challenge` rekordot. A `*.deno.net` címre mutató linkeket az új címre kell átírni.

Tartsd meg a régi appot még néhány napig. Ha vissza akarsz térni, irányítsd a rekordot újra a régi címre.

## Miben más

- **Maga a Deno futtatókörnyezet.** A Deno csapata 2026 októberétől egy évig havi kiadásokat ígért hibajavításokkal és biztonsági frissítésekkel;
  utána abbahagyják a fejlesztését, és nyílt forráskódú marad. Ha később el akarod hagyni, egy Hono app a `@hono/node-server` segítségével Node-on is fut,
  ugyanazon a szolgáltatáson.
- **Egyetlen régió**, a németországi Nürnberg. Az adatokat ott tároljuk; a Deno KV az elsődleges példányt Észak-Virginiában tartja.
- **Projektenként fix ár.** A Pro havi €12 áfa nélkül, legfeljebb 3 szolgáltatásra 1 GB memóriában, az adatbázissal együtt
  ([árak](https://figala.dev/pricing.md)).
- **Az ingyenes csomag** egy webszolgáltatást, egy időzített feladatot és egy Postgres-adatbázist futtat bankkártya nélkül, üzleti célra is; az app 15
  perc kérés nélküli idő után elalszik.
- **Az e-mail** a platform része: [app-levél](../email.md) SMTP-n keresztül.

## AI-ügynökkel

Illeszd be ezt a Claude Code-ba, a Codexbe, a Cursorba vagy egy másik ügynökbe, az app repositoryjában:

<!-- prompt -->

> Költöztesd át ezt az appot a Deno Deployról a Figalára. Először olvasd el ezeket: https://figala.dev/agents.md és https://figala.dev/docs/migrate/deno-deploy.md. Írd meg
> a figala.toml fájlt, váltsd ki a Deno KV-t és a Deno.cron hívást, ha az app használja őket, telepítsd az appot, és szólj, mielőtt adatokat másolsz vagy a DNS-t módosítod.

<!-- /prompt -->

## Források

2026. december 24-én olvastuk:

- [A Deno csatlakozik a Cloudflare-hez](https://deno.com/blog/cloudflare) (2026. október 9.), és a közlemény a [Deno Deploy dokumentációjában](https://docs.deno.com/deploy/)
- [Buildek és appkonfiguráció](https://docs.deno.com/deploy/reference/builds/)
- [Környezeti változók és kontextusok](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), a régiókkal és a kívülről való hozzáféréssel
- [Adatbázisok](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domainek](https://docs.deno.com/deploy/reference/domains/)
