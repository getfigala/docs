---
description: Üzemeltesd magad a Lovable-lel készült appodat: mit vihetsz magaddal a Lovable-ből, mi változik a régebbi React és Vite appoknál és az újabb TanStack Start appoknál, és mi történik a Supabase-szel.
nav: Lovable-app üzemeltetése
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Üzemeltesd magad a Lovable-lel készült appodat

**Röviden.** A Lovable-app kódja és adatai a tieid, és a Lovable dokumentálja, hogyan futtathatod őket máshol. Először szinkronizáld a projektet
a GitHubra. Egy régebbi React és Vite app statikus fájlok mappája, ezt bármelyik statikus tárhely kiszolgálja; egy újabb TanStack Start apphoz
olyan tárhely kell, amely Node-ot futtat. A munkát a backend kérdése adja: megtartod a Supabase-t, vagy átviszed a táblákat egy sima Postgresbe,
és egy kis szervert teszel elé. Egy ügynök bármelyiket el tudja végezni egyetlen mondat alapján.

Ezt az oldalt a Figala írta. A Lovable-ről szóló tények a Lovable dokumentációjából származnak, 2026. december 23-i állapot szerint, és a
[Források](sources.md#host-a-lovable-app) között vannak felsorolva.

## Milyen fajta appod van

| | Régebbi appok | Újabb appok |
|---|---|---|
| Keretrendszer | React és Vite | TanStack Start |
| A build eredménye | statikus fájlok a `dist/` mappában | egy szerver és statikus fájlok |
| Hol futhat | bármelyik statikus tárhelyen vagy CDN-en | olyan tárhelyen, amely Node-szervert vagy konténert futtat |
| Miről ismered fel | a `package.json` fájlban van `vite`, és nincs `@tanstack/react-start` | a `package.json` fájlban van `@tanstack/react-start` |

## A költöztetés két módja

**Csak az app.** A Supabase vagy a Lovable beépített backendje ott marad, ahol van. A tárhelyet, a domaint és a telepítéseket költözteted.
Ez gyors: a buildnek ugyanazok a `VITE_` változók kellenek, mint korábban.

**Az app és az adatok.** A táblák egy olyan Postgresbe kerülnek, amely a te kezedben van, és az app a saját szerverén keresztül olvassa őket. Ez több munka,
mert sok Lovable-appban a böngésző közvetlenül a Supabase-szel kommunikál. Ezeket a részeket kell kiváltani:

| A Lovable-appban | Supabase nélkül |
|---|---|
| `supabase.from("todos").select()` a böngészőben | a szervered egyik útvonala, amely lefuttatja a lekérdezést |
| Sorszintű biztonság (row-level security) mint egyetlen védelem | a belépett felhasználó ellenőrzése ebben az útvonalban |
| Supabase Auth | egy beléptető könyvtár az appodban, például a Better Auth |
| Supabase Storage | fájltár S3-klienssel |
| Edge functionök | a szerver útvonalai |
| `supabase/migrations` | ugyanaz az SQL, az `auth.` és a `storage.` részek nélkül |

Ha az appod együtt használja az Authot, a Storage-ot, a Realtime-ot és az edge functionöket, kevesebb munka a Supabase-nél maradni, és az jó
termék. Akkor költöztesd az adatokat, ha a táblákra van szükséged, vagy ha mindennek egyetlen EU-s szolgáltatónál kell lennie.

## Mennyibe kerül

| | Havi ár |
|---|---|
| **Figala** Free | 0 €: az app és egy Postgres napi mentésekkel, a `<name>.figala.app` címen; alszik, amikor senki sem látogatja |
| **Figala** Pro | 12 € áfa nélkül: saját domain, mindig ébren van, Postgres visszaállítással 14 nap bármelyik másodpercére, e-mail-küldés az appból |
| **Statikus tárhely** régebbi apphoz | gyakran ingyenes; a backend külön van |

## Bízd a költöztetést egy ügynökre

Klónozd a repository-t, amelybe a Lovable szinkronizál, nyisd meg a Claude Code-ban, a Cursorban vagy a Codexben, és add meg az alábbiak egyikét:

<!-- prompt -->

> Olvasd el a https://figala.dev/agents.md oldalt, és tedd elérhetővé ezt az appot a Figalán. A Supabase-t hagyd úgy, ahogy van.

<!-- /prompt -->

<!-- prompt -->

> Olvasd el a https://figala.dev/agents.md oldalt, és tedd elérhetővé ezt az appot a Figalán. Költöztesd át a táblákat a Supabase-ből egy Figala
> Postgres-adatbázisba, és mondd el, mi használta még a Supabase-t.

<!-- /prompt -->

A másodikat négyszer mértük le a Claude Code-dal, egy kis teendőlista-appon (React, Vite, egy tábla a `supabase/migrations` mappában).
Minden futás végén elérhető volt az app, és a tábla a Figala Postgresben volt. 8 és 14 perc közötti ideig tartott, és az egyetlen lépés,
amelyhez ember kellett, a belépési link volt. Az ügynök írt egy kis Node-szervert a fájlokhoz és a lekérdezésekhez, és átírta a migrációt.
Egy belépést és fájlfeltöltést is tartalmazó app tovább tart, és tesztelned kell.

## Kézzel

1. A Lovable-ben kösd be a projektet a GitHubra, és klónozd a repository-t.
2. Futtasd a saját gépeden: `npm ci`, `npm run build`. Ha ez hibára fut, minden tárhelyen hibára fut.
3. Telepítsd a mappát: `npx figala deploy`. 2026. december 23-án mindkét fajtát kipróbáltuk, konfiguráció nélkül: a Vite-appot a Figala
   buildelte és statikus oldalként szolgálta ki, az új TanStack Start app a saját Node-szerverén futott.
4. Állítsd be a buildhez szükséges változókat, `figala env set VITE_SUPABASE_URL=…`, és telepíts újra: a `VITE_` változók
   a build során íródnak bele a fájlokba.
5. Az adatok áthozásához másold át a Postgres-adatbázist a [Költözés másik platformról](../migrate.md) oldalon leírt módon.
6. A Supabase-ben add hozzá az új címet az engedélyezett átirányítási címekhez, különben a belépés a régi címre visz vissza.
7. Amikor minden működik, költöztesd át [a domaint](../domains.md).

## Szerkeszthetem továbbra is a Lovable-ben?

Igen, ha csak az appot költöztetted: a Lovable továbbra is szinkronizál a GitHubra, és a Figala a bekötött repository minden pusholását telepíti.
Ha kiváltottad a Supabase-t, kódoló ügynökkel folytasd. A Lovable a saját backendjéhez írna új kódot.

## Kérdések

### Titok a `VITE_SUPABASE_ANON_KEY`?

Nem, ennek a böngészőben van a helye. Az adatokat a minden táblán beállított sorszintű biztonság védi. A `service_role` kulcs
titok, és soha nem kerülhet `VITE_` változóba.

### A Bolttal és a v0-val is működik?

Ugyanezek a lépések működnek minden olyan projektnél, amelyben van `package.json`. A Figala költöztetési jelentése a Lovable- és Bolt-projektekben
a Supabase-klienst keresi, másokban a Vercel saját csomagjait.

### Újra kell regisztrálniuk a felhasználóimnak?

Ha megtartod a Supabase Authot, nem. Ha lecseréled, tervezd meg a váltást: a jelszóhasheket csak akkor lehet átvinni, ha az új könyvtár ugyanazt a
formátumot elfogadja.
