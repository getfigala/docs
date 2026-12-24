---
description: SvelteKit-alkalmazás telepítése szerveroldali rendereléssel, EU-ban lévő szerverekre: adapter-node, a kipróbált figala.toml, űrlapműveletek a proxy mögött, PostgreSQL-adatbázis, korlátok és teendők, ha nem sikerül.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# SvelteKit telepítése a Figalán

A Figala Node-szerverként futtatja a SvelteKit-alkalmazásodat az EU-ban, választható PostgreSQL-adatbázissal, saját domainekkel és e-maillel.
Ezt az útmutatót 2026-11-19-én ellenőriztük SvelteKit 3.3-mal és adapter-node 6-tal, Node 24-en.

Az ingyenes csomag bankkártya nélkül futtat egy alkalmazást saját PostgreSQL-lel; az alkalmazás 15 perc kérés nélküli idő után elalszik, és
a következő kérésre felébred. A Pro projektenként havi 12 €, áfa nélkül: nincs elalvás, van saját domain, és visszaállíthatsz az elmúlt 14 nap bármely másodpercére
([árak](https://figala.dev/pricing.md)).

## Telepítés

- **A mappádból:** `npx figala deploy`. A CLI becsomagolja a mappát a `.env*`, a `.git` és a telepített csomagok nélkül, buildeli, és
  megvárja, amíg az alkalmazás élő lesz. Fiók nélkül is telepít, és kiír egy linket, amellyel átveheted az alkalmazást.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); az ágra érkező minden push
  telepítést indít, a Pro csomaggal pedig minden pull request saját című előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye elérhetővé az alkalmazást a Figalán, és add meg neki a `https://figala.dev/agents.md` címet.
- **A sablonból:** `figala templates deploy sveltekit --repo my-app`.

A Figala a Railpackkel buildel: a lockfájlból felismeri, hogy npm-et, pnpm-et, yarnt vagy bunt használsz, az `engines.node` értékéből a Node verzióját,
és lefuttatja a `package.json` fájlból az `install` és a `build` parancsot.

## Konfiguráció

A sablon ezt a `figala.toml` fájlt használja a repository gyökerében:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az alkalmazás készen áll; addig nem kerül át forgalom az új verzióra.
## SvelteKit a Figalán

- **Az adapter:** `npm i -D @sveltejs/adapter-node`, majd add át a pluginnak a `vite.config.ts` fájlban (SvelteKit 3; a
  SvelteKit 2-ben a `svelte.config.js` fájlba kerül):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  Az `adapter-auto` nem állít elő szervert a Figalához, ezért a build úgy fejeződik be, hogy nincs mit elindítani.
- **Port és cím:** a buildelt szerver beolvassa a `PORT` változót, és alapértelmezés szerint a `0.0.0.0` címen figyel; semmit sem kell beállítanod.
- **Űrlapműveletek:** az adapter-node a címet a `host` fejlécből veszi, és `https` protokollt feltételez, ami a Figala
  proxyja mögött helyes. Ha a „Cross-site POST form submissions are forbidden” hibát látod, állítsd az `ORIGIN` változót az alkalmazás teljes címére.
- **Az állapot-ellenőrzés útvonala:** egy 200-as választ adó útvonal, például `src/routes/health/+server.ts` ezzel a tartalommal:
  `export const GET = () => new Response("ok");`.
- **Adatbázis:** add hozzá a `[databases.db]` szakaszt az `engine = "postgres"` sorral, állítsd be a `DATABASE_URL = "${{db.DATABASE_URL}}"` értéket a
  `[services.web.env]` alatt, és olvasd be a szerveren. A migrációk a `predeploy` alá kerülnek.
- **Egy statikus webhelyhez** (adapter-static) nem kell szerver: telepítsd [statikus szolgáltatásként](../figala-toml.md).

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP); a `${{db.DATABASE_URL}}` formájú hivatkozások a
  projekt erőforrásaira mutatnak. Bővebben: [Változók és titkok](../variables.md).
- Az új változó titok (maszkolva van, és soha többé nem jelenik meg), kivéve, ha a nevének nyilvános előtagja van.
- A `PUBLIC_` előtagú változókat a build is megkapja, ezért ha módosítasz egyet, új build kell (az eredmény jelzi ezt).

## Mennyi ideig tart

A sablon egy mappából, hideg builddel kevesebb mint 5 perc alatt lett élő (287 másodperc, 2026-11-19); a későbbi buildek újra felhasználják a gyorsítótárat.

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és egy javítást; az ügynök az `explain_failure` eszközt hívja meg.
- A leggyakoribb okok: az adapter még mindig `adapter-auto`, hiányzik a `start` parancs, vagy nem létezik az állapot-ellenőrzés útvonala.
- Naplók: `figala logs --since 1h` (az alkalmazás) és `figala logs --build` (a legutóbbi build).
- A számok, amelyekbe minden alkalmazásnak bele kell férnie (kérésméret, buildmemória, a homokozó): [Korlátok](../limits.md).
