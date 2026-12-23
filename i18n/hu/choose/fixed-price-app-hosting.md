---
description: App hosting fix havi áron, használatalapú számlázás helyett: mi van benne az árban, mi történik a korlát felett, és mely „fix” árakhoz tartozik mégis forgalmi díj.
nav: App hosting fix áron
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# App hosting fix havi áron

**Röviden.** A Figala, a Pethost, a Sliplane és a Hostim.dev olyan áron kínál app hostingot, amely nem nő a forgalommal. A Render
és a DigitalOcean App Platform fix példányárakat ad, a keret felett forgalmi díjjal, ezért a számlájuk nőhet.
A Railway, a Vercel, a Fly.io, a Northflank és az Upsun a tényleges használatot számlázza. Fix árnál ezt a kérdést érdemes feltenni: mi történik
a korlátnál?

Ezt az oldalt a Figala írta. A többiekre vonatkozó adatok a saját oldalaikról származnak, amelyeket 2026. december 23-án olvastunk, és a
[Források](sources.md#fixed-price-app-hosting) alatt soroltunk fel. Az árak egy hónapra szólnak, áfa nélkül.

## Árak, amelyek nem nőnek

| Platform | Ár | Mit kapsz | Adatbázis | A korlátnál |
|---|---|---|---|---|
| **Figala** Pro | 12 € projektenként | legfeljebb 3 szolgáltatás 1 GB memóriával és 2 vCPU-val, egy saját domain, 2,500 e-mail, 25 GB fájl, 500 GB forgalom | Postgres, MariaDB vagy Valkey az árban, a Postgres 14 nap bármely másodpercére visszaállítható | az app lelassul vagy újraindul; 80%-nál értesítést kapsz; nincs túllépési díj |
| **Figala** Studio | 39 € | ugyanez több projektre, egy közös keretből, közülük 4 saját domainnel | az árban | ugyanaz |
| **Pethost** Starter | 9.99 € | egy gép 2 vCPU-val, 3 GB memóriával és 30 GB lemezzel, annyi projekthez, amennyi elfér rajta | ugyanazon a gépen | 100 Mbit/s napi átlag felett a gépet 100 Mbit/s-ra lassítják; nincs külön számla |
| **Sliplane** Starter szerver | 9 € | 1 vCPU, 1 GB memória, 20 GB lemez, tetszőleges számú szolgáltatás | saját konténer; felügyelt Postgres 19 €-tól | nincs kemény forgalmi korlát; 1 TB alatt „egyértelműen rendben van”, a tartós túllépést megbeszélik veled |
| **Hostim.dev** | apponként 2.50 €-tól | 1 vCPU, 1 GB memória | Postgres 256 MB-tal 0 €, 1 GB-tal 1 € | a forgalmat nem mérik; a feltételek túlzott használat esetén megengedik a felfüggesztést, számadat nélkül |
| **Coolify Cloud** | $5 két szerverre | a vezérlőpult; a szervereket te hozod | a saját szervereden | a saját szervered szabályai |

## Fix ár, a keret felett díjjal

| Platform | Ár | Benne foglalt forgalom | Felette |
|---|---|---|---|
| **Render** | $7 egy 512 MB-os appért; Postgres $6-tól | 5 GB a Hobby, 25 GB a Pro csomagban | $0.15 GB-onként |
| **DigitalOcean App Platform** | $5 egy 512 MiB-os appért; fejlesztői adatbázis $7-ért, felügyelt adatbázis $15-tól | 50 GiB | $0.02 GiB-onként |
| **Dokploy Cloud** Hobby | $19.99 szerverrel együtt | 2 TB | $0.03 GB-onként |

A **Heroku** a kettő között van: egy Basic dyno ára $7, egy Essential-0 Postgresé $5, a forgalomra pedig apponként 2 TB-os puha korlát
vonatkozik; GB-onkénti díjat nem találtunk. A **Hostinger** havi $3.99-tól kínál webappokat, ha 48 hónapot előre kifizetsz, a megújítás ára
$16.99; az adatbázis MySQL.

## A három kérdés

1. **Nőhet magától a számla?** A szokásos tételek a forgalom, a buildpercek, a tárhely és az e-mailek. A Figalán egyik sem
   növelheti: a nagyobb csomagról vagy a kiegészítőről mindig te döntesz, a fizetési oldalon.
2. **Mit csinál az app a korlátnál?** Lelassulhat, újraindulhat, hibával válaszolhat, vagy felfüggeszthetik. Mindegyikről
   jobb a forgalmas nap előtt tudni.
3. **Mi nincs benne az árban?** Add hozzá az adatbázist, a mentéseit, egy második szolgáltatást, az e-mailt és a saját domaint, és
   ezt az összeget hasonlítsd össze. A [Mennyibe kerül egy kis SaaS hostingja](small-saas-hosting-cost.md) című oldal egy konkrét terhelésre számolja ki ezt.

## Fix ár és AI-ügynökök

Az appodon dolgozó ügynök gyakran telepít, és önállóan is indíthat szolgáltatásokat. Használatalapú számlázásnál minden lépés kerül
valamibe, és ezt később látod. Fix árnál az ügynök elérhet egy korlátot, nagyobb számlát viszont nem okozhat. A Figalán az ügynök egyetlen
eszköze sem tud fizetni vagy csomagot váltani: az ügynök megadja neked a fizetési linket, és te döntesz.

## Mikor jobb a használatalapú számlázás

- **Az appod naponta néhány percet fut:** percekért fizetsz. A Figala ingyenes csomagja egy másik megoldás: az app alszik, amikor senki
  sem látogatja, és nem kerül semmibe.
- **A terhelésednek magas csúcsai vannak:** a használatalapú platformok maguktól adnak hozzá gépeket. Fix csomagnál a csúcshoz szükséges
  memóriát veszed meg.
- **Egynél több régióra van szükséged.** A Figalának egy régiója van.

## Kérdések

### Lassítja a Figala a forgalmat?

Nem. Fizetős csomagnál a havi forgalom irányadó érték: 80%-nál értesítést kapsz, és ha tartósan túlléped, felvesszük veled a kapcsolatot, és
megfelelő csomagot javaslunk. Nincs külön díj, és nincs automatikus lassítás. Az ingyenes csomagban ez 10 GB-os kemény korlát:
felette az app a hónap végéig egy tájékoztató oldalt mutat.

### Appra vagy fiókra szól az ár?

A Free, a Pro és a Business csomagban projektre: a web, a háttérfolyamat (worker), az időzített feladat, az adatbázis, a fájlok és az e-mail együtt. A Studio és az Agency
egyetlen ár az egész szervezetre.

### Benne van az áfa az árban?

Nem. Az oldalon szereplő összes ár nettó. Az érvényes közösségi adószámmal rendelkező EU-s cég a Figalán a nettó árat fizeti;
magánszemélynek a fizetési oldal a megrendelés előtt az áfát is tartalmazó végösszeget mutatja.
