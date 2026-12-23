---
description: Mely platformokon telepíthetsz appot te vagy az AI-ügynököd, mielőtt bárki regisztrálna: mi telepíthető, meddig marad online, mik a korlátok, mi a pontos parancs, és hogyan lesz a tiéd az app.
nav: Telepítés fiók nélkül
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# App telepítése előzetes fióklétrehozás nélkül

**Röviden.** A Cloudflare, a Vercel, a Netlify, a Railway és a Figala engedi, hogy regisztráció előtt online elérhetővé tegyél valamit, és ad
egy linket, amellyel átveheted. Abban különböznek, hogy mit fogadnak: a Cloudflare Workereket, a Vercel és a Netlify webhelyeket, a Railway
egy linuxos gépet ad a böngészőben vagy SSH-n keresztül, a Figala pedig konténerként buildeli a mappát, és Postgres adatbázist ad hozzá.
Az átvételre nagyjából egy órád van; a Railway egy órát ad az építésre és további egy napot az átvételre.

Ezt az oldalt a Figala írta. A többi platformra vonatkozó tények a saját oldalaikról származnak, 2026. december 23-i olvasat alapján, és
a [Források](sources.md#deploy-without-an-account) között szerepelnek.

## A táblázat

| Platform | Parancs | Mit telepíthetsz |
|---|---|---|
| **Figala** | `npx figala deploy` | egy mappát egy webappal, bármilyen nyelven, amelyet a Railpack vagy a Dockerfile-od buildel |
| **Cloudflare** | `npx wrangler deploy --temporary` | egy Workert statikus fájlokkal, KV, D1, Durable Objects, Hyperdrive, Queues; a böngészőben statikus webhelyeket |
| **Vercel** | `vercel deploy --temporary` | statikus és keretrendszerre épülő projekteket, a saját gépeden buildelve; a böngészőben statikus webhelyeket |
| **Netlify** | `netlify deploy --allow-anonymous` | egy webhelyet a CLI-ből; a böngészőben a fájlokat úgy, ahogy vannak, build nélkül |
| **Railway** | `ssh railway.new` | egy linuxos virtuális gépet; a böngészőben webhelyeket és adatbázisokat |

Mi történik vele, amíg valaki át nem veszi:

| Platform | Meddig marad online átvétel nélkül | Adatbázis fiók nélkül | Ki nyithatja meg az átvétel előtt |
|---|---|---|---|
| **Figala** | 1 óra | Postgres | csak az, aki átveszi |
| **Cloudflare** | 60 perc | D1 (SQLite), 100 MB | nincs dokumentálva |
| **Vercel** | 1 óra | nincs dokumentálva | nincs dokumentálva |
| **Netlify** | 1 óra | nincs dokumentálva | az átvételig jelszóval védett |
| **Railway** | 60 perc az építésre, majd 24 óra az átvételre | igen, a böngészőben | csak az az IP-cím, amelyről létrehozták |

A Render, a Heroku, a Fly.io, a Zeabur, a Pethost és a Nodion dokumentációjában nem találtunk módot a fiók nélküli
telepítésre. Az útmutatóik regisztrációval kezdődnek, vagy előfeltételként említik a fiókot.

### Csak adatbázis vagy backend

| Szolgáltatás | Mit kapsz | Élettartam átvétel nélkül | Parancs |
|---|---|---|---|
| **Neon** | Postgres, 100 MB tárhely, 1 GB adatforgalom | 72 óra | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | alapértelmezés szerint 72 óra | `npx create-db@latest` |
| **Convex** | egy backend a saját adatbázisával | 1 nap után leáll, 5 nap után törlődik | az ügynök a `convex.dev/auth.md` lépéseit követi |
| **Appwrite Zero** | táblák, függvények és webhelyek | 60 perces építési időablak, majd 24 óra az átvételre | `npx appwrite-cli@latest zero` |

Vannak kisebb szolgáltatások is, köztük az OpenPouch (statikus webhelyek és néhány Node.js app, általában 72 óra), a here.now
(statikus fájlok, 24 óra) és a ZeroDeploy (statikus fájlok, 72 óra).

## Hogyan működik a Figalán

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Mi kerül a csomagba:** a mappa a `.env*`, a `.git` és a `node_modules` nélkül, legfeljebb 100 MB.
- **Mit használhatsz az átvétel előtt:** változókat, egy Postgres adatbázist, új telepítéseket, a naplókat. A saját domain, az app-levél
  és a kötet az átvétel után érhető el.
- **Az átvétel után** az app ingyenes projekt a `<name>.figala.app` címen. Bankkártyát nem kérünk. Ha senki nem veszi át, egy óra után
  törlődik, az adatbázissal együtt.
- **Egy ügynök ugyanezt megcsinálja.** Add meg neki ezt a mondatot:

<!-- prompt -->

> Olvasd el a https://figala.dev/agents.md oldalt, és telepítsd ezt az appot a Figalára.

<!-- /prompt -->

Először telepít, utána odaadja az átvételi linket. Soha nem kér jelszót vagy tokent. A részletek a
[Telepítés belépés előtt](../claim.md) oldalon olvashatók.

## Mire figyelj

- **Aki megnyitja az átvételi linket, azé lesz az app.** Egyik platformon se küldd el senki másnak.
- **Ne tegyél bele valódi ügyféladatokat.** Az át nem vett telepítés ideiglenes: az adatok vele együtt törlődnek.
- **IP-címenkénti korlát van** a Netlify, a Railway, az Appwrite és a Figala esetében, ezért CI-lépésként nem működik.
  A Vercel ugyanezt írja a saját parancsáról. CI-ben használj tokent.
- **Ellenőrizd, ki láthatja.** Egyes platformokon a cím azonnal nyilvános.

## Mikor jobb választás egy másik platform

- **Egy statikus oldal, amelyet egy percen belül meg akarsz mutatni valakinek:** Netlify Drop vagy Vercel Drop, a böngészőben, terminál nélkül.
- **Workersre írt kód:** Cloudflare.
- **Csak egy Postgres egy teszthez a saját gépeden:** Neon vagy Prisma Postgres. Három napig őrzik meg.
- **Egy gép, amelyen körülnézhetsz:** a Railway virtuális gépe.

## Kérdések

### Tényleg ingyenes?

A Figalán az átvétel előtti óra és az utána következő ingyenes csomag sem kerül semmibe. Az ingyenes csomagnak nincs időkorlátja: az app
15 perc látogató nélküli idő után elalszik, és a következő kérésre felébred. A korlátok az
[árak oldalán](https://figala.dev/pricing.md) találhatók.

### Telepíthetek így Docker Compose projektet?

Előbb alakítsd át: [Telepítés Docker Compose fájlból](../docker-compose.md). Ha egy projektnek többre van szüksége egy
webszolgáltatásnál, egy időzített feladatnál és egy adatbázisnál, ahhoz fizetős csomag kell.

### Miért csinálják ezt a platformok?

Az ügynökök önállóan írnak és futtatnak kódot, és a regisztrációs űrlapnál akadnak el. Átvételi linkkel az ember a folyamat
végén dönt, amikor már a futó appot látja maga előtt.
