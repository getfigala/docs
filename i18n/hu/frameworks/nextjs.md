---
description: Next.js app telepítése a Figalán PostgreSQL-lel és Drizzle-lel: a tesztelt figala.toml, a migrációk, a változók, a korlátok, és mi a teendő, ha a telepítés nem sikerül.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Next.js telepítése a Figalán

A Figala szerverként futtatja a Next.js appodat az EU-ban, opcionális PostgreSQL adatbázissal, saját
domainekkel és e-maillel. Ezt az útmutatót a Next.js 16.4-es verziójával ellenőriztük 2026-11-19-én.

## Telepítés

- **A mappádból:** `npx figala deploy` (a CLI a `.env*`, a `.git` és a `node_modules` nélkül csomagolja be a mappát, lefuttatja a buildet,
  és megvárja, amíg az app él). Fiók nélkül is telepít, és kiírja az app átvételi linkjét.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); a branchre küldött minden push telepít,
  a Pro csomaggal pedig minden pull request saját címmel rendelkező előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye online az appot a Figalán, és add meg neki a `https://figala.dev/agents.md` címet.
- **Sablonból:** a `figala templates deploy nextjs --repo my-app` létrehozza a repositorydat a Next.js + Drizzle sablonból.

A Figala a Railpackkel készíti a buildet: a lockfile alapján felismeri az npm-et, a pnpm-et, a yarnt vagy a bunt, az `engines.node` alapján a Node verzióját,
és lefuttatja a `package.json` `install`, `build` és `start` parancsát. Az appnak a `PORT` változóban megadott porton kell figyelnie.

## Konfiguráció

A repository gyökerében egy opcionális `figala.toml` írja le a szolgáltatásokat, az adatbázist és a változókat. Az alábbi
a sablon tesztelt konfigurációja:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

A `next start` (az alapértelmezett `start` script) a `PORT` változóban megadott porton figyel; nincs szükség `output: "standalone"` beállításra.

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig nem kerül forgalom az új verzióra.

## Next.js a Figalán

- **Server Actions és telepítések:** a Figala a `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` értékét szolgáltatásonként egyszer állítja be (minden buildben ugyanaz),
  a `NEXT_DEPLOYMENT_ID` értékét pedig buildenként, így a Server Actions a telepítések között és több példányon is működik.
- **Dinamikus renderelés:** a Next.js 16 alapértelmezetten statikusan renderel. Ha egy oldal kéréskor olvas az adatbázisból, ezt külön jeleznie kell,
  például a lekérdezés előtt egy `await connection()` hívással a `next/server` csomagból; különben a build egyszer olvassa ki az adatbázist.
- **Képek:** a `next/image` a szerveren optimalizál (a sharp segítségével); az optimalizált képek beleszámítanak az app memóriájába és
  ideiglenes tárhelyébe.
- **ISR több példánnyal:** az alapértelmezett gyorsítótár példányonként külön van. `replicas > 1` esetén (a Business csomagban az alapértelmezés 2)
  használj közös gyorsítótárat (egy Valkey szolgáltatást és egy cache handlert), vagy állítsd be a `replicas = 1` értéket.
- **Migrációk:** tedd őket a `predeploy` mezőbe (Drizzle-lel `npm run db:migrate`, Prismával `npx prisma migrate deploy`):
  telepítésenként egyszer futnak le, az új image-dzsel, a forgalom átváltása előtt; ha sikertelenek, továbbra is a régi verzió
  szolgálja ki a forgalmat.

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` (MCP) segítségével; a `${{db.DATABASE_URL}}` formájú
  hivatkozások a projekt erőforrásaira mutatnak.
- Egy új változó titok (maszkolt, és többé nem jelenik meg), kivéve, ha a neve nyilvános előtaggal kezdődik (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); a nyilvános előtagú változók build közben is elérhetők, ezért a módosításukhoz új build
  kell (az eredmény ezt jelzi is).

## Korlátok

- **Kérések:** egy kérés törzse legfeljebb 100 MB lehet, és a válasznak 125 másodpercen belül el kell indulnia (a Figala előtt álló perem miatt).
  Hosszú munkánál streameld a választ, vagy futtasd egyszeri feladatként (`figala job run`).
- **Build:** minden build 2 vCPU-t és 2 GiB memóriát kap. Egy nagyon nagy build (egy nagy admin bundle, egy monorepo) kifuthat a memóriából;
  ilyenkor a hibaüzenetben `build.oom` szerepel. Könnyíts a buildön, vagy bontsd fel.
- **Sandbox:** az appok gVisor alatt futnak. Nyers ICMP (ping) és Docker az appon belül nem érhető el.
- **Memória:** a csomag memóriáján egy projekt szolgáltatásai osztoznak (ingyenes csomag: 512 MB egy appra). Egy szolgáltatás méretét a
  `figala.toml` fájlban állíthatod be (`size = "1gb"`).

## Mennyi ideig tart

A sablon (Next.js 16 + Drizzle + PostgreSQL) egy mappából, hideg builddel 6 perc alatt lett élő (11-19); a későbbi buildek újrahasználják a gyorsítótárat.

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és a javítás módját; egy ügynök az `explain_failure`-t hívja meg.
- A leggyakoribb okok: az app a `0.0.0.0` helyett a `localhost` címen figyel, hiányzik a `start` script, az állapot-ellenőrzés útvonala
  nem létezik, vagy hiányzik egy build idejű változó.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
