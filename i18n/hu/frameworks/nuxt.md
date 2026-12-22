---
description: "Nuxt-app telepítése a Figalára: a kipróbált figala.toml, a futásidejű konfiguráció, adatbázis, változók, korlátok és a teendők, ha valami nem sikerül."
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Nuxt telepítése a Figalára

A Figala szerverként futtatja a Nuxt-appodat az EU-ban, opcionális PostgreSQL-adatbázissal, saját
domainekkel és e-maillel. Ezt az útmutatót a Nuxt 4.6-os verziójával ellenőriztük 2026-11-19-én.

## Telepítés

- **A mappádból:** `npx figala deploy` (a CLI a `.env*`, a `.git` és a `node_modules` nélkül csomagolja be a mappát, lefuttatja a buildet,
  és megvárja, amíg az app élesbe áll). Fiók nélkül is telepít, és kiír egy átvételi linket az apphoz.
- **GitHubról:** kösd be a repót (`figala git connect owner/name` vagy `connect_git`); a branchre érkező minden push
  telepítést indít, a Pro csomaggal pedig minden pull request saját címmel rendelkező előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye online az appot a Figalán, és add meg neki a `https://figala.dev/agents.md` címet.
- **A sablonból:** `figala templates deploy nuxt --repo my-app`.

A Figala a Railpackkel buildel: a lockfájlból felismeri az npm-et, a pnpm-et, a yarnt vagy a bunt, az `engines.node`-ból a Node-verziót,
és a `package.json` alapján lefuttatja az `install`, a `build` és a `start` lépést. Az appnak a `PORT` változó szerinti porton kell figyelnie.

## Konfiguráció

A repó gyökerében lévő opcionális `figala.toml` írja le a szolgáltatásokat, az adatbázist és a változókat. Az alábbi
a sablon kipróbált konfigurációja:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

A Nuxt a Nitro alapértelmezett `node-server` presetjével buildel; a szerver a `.output/server/index.mjs`. Beolvassa a `PORT` értékét, és minden interfészen figyel; a `HOST` opcionális (egy Nuxt-app nélküle is élesbe állt 2026-11-19-én, a sablon ennek ellenére beállítja).

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig nem kerül forgalom az új verzióra.

## Nuxt a Figalán

- **Futásidejű konfiguráció:** a `runtimeConfig` értékei futásidőben felülírhatók `NUXT_*` változókkal
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`); egy `NUXT_PUBLIC_` kezdetű változót a build is megkap.
- **Adatbázis:** add hozzá a `[databases.db]` részt (`engine = "postgres"`), és olvasd ki a `process.env.DATABASE_URL` értékét a szerverútvonalakban
  (`server/api/*`), például Drizzle-lel; a migrációk a `predeploy`-ba kerülnek.
- **A `postinstall` szkript** (`nuxt prepare`) a szokásos módon lefut a build során.

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` (MCP) segítségével; a `${{db.DATABASE_URL}}` formájú hivatkozások
  a projekt erőforrásaira mutatnak.
- Egy új változó titok (maszkolt, és többé nem jelenik meg), kivéve, ha a neve nyilvános előtaggal kezdődik (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); a nyilvános előtagú változók build közben is elérhetők, ezért ha egyet módosítasz,
  újra kell buildelni (az eredmény ezt jelzi is).

## Korlátok

- **Kérések:** egy kérés törzse legfeljebb 100 MB lehet, és a válasznak 125 másodpercen belül el kell indulnia (a Figala előtti
  perem miatt). A hosszú munkát streameld, vagy futtasd egyszeri feladatként (`figala job run`).
- **Build:** minden build 2 vCPU-t és 2 GiB memóriát kap. Egy nagyon nagy buildnek (nagy admin bundle, monorepo) elfogyhat a memóriája;
  a hibaüzenetben ilyenkor `build.oom` áll. Könnyítsd a buildet, vagy oszd fel.
- **Sandbox:** az appok gVisor alatt futnak. A nyers ICMP (ping) és az appon belüli Docker nem érhető el.
- **Memória:** a csomag memóriáján egy projekt szolgáltatásai osztoznak (ingyenes csomag: 512 MB egy appra). Egy szolgáltatás méretét a
  `figala.toml`-ban állíthatod be (`size = "1gb"`).

## Mennyi ideig tart

A sablon egy mappából körülbelül 5,5 perc alatt állt élesbe hideg buildnél (11-19).

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és a megoldást; egy ügynök az `explain_failure`-t hívja meg.
- A leggyakoribb okok: az app a `localhost`-on figyel a `0.0.0.0` helyett, hiányzik a `start` szkript, nem létezik az
  állapot-ellenőrzés útvonala, vagy hiányzik egy build közben szükséges változó.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (a legutóbbi build).
