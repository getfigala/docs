---
description: Tizenhárom Európában futó apphoszting-platform összehasonlítása a mögöttük álló cég, a szerverek tulajdonosa, a Postgres-mentések, a háttérfeladatok és az adatbázissal együtt számolt belépő ár alapján.
nav: Európai apphoszting
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Európai apphoszting-platformok összehasonlítása

**Röviden.** Ha egy adatbázist használó appnak az EU-ban kell maradnia, ezeket nézd meg: Scalingo és Clever Cloud (Franciaország), Sliplane
és Nodion (Németország), Upsun és Scaleway (Franciaország), Zerops (Csehország) és Figala (brit cég németországi
szerverekkel). Ha a szerverek nem lehetnek amerikai cég tulajdonában, először ezeket ellenőrizd: Scalingo, Clever Cloud Párizsban, Sliplane és
Hostim.dev, és kérd el tőlük az alfeldolgozók teljes listáját. A Northflank megosztott platformja a Google Cloudon és
az Azure-on fut, a Figala pedig a hálózat peremén egy amerikai cég, a Cloudflare szolgáltatását használja.

Ezt az oldalt a Figala írja. A többiekre vonatkozó tények a saját oldalaikról származnak, ezeket 2026. december 23-án olvastuk el, és
a [Források](sources.md#european-app-hosting) között soroljuk fel. A „nincs dokumentálva” azt jelenti, hogy nem találtunk róla kijelentést, ez nem egyenlő a „nem” válasszal.

## Ki üzemelteti, és kinek a szerverein

| Platform | Cég | Hol fut az appod és az adatbázisod | Kinek a szerverei | Adatfeldolgozási megállapodás |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Egyesült Királyság | Nuremberg, Németország | netcup (Németország); Cloudflare (USA) a hálózat peremén, valamint a fájlok és a mentések tárolására, az EU-s joghatósági területén | [nyilvános](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, Franciaország | Franciaország | 3DS Outscale (Franciaország) | nyilvános |
| **Clever Cloud** | Clever Cloud SAS, Franciaország | Párizs és más régiók, Európán kívül is | Párizsban saját; máshol OVHcloud, Scaleway, Ionos és mások | nyilvános |
| **Sliplane** | Sliplane GmbH, Németország | Németország, Finnország, továbbá az USA és Szingapúr | Európában Hetzner | nyilvános |
| **Nodion** | Nodion GmbH, Németország | Frankfurt, továbbá az USA és Szingapúr | Leaseweb | az irányítópulton |
| **Hostim.dev** | HOSTIM.DEV UG, Németország | Falkenstein, Németország | Hetzner | nyilvános |
| **Pethost** | Lengyelországban bejegyzett egyéni vállalkozó | az EU-ban, a hely nincs megnevezve | kérésre megnevezik | nincs dokumentálva |
| **Scaleway** (Serverless Containers) | Scaleway SAS, Franciaország | Párizs, Amszterdam, Varsó, Milánó | saját | nyilvános |
| **Upsun** | Platform.sh SAS, Franciaország | projektenként választható | AWS, Google Cloud, Azure, IBM Cloud vagy OVHcloud | nyilvános |
| **Northflank** | Northflank Ltd, Egyesült Királyság | több európai régió | Google Cloud; az ingyenes csomagnál Azure; saját felhőfiók is lehetséges | nincs dokumentálva |
| **Zerops** | Zerops s.r.o., Csehország | Prága, továbbá az USA | vshosting Prágában | nyilvános |
| **Ploi Cloud** | Ploi Cloud B.V., Hollandia | Amszterdam, Frankfurt, London, továbbá az USA | UpCloud (Finnország) | nem ellenőriztük |
| **Deploio** | Nine Internet Solutions AG, Svájc | Svájc | saját | nem ellenőriztük |

## Adatbázis, feladatok, e-mail és ár

Az ár egy soha el nem alvó, 512 MB és 1 GB közötti memóriájú appra és a legkisebb olyan felügyelt Postgresre vonatkozik, amely nem ingyenes
tesztadatbázis, egy hónapra, áfa nélkül. A Figala, a Pethost és az egyetlen árat tartalmazó sorok kivételével a listaárakból mi magunk számoltuk össze.

| Platform | Postgres-mentések | Háttérfolyamat (worker) és időzített feladat | App-levél | App és Postgres |
|---|---|---|---|---|
| **Figala** Pro | az utolsó 14 nap bármely másodpercére, az árban | igen, mindkettő | havi 2,500 az árban | 12 €, saját domainnel |
| **Scalingo** | naponta, és időpontra visszaállítás (a Starter csomagon 7 nap), az árban | igen; az ütemező konténereiért fizetni kell | nincs az árban | 21.60 € |
| **Clever Cloud** | naponta, 7 napig megőrizve; időpontra visszaállítás az ügyfélszolgálaton keresztül | igen; Docker-appokban nincs háttérfolyamat (worker) | fizetős kiegészítő (MailPace) | kb. 10.90 € |
| **Sliplane** | időpontra visszaállítás, 7 nap, az árban | háttérfolyamatok (workerek) szolgáltatásként; az időzített feladat nincs dokumentálva | nincs dokumentálva | 28 € |
| **Nodion** | külön bekapcsolható, 7 napra az adatbázis árának 20%-a | igen, mindkettő | saját relay, üzenetenként 0.00025 € | 5 €, használatalapú; 5.60 € 7 napos mentésekkel |
| **Hostim.dev** | naponta, 7 napig megőrizve; nincs időpontra visszaállítás | igen | nincs az árban | 3.50 € |
| **Pethost** | minden éjjel, 14 napig megőrizve | bármi, ami Dockerben fut; a platform saját időzített feladatai nincsenek dokumentálva | nincs az árban | 9.99 € egy gépért, amelyen az appok és az adatbázisok osztoznak |
| **Scaleway** | naponta, 7 napig megőrizve | időzített indítók (cron triggerek) | külön termék, havi 300 ingyenes | kb. 26.60 € plusz a tárhely |
| **Upsun** | naponta, alapértelmezés szerint 2 napig megőrizve | igen, mindkettő | az árban, a SendGriden keresztül | projektenként 9 €-tól, plusz az erőforrások |
| **Northflank** | óránkénti, napi vagy heti ütemezés | igen, mindkettő | nincs dokumentálva | kb. $25 |
| **Zerops** | napi, heti és havi | az időzített feladat az árban van | csak az 587-es port | használatalapú; $3.60 1 GB memóriáért és egy megosztott CPU-ért |
| **Ploi Cloud** | automatikus, a megőrzési idő nincs dokumentálva | a háttérfolyamat (worker) külön fizetős app | nem ellenőriztük | 30.66 € |
| **Deploio** | naponta | igen, mindkettő | nem ellenőriztük | 23 CHF |

A belépő árak különbségeket takarnak. A Sliplane-nél saját Postgres-konténert is futtathatsz azon a szerveren, amelyért fizetsz,
felár nélkül és felügyelt mentések nélkül. Egyetlen kis appra a Hostim.dev és a Nodion a legolcsóbb, sok kis appra a Pethost.

## Mit jelenthet az, hogy „az EU-ban”

Három külön kérdésről van szó, és egy platform mindegyikre más választ adhat:

1. **Hol tárolják az adatokat?** Az app, az adatbázis és a mentések régiója. A fenti platformok mindegyikének van helyszíne
   Európában; némelyiknél ezt a projekt létrehozásakor neked kell kiválasztanod.
2. **Melyik cég dolgozza fel?** Egy EU-n kívüli cégnek jogalapra van szüksége az adattovábbításhoz. Az EU-nak van megfelelőségi
   határozata az Egyesült Királyságra és Svájcra.
3. **Kié az alatta lévő infrastruktúra?** Egy amerikai tulajdonos akkor is kaphat utasítást egy amerikai hatóságtól, ha a
   szerver Frankfurtban van. Hogy ez számít-e, azt te döntöd el, vagy az ügyfeled.

A GDPR-nyilvántartásodhoz szükséged van az adatfeldolgozási megállapodásra és az alfeldolgozók listájára. A Figala dokumentumai nyilvánosak:
[megállapodás](https://figala.dev/legal/dpa), [alfeldolgozók](https://figala.dev/legal/subprocessors).

## Mikor melyiket válaszd

- **Ne legyen amerikai cég az adataid útjában:** kérdezd meg a Scalingót, vagy a párizsi régiójáról a Clever Cloudot. A Figala erre nem alkalmas:
  a Cloudflare áll az appok előtt, és az tárolja a mentéseket.
- **Tanúsított francia közszférás környezet:** a Scalingónál kérésre elérhető egy SecNumCloud-régió.
- **A legalacsonyabb ár egyetlen kis appra:** Hostim.dev vagy Nodion.
- **Sok kis projekt egy áron:** Pethost, egy Sliplane-szerver, vagy a Figala Studio és Agency csomagja.
- **Rögzített ár, amelyben benne van az adatbázis, a visszaállítás, az e-mail és a domain, az AI-ügynököd üzemeltetésében:** Figala.
- **Több régió, vagy egy Európán kívüli régió:** Clever Cloud, Northflank vagy Upsun.

## Kérdések

### EU-s cég a Figala?

Nem. A Figala Tech Ltd az Egyesült Királyságban van bejegyezve. Az appok, az adatbázisok és a buildek Nurembergben, Németországban futnak, a
mentések tárolása pedig az EU-ban történik.

### Melyiknek van ingyenes csomagja?

A Figala ad ilyet, időkorlát és bankkártya nélkül; az app elalszik, amikor senki sem látogatja. A Northflank ingyenes sandboxot kínál,
de ehhez kártyát kér. A Scalingo 30 napos, az Upsun 15 napos, a Hostim.dev és a Ploi Cloud 5 napos próbaidőszakot ad.

### Hogyan költözhetek át a Herokuról, a Renderről, a Railwayről vagy a Vercelről?

A lépéseket a [Költözés másik platformról](../migrate.md) oldalon találod, a [Docker Compose-átalakító](../docker-compose.md)
pedig a fájlodból írja meg a konfigurációt.
