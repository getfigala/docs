---
description: Telepíts React Router-appot (keretrendszer módban) a Figalára: a tesztelt figala.toml, adatbázis, változók, korlátok, és mi a teendő, ha nem sikerül.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# React Router (keretrendszer mód) telepítése a Figalára

A Figala szerverként futtatja a React Router-appodat az EU-ban, igény szerint PostgreSQL-adatbázissal, saját
domainekkel és e-maillel. Ezt az útmutatót a React Router 8.5-ös verziójával ellenőriztük 2026-11-19-én.

## Telepítés

- **A mappádból:** `npx figala deploy` (a CLI a `.env*`, a `.git` és a `node_modules` nélkül csomagolja be a mappát, elkészíti
  a buildet, és megvárja, amíg az app él). Fiók nélkül is telepít, és kiírja az app átvételi linkjét.
- **GitHubról:** kösd be a repót (`figala git connect owner/name` vagy `connect_git`); az ágra érkező minden push
  telepít, a Pro csomaggal pedig minden pull request saját címmel rendelkező előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye elérhetővé az appot a Figalán, és add meg neki a `https://figala.dev/agents.md` címet.
- **A sablonból:** `figala templates deploy react-router --repo my-app`.

A Figala Railpackkel készíti a buildet: a lockfájlból felismeri az npm-et, a pnpm-et, a yarnt vagy a bunt, az `engines.node` mezőből a Node-verziót,
és a `package.json` alapján futtatja az `install`, a `build` és a `start` lépést. Az appnak a `PORT` változóban megadott porton kell figyelnie.

## Konfiguráció

A repó gyökerében elhelyezett, opcionális `figala.toml` írja le a szolgáltatásokat, az adatbázist és a változókat. Az
alábbi a sablon tesztelt konfigurációja:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

A `react-router-serve ./build/server/index.js` (az alapértelmezett `start` script) kiszolgálja a szerveren renderelt útvonalakat és a kliensoldali erőforrásokat; a `PORT` és a `HOST` értékét olvassa.

Az állapot-ellenőrzésnek (`health`) 2xx kóddal kell válaszolnia, amikor az app készen áll; addig nem kerül forgalom az új verzióra.

## React Router a Figalán

- **Szerveroldali renderelés:** hagyd meg az `ssr: true` beállítást a `react-router.config.ts` fájlban; a loaderek és az actionök a Figalán futnak.
- **Útvonal az állapot-ellenőrzéshez:** egy felület nélküli erőforrás-útvonal (resource route; egy `app/routes/health.ts`, amely JSON-t visszaadó `loader` függvényt exportál)
  jó állapot-ellenőrzés; vedd fel az `app/routes.ts` fájlba.
- **Adatbázis:** add hozzá a `[databases.db]` szakaszt, és a loaderekben és az actionökben (csak szerveroldali modulokban) olvasd a `process.env.DATABASE_URL` értékét.

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP); a `${{db.DATABASE_URL}}` formájú hivatkozások a
  projekt erőforrásaira mutatnak.
- Az új változó titok (maszkolva van, és többé nem jelenik meg), kivéve, ha a neve nyilvános előtaggal kezdődik (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); a nyilvános előtagú változók build közben is elérhetők, ezért ha módosítod valamelyiket,
  új build kell (ezt az eredmény is jelzi).

## Korlátok

- **Kérések:** egy kérés törzse legfeljebb 100 MB lehet, és a válasznak 125 másodpercen belül el kell indulnia (a Figala előtt álló
  perem miatt). A hosszú munkát streameld, vagy futtasd egyszeri feladatként (`figala job run`).
- **Build:** minden build 2 vCPU-t és 2 GiB memóriát kap. Egy nagyon nagy buildnek (egy nagy admin bundle, egy monorepo) elfogyhat a memóriája;
  ilyenkor a hiba `build.oom`. Tedd könnyebbé a buildet, vagy oszd fel.
- **Sandbox:** az appok gVisor alatt futnak. Nyers ICMP (ping) és az appon belüli Docker nem érhető el.
- **Memória:** a csomag memóriáján egy projekt szolgáltatásai osztoznak (ingyenes csomag: 512 MB egy appra). Egy szolgáltatás méretét a
  `figala.toml` fájlban állíthatod be (`size = "1gb"`).

## Mennyi ideig tart

A sablon egy mappából, hideg builddel nagyjából 4 perc alatt vált élővé (11-19).

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és a javítást; az ügynök az `explain_failure` eszközt hívja meg.
- A leggyakoribb okok: az app a `0.0.0.0` helyett a `localhost` címen figyel, hiányzik a `start` script, nem létezik az
  állapot-ellenőrzés útvonala, vagy hiányzik egy build közben használt változó.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
