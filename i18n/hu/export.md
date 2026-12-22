---
description: Exportálj egy Figala projektet, és válts másik szolgáltatóra vagy saját infrastruktúrára, vagy távozz az adatok törlésével (EU Data Act): az export tartalma és formátumai, a visszaállítási parancsok, a váltás lépései, az ismert korlátozások és a nyílt interfészek.
nav: Export és váltás
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Export és váltás

Mindent, amit a Figalán futtatsz, kivihetsz, ingyenesen, bármikor és előzetes értesítés nélkül. Ez az oldal a kilépési terv
az EU Data Act (az (EU) 2023/2854 rendelet 25. és 26. cikke) szerint: az eljárás, az eszközök, a formátumok, az ismert
korlátozások, és hogyan becsüld meg az időt. A szerződéses oldalt a [Váltási és exportálási feltételek](/legal/switching) tartalmazzák.

## Export indítása

Egy export a teljes projektet tartalmazza: minden adatbázist, kötetet, változót, a beállításokat és az utoljára feltöltött forráskódot.

| Hol | Hogyan |
|---|---|
| Vezérlőpult | a projekt Beállítások oldalán az Export |
| CLI | `figala export --download ./export` (megvárja, majd minden részt a mappába ment) |
| API | `POST /v1/projects/{id}/export`, majd `GET /v1/exports/{id}`, amíg a `status` értéke `ready` nem lesz |
| MCP | `export_project` |

Exportot csak a tulajdonosok és az adminok indíthatnak, mert minden titkot tartalmaz. A részek friss pillanatképekből állnak össze,
és 7 napig tölthetők le. A `GET /v1/exports/{id}` minden elkészült részhez egy aláírt linket ad, amely egy óráig érvényes;
minden kérés új linkeket ad, és bekerül az auditnaplóba.

## Mi van benne

| Útvonal az exportban | Tartalom | Formátum és szabvány | Visszaállítás |
|---|---|---|---|
| `figala.toml` | szolgáltatások, adatbázisok, kötetek, fájltár, az app-levelek beállításai | TOML 1.0; a séma a [figala.toml](/docs/figala-toml) oldalon van | a `figala deploy` beolvassa, vagy írd át az új platformod konfigurációjára |
| `variables.json` | minden hatókör változói, a titkokkal együtt | JSON (RFC 8259) | importáld az új platform titoktárába |
| `env/<service>.env` | az egyes szolgáltatások feloldott futásidejű változói | dotenv (`KEY=value`, soronként egy) | Dockerben a `--env-file` kapcsolóval, vagy töltsd be a shellbe |
| `databases/<name>.dump` | Postgres adatbázis | Postgres dump, egyedi (custom) formátumban | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | MariaDB adatbázis | SQL dump, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | Valkey adatbázis | RDB fájl (Valkey és Redis) | indítás előtt tedd az adatkönyvtárba `dump.rdb` néven |
| `volumes/<name>.tar.gz` | egy kötet | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (rootként futtatva a tulajdonosok és a jogosultságok megmaradnak) |
| `file-storage/<bucket>.json` | az egyes bucketekben lévő objektumok listája | JSON | másold át az objektumokat a bucket S3 kulcsával (lásd lent) |
| `source/` | az egyes szolgáltatások utoljára feltöltött forráskódja | a fájlok, ahogy feltöltötted őket | buildeld az új platformon; a GitHubról érkező kód a saját repódban marad |
| `manifest.json`, `README.md` | a részek a méretükkel, a fenti lépések | JSON, Markdown | |

A fájltár objektumai nem kerülnek bele az exportba: a fiók törléséig a bucketben maradnak, és bármilyen S3-eszközzel
közvetlenül átmásolhatod őket. A bucket kulcsát a `GET /v1/buckets/{id}/credentials` adja meg, utána például:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Mit vihetsz még magaddal

