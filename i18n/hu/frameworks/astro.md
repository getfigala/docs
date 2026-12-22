---
description: Telepíts egy Astro-oldalt szerveroldali rendereléssel a Figalára: a Node-adapter, a HOST, a tesztelt figala.toml, a korlátok, és mi a teendő, ha nem sikerül.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Astro (szerveroldali renderelés) telepítése a Figalára

A Figala szerverként futtatja az Astro-appodat az EU-ban, opcionális PostgreSQL-adatbázissal, saját
domainekkel és e-maillel. Ezt az útmutatót az Astro 7.4-es verziójával ellenőriztük 2026-11-19-én.

## Telepítés

- **A mappádból:** `npx figala deploy` (a CLI becsomagolja a mappát a `.env*`, a `.git` és a `node_modules` nélkül, elkészíti
  a buildet, és megvárja, amíg az app él). Fiók nélkül is telepít, és kiírja az app átvételi linkjét.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); az ágra küldött minden push
  telepít, a Pro csomaggal pedig minden pull request saját címmel rendelkező előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye online az appot a Figalán, és add meg neki a `https://figala.dev/agents.md` címet.
- **A sablonból:** `figala templates deploy astro --repo my-app`.

A Figala a Railpack segítségével készíti a buildet: a lockfájlból felismeri az npm-et, a pnpm-et, a yarnt vagy a bunt, az `engines.node` mezőből a Node-verziót,
és a `package.json` alapján futtatja az `install`, a `build` és a `start` lépést. Az appnak a `PORT` változóban megadott porton kell figyelnie.

## Konfiguráció

A repository gyökerében egy opcionális `figala.toml` írja le a szolgáltatásokat, az adatbázist és a változókat. Az
alábbi a sablon tesztelt konfigurációja:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Az `output: 'server'` beállítással és `standalone` módú `@astrojs/node` adapterrel a szerver a `dist/server/entry.mjs`; ez a `PORT` és a `HOST` értékét olvassa. Állítsd be: `HOST = "0.0.0.0"` (különben a standalone szerver az `astro.config.mjs` fájlban megadott hoszton figyel, amely alapértelmezés szerint nem érhető el a konténeren kívülről).

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig az új verzió nem kap forgalmat.

## Astro a Figalán

- **Az adapter:** `@astrojs/node` `mode: 'standalone'` beállítással (lásd az `astro.config.mjs` fájlt); ez az útmutató a szerveroldali
  renderelést tárgyalja.
- **Változók:** a `PUBLIC_` előtagú változókat a build kapja meg; a többit futásidőben olvassa a szerver
  (a szerverkódban `import.meta.env` / `process.env`).
- **Adatbázis:** add hozzá a `[databases.db]` szakaszt, és olvasd a `process.env.DATABASE_URL` értékét a szerveroldali végpontokban és a szerverszigetekben.

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` (MCP) segítségével; a `${{db.DATABASE_URL}}` típusú hivatkozások a
  projekt erőforrásaira mutatnak.
- Az új változó titok (maszkolva van, és soha többé nem jelenik meg), kivéve, ha a neve nyilvános előtaggal kezdődik (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); a nyilvános előtagú változók build közben is elérhetők, ezért ha egyet módosítasz,
  új build kell (ezt az eredmény is jelzi).

## Korlátok

- **Kérések:** egy kérés törzse legfeljebb 100 MB lehet, és a válasznak 125 másodpercen belül el kell indulnia (a Figala előtti
  perem miatt). Hosszú munkánál streameld a választ, vagy futtasd egyszeri feladatként (`figala job run`).
- **Build:** minden build 2 vCPU-t és 2 GiB memóriát kap. Egy nagyon nagy buildnek (nagy admin bundle, monorepo) elfogyhat a memóriája;
  ilyenkor a hibaüzenetben `build.oom` szerepel. Tedd könnyebbé a buildet, vagy bontsd fel.
- **Sandbox:** az appok gVisor alatt futnak. A nyers ICMP (ping) és az appon belüli Docker nem érhető el.
- **Memória:** a csomag memóriáján egy projekt szolgáltatásai osztoznak (ingyenes csomag: 512 MB egy apphoz). Egy szolgáltatás méretét a
  `figala.toml` fájlban állítsd be (`size = "1gb"`).

## Mennyi ideig tart

A sablon egy mappából, hideg builddel körülbelül 4.5 perc alatt lett élő (11-19).

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és a javítást; egy ügynök az `explain_failure`-t hívja meg.
- A leggyakoribb okok: az app a `localhost` címen figyel a `0.0.0.0` helyett, hiányzik a `start` szkript, nem létezik az
  állapot-ellenőrzés útvonala, vagy hiányzik egy build közben szükséges változó.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
