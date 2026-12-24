---
description: Futtasd a saját Umami webanalitikádat EU-s szervereken: mire van szüksége, mennyibe kerül az Umami Cloudhoz és a PikaPodshoz képest, milyen konfigurációval telepíthető a Figalára, és mit kezd vele az ingyenes csomag.
nav: Umami üzemeltetése
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Umami üzemeltetése európai szerveren

**Röviden.** Az Umami süti nélküli webanalitika, MIT licenccel. A saját példányodhoz egy konténer kell körülbelül
512 MB memóriával, valamint egy PostgreSQL adatbázis. A Figalán a sablon mindkettőt németországi szervereken indítja el, nagyjából két perc alatt. Az
ingyenes csomag elég a kipróbáláshoz és egy kevés látogatójú oldalhoz; olyan oldalhoz, amelyre számítasz, válaszd a Pro csomagot havi 12 €-ért, ahol az Umami
soha nem alszik el, és saját domainje van. Az Umami Cloud akkor jó választás, ha nem szeretnéd magad frissíteni az Umamit, a PikaPods pedig
olcsóbb, ha te gondoskodsz a biztonsági mentésekről.

Ezt az oldalt a Figala írta. Az Umamira vonatkozó tények a dokumentációjából és a forráskódjából származnak, az árak a
szolgáltatók saját oldalairól, a 2026. december 24-i állapot szerint; a felsorolásuk itt található: [Források](sources.md#host-umami).

## Mire van szüksége az Umaminak

| Mi kell | Miért |
|---|---|
| Egy konténer körülbelül 512 MB memóriával | a követőszkript, az adatgyűjtő cím és az irányítópult egyetlen program |
| PostgreSQL 12.14 vagy újabb | az Umami 3 csak a PostgreSQL-t támogatja |
| Állandó `APP_SECRET` | ez írja alá a belépéseket, és ezzel készülnek a névtelen munkamenet-azonosítók; nélküle az Umami nem indul el |
| `TWO_FACTOR_ENCRYPTION_KEY` | csak a második faktorral történő belépéshez |
| Nyilvános HTTPS-cím | a webhelyed minden oldala innen tölti be a szkriptet, és ide küldi a látogatásokat |

Kötetre és levelezőszolgáltatásra nincs szüksége.

## Mennyibe kerül

Egy hónapra, áfa nélkül, egy Umamira és az adatbázisára:

| Hol | Ár | Tudnivalók |
|---|---|---|
| **Figala** ingyenes csomag | 0 € | látogatók nélkül elalszik ([mit jelent ez](#what-the-free-plan-does-with-it)); 500 MB-os adatbázis, napi biztonsági mentés, 3 napig megőrizve |
| **Figala** Pro | 12 € | soha nem alszik el, saját domain; a Postgres az elmúlt 14 nap bármely másodpercére visszaállítható |
| **Umami Cloud** Hobby | $0 | 1 webhely, havi 100,000 esemény, az adatok 6 hónapig maradnak meg |
| **Umami Cloud** Pro | $20 | 20 webhely, havi 1 millió esemény, az adatok 2 évig maradnak meg |
| **PikaPods** | $2.75-tól | a frissítések benne vannak; az éjszakai biztonsági mentések egy általad biztosított S3-tárhelyre kerülnek |
| **Sliplane** Starter szerver | 9 € | saját Postgres konténer ugyanazon a szerveren, felügyelt biztonsági mentések nélkül |

Az Umami Cloud és a PikaPods is kínál EU-s és egyesült államokbeli régiót. A saját Umaminál nincs korlát sem a webhelyek számára, sem arra, hogy
meddig őrzi meg az adatokat; a korlátot az adatbázis mérete jelenti.

## Telepítés a Figalára

A sablon itt található: [figala.dev/templates/umami](https://figala.dev/templates/umami). A CLI-vel:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Vagy kérd meg az ügynöködet:

<!-- prompt -->

> Telepítsd az Umami sablont a Figalára egy Postgres adatbázissal, és add meg a címet.

<!-- /prompt -->

Ezt tartalmazza a sablon, ha inkább a saját repositorydban tartanád:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

A két titok egyszer jön létre, és minden telepítésnél ugyanaz marad. Amikor lemértük a sablont, az Umami
98 másodperc után már élő volt, létrehozott táblákkal.

Ezután:

1. Nyisd meg a címet. **Amíg nem teszed mindenki számára elérhetővé, csak a Figala-szervezeted látja:** egy új Umami a
   közismert `admin` / `umami` belépési adatokkal indul, és az első belépéskor új jelszót kér.
2. Tedd nyilvánossá a címet a projekt oldalán vagy a `figala protection off` paranccsal. A webhelyed látogatói csak ezután
   tudják betölteni a szkriptet.
3. Az Umamiban add hozzá a webhelyedet, és másold a követőkódját az oldalaid `<head>` részébe:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

A `defer` fontos: az oldalad soha nem vár a statisztikára.

## Mit kezd vele az ingyenes csomag

Az ingyenes csomagban egy app 15 perc látogató nélküli idő után elalszik, és vele együtt az adatbázisa is. Az analitikánál ez a következőket jelenti:

- **Egy csendes időszak után az első látogatás felébreszti az Umamit.** A szkript lekérése megvárja, amíg az Umami válaszol, legfeljebb 60 másodpercig.
  Az oldalad nem vár rá, de az a látogató, aki ennél korábban távozik, kimarad a számlálásból.
- **A keresőmotorok és a botok nem ébresztik fel.** Az Umami sem számolja őket.
- **Egy oldal, amelynek mindig van látogatója, ébren tartja az Umamit.** Egy fiók összes ingyenes appja havi 750 ébren töltött órán osztozik, ami kicsivel
  több, mint amennyi egy appnak egy teljes hónapra kell.
- **Ha 7 napig egyetlen látogató sem érkezik, a projekt szünetel.** A vezérlőpulton indíthatod el újra; az adatok megmaradnak.
- Havi 10 GB forgalom.

Ha gondot okoz egy kimaradt látogatás, használd a Pro csomagot.

## Adatvédelem

Az Umami nem helyez el sütiket a böngészőben. A Figalán Nürnbergben, Németországban fut, a napi biztonsági mentések pedig EU-s fájltárban vannak.
Minden kérés áthalad egy amerikai cég, a Cloudflare hálózatán, ahogy a Figalán minden app esetében;
az érintett cégeket a [Bizalom](https://figala.dev/trust) oldal sorolja fel. Az Umami saját dokumentációja szerint az, hogy megfelelsz-e a
GDPR-nak, attól függ, hogyan konfigurálod és használod, az pedig, hogy kell-e sütitájékoztató, a webhelyed többi részétől függ.

Az Umami a látogató címét és országát a Cloudflare által hozzáadott fejlécekből olvassa ki, így az
országstatisztikához semmit sem kell beállítanod.

## Meglévő Umami átköltöztetése

Saját szerverről, ha azon Umami 2 vagy 3 fut PostgreSQL-lel:

1. Állítsd be a régi titkot az új Umamin a `figala env set APP_SECRET` paranccsal, így a belépések érvényesek maradnak, és
   a már látott látogatók nem számítanak újnak. Ha a réginek soha nem volt `APP_SECRET` változója, akkor az értéke a régi `DATABASE_URL`.
2. Másold át az adatbázist. A `--clean --if-exists` lecseréli az új Umami által létrehozott üres táblákat:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Indítsd újra az Umamit a `figala restart` paranccsal. Induláskor naprakészre hozza a régebbi verzió tábláit.
4. Módosítsd a szkript címét az oldaladon. Pro csomagban, saját domainnel megtarthatod a régi címet, és csak a
   DNS-rekordot kell átállítanod.

Az Umami 1 és a MySQL esetében ez előtt még egy lépésre van szükség; mindkettőt leírja az Umami dokumentációja. Az Umami Cloudból minden webhelyet letölthetsz
CSV-fájlokként, de az Umami dokumentációja csak az Umami Cloudba való importálást írja le, ezért a saját Umamidon a számlálás elölről kezdődik.

## Mikor nem a Figala a megfelelő hely

- **Azt szeretnéd, hogy más frissítse az Umamit.** Az Umami Cloud és a PikaPods megteszi helyetted. A Figalán te magad módosítod a verziót.
- **A legalacsonyabb árat keresed, és van saját tárhelyed a biztonsági mentésekhez.** A PikaPods olcsóbb.
- **Amerikai cég semmilyen formában nem lehet érintett.** A Figalán a forgalom a Cloudflare-en halad át.

## Kérdések

### Miért nem jelenik meg néhány látogató?

A reklámblokkolók sok címen blokkolják a `script.js` fájlt és az `/api/send` útvonalat. Az Umami más neveket is tud használni: állítsd be a `TRACKER_SCRIPT_NAME` és a
`COLLECT_API_ENDPOINT` változót, telepíts, és módosítsd a követőkódot. A saját domained alatti cím is segít.

### Hogyan frissítem az Umamit?

Módosítsd a verziót az `image` értékében, és telepíts. Az Umami induláskor frissíti a tábláit. Előbb olvasd el az új verzió kiadási megjegyzéseit; ha
valami rosszul sül el, állítsd vissza az adatbázist a frissítés előtti percre, és térj vissza az előző verzióra.

### Olvashatja a statisztikáimat egy AI-asszisztens?

Az Umaminak van hivatalos, csak olvasásra szolgáló MCP-szervere olyan kliensekhez, mint a Claude, a ChatGPT és a Cursor.

### Vég nélkül nő az adatbázis?

Igen, az Umami mindent megőriz, amíg nem törlöd. A `figala db shell` megnyitja az adatbázist, ha régi eseményeket szeretnél törölni.
