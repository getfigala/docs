---
description: Express alkalmazás telepítése PostgreSQL-lel EU-s szerverekre: a kipróbált figala.toml, migrációk minden kiadás előtt, a proxybeállítás, a korlátok és a teendők hiba esetén.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Express (Node.js) telepítése a Figalára

A Figala folyamatosan futó Node-szerverként futtatja az Express alkalmazásodat az EU-ban, felügyelt PostgreSQL adatbázissal, saját domainekkel
és e-maillel. Ezt az útmutatót 2026-12-24-én ellenőriztük Express 5.3 és pg 8.23 verzióval, Node 24-en. Ugyanezek a lépések működnek Fastify,
Hono vagy egy egyszerű `node:http` szerver esetén is.

Az ingyenes csomag egy alkalmazást futtat saját PostgreSQL-lel, bankkártya nélkül; az alkalmazás 15 perc kérés nélküli idő után elalszik, és
a következő kérésre felébred. A Pro projektenként havi 12 €, áfa nélkül: nincs elalvás, van saját domain, és visszaállíthatsz az utolsó 14 nap bármely másodpercére
([árak](https://figala.dev/pricing.md)).

## Telepítés

- **A mappádból:** `npx figala deploy`. A CLI becsomagolja a mappát a `.env*`, a `.git` és a telepített csomagok nélkül, buildeli, és
  megvárja, amíg az alkalmazás élő lesz. Fiók nélkül is telepít, és kiír egy linket, amellyel átveheted az alkalmazást.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); az ágra küldött minden push
  telepítést indít, a Pro csomaggal pedig minden pull request saját című előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye elérhetővé az alkalmazást a Figalán, és add meg neki ezt a címet: `https://figala.dev/agents.md`.
- **A sablonból:** `figala templates deploy express --repo my-app`.

A Figala a Railpackkel buildel: a lockfile alapján felismeri az npm-et, a pnpm-et, a yarnt vagy a bunt, az `engines.node` alapján a Node verzióját,
és lefuttatja a `package.json` fájlból az `install`, a `build` (ha van) és a `start` lépést.

## Konfiguráció

A repository gyökerében lévő alábbi `figala.toml` az, amelyet mi is futtattunk:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- A `predeploy` telepítésenként egyszer fut le az új image-dzsel, mielőtt a forgalom átvált; ha hibázik, továbbra is a régi verzió
  szolgál ki. Ide tedd a migrációs eszközödet: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

Az állapot-ellenőrzésnek (`health`) 2xx válasszal kell felelnie, amikor az alkalmazás készen áll; addig nem kerül forgalom az új verzióra.
## Express a Figalán

- **Azon a porton figyelj, amelyet a Figala ad**, minden interfészen:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Nincsenek függvények, és a Pro csomagban nincs hidegindítás:** a folyamat végig fut, így a WebSocket, a szerver által küldött események (server-sent events), az időzítők és a memóriában tartott gyorsítótárak
  ugyanúgy működnek, mint a gépeden. Az ingyenes csomagban az alkalmazás 15 perc kérés nélküli idő után elalszik.
- **TypeScript:** vegyél fel egy `build` scriptet (`tsc`), és a kimenetet indítsd el (`node dist/server.js`).
- **Háttérmunka:** egy második szolgáltatás saját `start` paranccsal (például `node worker.js`) ugyanabban a `figala.toml` fájlban (a Pro
  csomagtól), vagy egy `cron` szolgáltatás.
- **A látogató címe** a `cf-connecting-ip` fejlécben van; az `x-forwarded-for` első eleme hamisítható.
- **A feltöltött fájlok** telepítés után nem maradnak meg az alkalmazás lemezén: használj [fájltárat](../storage.md) vagy kötetet.

## Környezeti változók

- A `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP) állítsd be őket; a `${{db.DATABASE_URL}}` formájú hivatkozások a
  projekt erőforrásaira mutatnak. Bővebben: [Változók és titkok](../variables.md).
- Az új változó titok (kitakarva jelenik meg, és az értéke többé nem látható), kivéve, ha a nevének nyilvános előtagja van.

## Mennyi ideig tart

A tesztalkalmazásunk 2026-12-24-én 4 perc 26 másodperc alatt jutott el a `figala deploy` parancstól az élő címig, ez volt a projekt első Node buildje.
A későbbi buildek újra felhasználják a telepített csomagokat.

## Ha hibázik

- A `figala deploy --json` visszaadja az okot és a javítást; az ügynök az `explain_failure` eszközt hívja.
- A leggyakoribb okok: az alkalmazás a `localhost` címen vagy a `PORT` helyett egy rögzített porton figyel, hiányzik a `start` script, vagy egy csomag, amelyre a
  szervernek szüksége van, csak a `devDependencies` között szerepel.
- Naplók: `figala logs --since 1h` (az alkalmazás) és `figala logs --build` (az utolsó build).
- A számok, amelyekbe minden alkalmazásnak bele kell férnie (kérésméret, buildmemória, a sandbox): [Korlátok](../limits.md).
