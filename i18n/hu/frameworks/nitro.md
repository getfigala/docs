---
description: Nitro szerver telepítése a Figala platformra: a tesztelt figala.toml, adatbázis, változók, korlátok, és mi a teendő, ha nem sikerül.
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Nitro telepítése a Figala platformra

A Figala szerverként futtatja a Nitro appodat az EU-ban, opcionális PostgreSQL-adatbázissal, saját
domainekkel és e-maillel. Ezt az útmutatót a Nitro 2.13-mal ellenőriztük 2026-11-19-én.

## Telepítés

- **A mappádból:** `npx figala deploy` (a CLI a `.env*`, `.git` és `node_modules` nélkül csomagolja be a mappát, buildel,
  és megvárja, amíg az app él). Fiók nélkül is telepít, és kiír egy átvételi linket az apphoz.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); az ágra érkező minden push
  telepít, a Pro csomaggal pedig minden pull request saját címmel rendelkező előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye elérhetővé az appot a Figala platformon, és add meg neki a `https://figala.dev/agents.md` címet.
- **A sablonból:** `figala templates deploy nitro --repo my-app`.

A Figala Railpackkel buildel: a lockfile alapján felismeri az npm-et, a pnpm-et, a yarnt vagy a bunt, az `engines.node`
alapján a Node-verziót, és a `package.json` alapján futtatja az `install`, `build` és `start` lépést. Az appnak a `PORT` változó szerinti porton kell figyelnie.

## Konfiguráció

A repository gyökerében egy opcionális `figala.toml` írja le a szolgáltatásokat, az adatbázist és a változókat. Az
alábbi a sablon tesztelt konfigurációja:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Preset nélkül a Nitro `node-server` célra buildel; a szerver a `.output/server/index.mjs`. Beolvassa a `PORT` értékét, és minden interfészen figyel; a `HOST` opcionális (mérve: 2026-11-19).

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig nem kerül forgalom az új verzióra.

## Nitro a Figala platformon

- **Nincs szükség Figala presetre:** a Figala az alapértelmezett `node-server` kimenetet futtatja.
- **Tárolás:** a Nitro `useStorage()` tárolója az alapértelmezett memória-driverrel példányonként különálló, és újraindításkor
  elvész. A tartós adatokhoz használd a projekt adatbázisát (`DATABASE_URL`), a fájltárat (`[buckets.<name>]` a `figala.toml` fájlban, az `S3_*`
  változók) vagy egy Valkey-szolgáltatást.
- **Ütemezett feladatok:** ha egynél több példány fut (Business csomagon egy webszolgáltatás alapértelmezés szerint 2 példányban fut),
  a Nitro folyamaton belüli ütemezője helyett inkább egy Figala cron-szolgáltatást használj (`type = "cron"`, `schedule`, `command`).

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` (MCP) eszközzel; a `${{db.DATABASE_URL}}` típusú hivatkozások a
  projekt erőforrásaira mutatnak.
- Az új változó titok (maszkolva van, és többé nem jelenik meg), kivéve, ha a neve nyilvános előtaggal kezdődik (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); a nyilvános előtagú változók build közben is elérhetők, ezért egy ilyen módosítása
  új buildet igényel (az eredmény ezt jelzi).

## Korlátok

- **Kérések:** egy kérés törzse legfeljebb 100 MB lehet, és a válasznak 125 másodpercen belül el kell indulnia (ezt a Figala
  előtti perem szabja meg). A hosszú munkát streameld, vagy futtasd egyszeri feladatként (`figala job run`).
- **Build:** minden build 2 vCPU-t és 2 GiB memóriát kap. Egy nagyon nagy build (egy nagy admin bundle, egy monorepo) kifogyhat a memóriából;
  ilyenkor a hibában `build.oom` szerepel. Tedd könnyebbé a buildet, vagy oszd fel.
- **Sandbox:** az appok gVisor alatt futnak. A nyers ICMP (ping) és az appon belüli Docker nem érhető el.
- **Memória:** a csomag memóriáján egy projekt szolgáltatásai osztoznak (ingyenes csomag: 512 MB egy apphoz). Egy szolgáltatás méretét a
  `figala.toml` fájlban állíthatod be (`size = "1gb"`).

## Mennyi ideig tart

A sablon egy mappából, hideg builddel körülbelül 4,5 perc alatt lett élő (11-19).

## Ha nem sikerül

- A `figala deploy --json` visszaadja a hiba okát és a javítás módját; az ügynök az `explain_failure` eszközt hívja meg.
- A leggyakoribb okok: az app a `localhost` címen figyel a `0.0.0.0` helyett, hiányzik a `start` szkript, az
  állapot-ellenőrzés útvonala nem létezik, vagy hiányzik egy build közben szükséges változó.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