| Adat | Hogyan |
|---|---|
| A futó verzió konténerképe | kérésre, ingyenesen: írj a support@figala.dev címre, és add meg a projektet és a szolgáltatást. Egy OCI képarchívumot kapsz (OCI Image Format Specification), amely betölthető a `docker load`, a `podman load` vagy a `skopeo copy oci-archive:...` paranccsal |
| Az app, a build és a telepítés naplói | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (a csomag megőrzési idején belül) |
| Telepítési előzmények, használat, domainek, tagok és szerepkörök, értesítési beállítások, auditnapló | az API-n keresztül, JSON-ban ([API](/docs/api)) |
| Az app-levelek kézbesítési naplója és tiltólistája | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Számlák | PDF-ben, a Számlázás oldalon |

Nem exportálhatók, mert csak a platform belső működésére vonatkoznak: a platform saját komponenseinek belső naplói és
metrikái, az infrastruktúránk konfigurációja, a visszaélés-észlelési szabályaink és a szoftverünk. Az app-leveleidet aláíró
privát kulcsok nálunk maradnak; az új szolgáltató saját kulcsokat hoz létre.

## Váltás vagy távozás

Használd a felmondási űrlap váltási lehetőségét (Számlázás, Szerződések felmondása itt), vagy a
`POST /v1/orgs/{org}/cancellations` kérést a `switching` mezővel, vagy írj a legal@figala.dev címre. A teljes előfizetésre
és egyetlen projektre is működik.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Mi történik |
|---|---|
| `provider` | váltás másik szolgáltatóra: a felmondási idő (a kifizetett ciklus hátralévő része, legfeljebb két hónap, éves számlázásnál is), utána az általad választott átmeneti időszak (0-30 nap) a szokásos díjon |
| `on_premises` | költözés saját infrastruktúrára: ugyanaz, mint a `provider` |
| `erase` | távozás váltás nélkül: a szerződés a felmondási idő végén megszűnik, az adatokat közvetlenül utána töröljük (kérésre 7 napig visszaállíthatók); `keep_data: true` esetén helyette 76 napig letölthetők maradnak |

A váltás alatt:

- **A váltás befejeződött:** `POST /v1/orgs/{org}/cancellations/{id}/completed`, vagy a gomb a Számlázás oldalon. A
  szerződés ekkor a lehető leghamarabb megszűnik: a felmondási idő végén, vagy körülbelül egy órával később, ha az már letelt.
- **Nem fejeződött be:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. A szerződés a szokásos díjon folytatódik,
  amíg új váltási értesítést nem küldesz; semmi sem áll le, és semmit sem törlünk. Írd meg a support@figala.dev címre, mi akadt el.
- **Több idő:** `POST /v1/orgs/{org}/cancellations/{id}/transition` az `ends_at` mezővel. Egyszer, legfeljebb 12
  hónappal meghosszabbítható, illetve a felmondási idő végéig lerövidíthető, egészen egy órával a lejárta előttig.
- Ha nem jelzel, a váltás az átmeneti időszak végén befejezettnek számít; hét nappal előtte e-mailben rákérdezünk.

A megszűnés után a megszűnést követő időszakra már kifizetett díjakat jóváíró számlával visszatérítjük. A váltott projekt
csak akkor kerül vissza az ingyenes csomagra, ha beállítod a `stay_free: true` értéket; egyébként leáll, és az adatai 76 napig
exportálhatók. Ezután az adatokat töröljük; kérésre még 7 napig visszaállíthatók, utána véglegesen töröljük őket a mentésekkel
együtt, és ezt e-mailben visszaigazoljuk. A számlákat a jogszabályok szerint megőrizzük.

## Az eljárás

1. **Készítsd elő a célt.** Hozd létre a szolgáltatásokat, az adatbázisokat és a bucketeket az új platformon; a `figala.toml` felsorolja, mire van szükséged.
2. **Próbaexport.** Futtass le korán egy exportot: a `manifest.json` megmutatja minden rész méretét, az export pedig azt, mennyi ideig tartott.
   Ez lesz az időbecslésed a végleges futtatáshoz.
