---
description: Egy kis SaaS (web, worker, óránkénti időzített feladat, Postgres időpontra visszaállítással, fájlok, 2,000 e-mail) ára hét hosztingplatformon, tételenként, valamint a legolcsóbb Postgres-csomagok időpontra visszaállítással.
nav: Mennyibe kerül egy kis SaaS
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Mennyibe kerül egy kis SaaS hosztolása

**Röviden.** Egy webszolgáltatásra, egy háttérfolyamatra (worker), egy óránkénti időzített feladatra, egy Postgresre időpontra visszaállítással, néhány fájlra és havi 2,000
e-mailre a Figala Pro csomagján 12 €-t számolunk, saját szerveren Coolifyjal 15 €-t, a Railwayen 20 és 31 € közötti összeget, a Fly.io-n 43 €-t, a Renderen
48 €-t, a Herokun 60 €-t, a Vercelen Neonnal pedig 75 és 143 € közötti összeget. Általában a visszaállítható adatbázis a legnagyobb tétel. Az e-mail a
Figalánál benne van az árban, a többieknél külön költség.

Ezt az oldalt a Figala írja. A számítás a szolgáltatók nyilvános árlistáin alapul, amelyeket 2026. december 22-én olvastunk el, és
a [Források](sources.md#what-a-small-saas-costs) között sorolunk fel. Minden hónapban újra elolvassuk őket.

## A terhelés

| Rész | Méret |
|---|---|
| Webszolgáltatás, mindig fut | 0.5 vCPU, 512 MB |
| Háttérfolyamat (worker), mindig fut | 0.25 vCPU, 256 MB |
| Időzített feladat | óránként egy perc |
| Postgres | 2 GB, napi mentések és időpontra visszaállítás |
| Fájlok | 5 GB |
| Forgalom | 50 GB kimenő |
| E-mail | 2,000 üzenet |
| Csapat | két fő |
| Régió | az EU-ban |

## A havi számla, áfa nélkül

| Platform | Összesen | A szolgáltató pénznemében | A legnagyobb tétel | Visszaállítási ablak | E-mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | a csomag; minden benne van | 14 nap bármely másodperce | benne van, 2,500 |
| **Coolify Cloud** Hetzner-szerverrel | **14.67 €** | $5 + 9.99 € | a szerver; a frissítések, a mentések és az üzemzavarok kezelése a te munkád | csak ütemezett dumpok | külön |
| **Railway** Pro | **20.02 és 31.38 € között** | $21.40 és $33.54 között | a web és az adatbázis; attól függ, mennyire terhelt a processzor | körülbelül 4 hét | külön |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, tartalék géppel | 10 nap | külön |
| **Render** Pro | **47.94 €** | $51.25 | a munkaterület két főre, $25 | 7 nap | külön |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | legfeljebb 4 nap | külön |
| **Vercel** Pro Neonnal | **75.20 és 142.95 € között** | $80.39 és $152.81 között | két felhasználói hely és a processzoridő | 7 nap | külön |

Az Európai Központi Bank 2026. december 22-i árfolyamán átszámítva: 1 € = $1.069. A **külön** e-mail egy második szolgáltatót jelent:
a Resend például napi 100 e-mailig ingyenes, efölött havi $20-ba kerül.

Minden tétel, a mögötte álló feltételezéssel együtt, megtalálható az összehasonlító oldalainkon: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) és
[Coolify](https://figala.dev/compare/coolify). Ezek egy hobbiprojektet és egy tíz webhelyet kezelő ügynökséget is bemutatnak, és azt is, hogy hol jön ki
jobban a másik platform.

## Hogyan lehet kisebb a végösszeg

- **Időpontra visszaállítás nélkül.** Csak napi mentésekkel a Heroku $23.12-ba kerül, a Fly.io pedig jóval kevesebbe, ha a Postgrest magad
  futtatod egy gépen. Ilyenkor legfeljebb egy napnyi adatot veszíthetsz el.
- **Egyedül.** A Render egyszemélyes munkaterületének nincs havidíja: a végösszeg ekkor körülbelül $29, kevesebb benne foglalt forgalommal és
  3 napos visszaállítási ablakkal.
- **Saját szerveren.** A szerver olcsó; az ára a te időd. Számold bele a frissítéseket, a mentést, amelyet tesztelned kell, és azt,
  hogy ki van ébren, amikor megtelik a lemez.
- **Ingyenes csomagon.** Teszthez vagy mellékprojekthez. A Figala ingyenes csomagjában 0 €-ért van egy webszolgáltatás, egy időzített feladat és egy Postgres napi
  mentésekkel, de nincs benne külön háttérfolyamat (worker) és saját domain, az app pedig elalszik, ha senki sem látogatja.

## Hogyan lehet nagyobb a végösszeg

- **Forgalom.** Az 50 GB kevés. A használatalapú és a keretet adó platformok minden efölötti GB-ot kiszámláznak. Lásd:
  [App-hoszting fix áron](fixed-price-app-hosting.md).
- **Több memória.** Fix csomagoknál egy nagyobbra váltasz; a használatalapúaknál a számla követi a memóriát.
- **Egy második környezet.** Egy staging másolat a legtöbb platformon megduplázza a webet, a háttérfolyamatot (worker) és az adatbázist.
- **Emberek.** Egyes platformok felhasználói helyenként számláznak.

## Postgres időpontra visszaállítással: a legkisebb csomagok

A napi mentés a tegnap éjszakai állapotot adja vissza. Az időpontra visszaállítás a hibás `DELETE` előtti percet adja vissza. Ezek a
legkisebb csomagok, amelyeknél dokumentálva találtuk:

| Adatbázis | A legkisebb csomag, amelyben elérhető | Havi ár | Meddig megy vissza |
|---|---|---|---|
| **Neon** | Free | $0 | 6 óra |
| **Nodion** | 256 MB a mentési opcióval | 1.80 € | 7 nap |
| **PlanetScale Postgres** | PS-5, egy csomópont | $5 | 2 nap |
| **Render** | 256 MB Hobby munkaterületen | $6 | 3 nap |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 nap |
| **Crunchy Bridge** | Hobby-0 | $9 és a tárhely | 10 nap |
| **UpCloud** | Developer, 1 GB | 9 € | 3 nap |
| **Figala** Pro | 512 MB, az appal együtt a csomagban | 12 € | 14 nap |
| **DigitalOcean** | egy csomópont, 1 GB | $15 | 7 nap |
| **Sliplane** | PG Starter | 19 € | 7 nap |
| **Ubicloud** | hobby-1 | $19.54 | 7 nap |
| **Fly.io** | Managed Postgres Basic | $38 és a tárhely | 10 nap |
| **Heroku** | Standard-0 | $50 | legfeljebb 4 nap |
| **Aiven** | Startup | $75 | 2 nap |
| **Supabase** | Pro a kiegészítővel | $125 | 7 nap |

A Railway külön díj nélkül körülbelül négy hetet őriz meg, de a felhasznált tárhelyet kiszámlázza; alapértelmezés szerint ki van kapcsolva. A Hostim.dev azt
írja, hogy nála nincs ilyen. A Northflank, a Pethost, a Scaleway, az Upsun, a Zerops, a Deploio és a Ploi Cloud dokumentációjában semmit sem találtunk
erről.

Tegyél fel még három kérdést: a visszaállítás a futó adatbázis **mellé** kerül, vagy felülírja azt, mennyi ideig tart, és kipróbálta-e már
valaki. A Figalán egy új adatbázisba kerül a régi mellé; összehasonlítod a kettőt, majd átváltasz. Havonta egyszer
minden fizetős Postgres mentését visszaállítjuk egy ideiglenes klaszterbe, és megszámoljuk a tábláit és a sorait, az eredmény pedig az
adatbázis oldalán látható. [Adatbázisok](../databases.md)

## Kérdések

### Miért ilyen drága az adatbázis?

Egy felügyelt Postgres önálló gép, gyakran tartalékkal, és valaki gondoskodik a mentésekről. A Figala Pro csomagján az
adatbázisnak 512 MB memóriája van, tartaléka nincs; a második gépen futó tartalék a Business csomaggal jár, 49 €-ért.

### Elég a 12 €, ha nő az app?

A Pro csomagban 1 GB memória és 2 vCPU jut az appra, 5 GB az adatbázisra, és 500 GB a forgalom. Efölött a következő lépés a Business
vagy egy kiegészítő. Az app magától nem kap számlát: elér egy korlátot, értesítést kapsz, és te döntesz.

### Ellenőrizhetem a számokat?

Igen. A [források](sources.md#what-a-small-saas-costs) nyilvánosak, a feltételezések az összehasonlító oldalakon vannak. Ha hibát találsz, írj a support@figala.dev címre, és
kijavítjuk.