3. **Először az e-mailt állítsd be.** Az app-levelek küldése leáll, amikor a domained rekordjai már nem ránk mutatnak: állítsd be
   az új küldőt, mielőtt átviszed a domaint.
4. **Állítsd le az írásokat, végleges export.** Az export pillanatkép: ami az app utána ír, az nincs benne. Tedd az appot
   karbantartási módba, vagy skálázd nullára (`figala scale 0 --service <service>`), majd exportálj újra.
5. **Állítsd vissza** a fenti táblázat parancsaival, és másold át a fájltárat.
6. **Vidd át a domaineket.** Egy nappal előtte csökkentsd a DNS-rekord TTL-jét; a feloldók a régi TTL lejártáig még a régi címet használhatják.
7. **Szólj nekünk**, hogy a váltás befejeződött.

## Az idő becslése

Az idő nagyjából az adatok mérete osztva a leglassabb láncszem sebességével: a mi exportunk, a te letöltésed és a
visszaállítás a célon. Az export `manifest.json` fájlja megadja minden rész méretét, egy próbaexport pedig megmutatja az
időtartamot a mi oldalunkon (a `GET /v1/exports/{id}` `started_at` és `finished_at` mezője). A Postgres visszaállítási ideje az indexektől függ; a `pg_restore --jobs=<n>` párhuzamosan állítja vissza a táblákat. Nagy
fájltár esetén a leggyorsabb, ha az objektumokat közvetlenül a bucketből másolod a `rclone copy --transfers=<n>` paranccsal.

## Projekt törlése és visszaállítása

Egy projekt törlése (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) azonnal leállítja az appjait, és
eltávolítja a nyilvános címeit, a saját domainjeit, az app-levél domainjeit és az SMTP-hozzáférési adatait. A kötetei,
adatbázisai, fájltára, változói, konténerképei és mentései 7 napig megmaradnak, és a projekt visszaállítható:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

A visszaállított projekt a törléskori adataival áll helyre, és az appjai újraindulnak. A saját domainjeit add hozzá újra
(`figala domains add <host>`; 30 napig a szervezeted számára fenntartva maradnak), ahogy az app-levél domainjeit és az SMTP-hozzáférési
adatait is. A fizetős projekt fizetős marad, ha a kifizetett időszaka még nem ért véget; egyébként visszakerül az ingyenes
csomagra, ha belefér, vagy leállítva marad, amíg újra nem rendelsz csomagot.

7 nap után a projekt véglegesen törlődik, a mentéseivel együtt. Ha azonnal, a 7 nap nélkül törölnéd:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`), egy már törölt projektnél pedig
`figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). A névtere, kötetei és adatbázisai perceken
belül, a fájltára és a mentései egy órán belül, a konténerképei egy napon belül törlődnek. Ez nem vonható vissza.

Egy törölt szolgáltatás szintén 7 napig állítható vissza, a kötetével és a címével együtt: `figala services deleted`, majd
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Nyílt interfészek és szabványok

| Interfész | Specifikáció |
|---|---|
| REST API | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | a PostgreSQL frontend/backend protokoll, szabványos kliensek és `pg_dump` |
| MariaDB | a MariaDB kliens/szerver protokoll, szabványos kliensek |
| Fájltár | az Amazon S3 API (a Cloudflare R2 által támogatott részhalmaz) |
| App-levél | SMTP (RFC 5321) TLS-sel |
| Konténerképek | az OCI Image Format és Distribution specifikációk |
| Adatfájlok | JSON (RFC 8259), TOML 1.0, tar és gzip (RFC 1952), dotenv |

Mindegyik nyílt és ingyenes, neked és annak a szolgáltatónak is, amelyhez átváltasz.
