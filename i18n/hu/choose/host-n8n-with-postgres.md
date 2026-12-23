---
description: Futtass saját n8n-t PostgreSQL-lel, HTTPS-sel, webhookokkal, e-maillel és mentésekkel: mire van szüksége, mennyibe kerül több platformon, és melyik konfigurációval telepíthető a Figalára.
nav: n8n üzemeltetése Postgresszel
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# n8n üzemeltetése PostgreSQL-lel

**Röviden.** Egy saját üzemeltetésű n8n-hez kell egy konténer, amely soha nem alszik el, körülbelül 1 GB memória, egy PostgreSQL adatbázis, egy nyilvános
HTTPS-cím a webhookokhoz és egy állandó titkosítási kulcs. A Figalán az n8n sablon mindezt körülbelül két perc alatt beállítja a
Pro csomagban, havi 12 €-ért, a Postgres pedig az elmúlt 14 nap bármelyik másodpercére visszaállítható. Egy saját szerver vagy egy tetszőleges
konténert futtató platform olcsóbb, ha a mentésekről te gondoskodsz. Az n8n Cloudot akkor válaszd, ha nem akarod magad frissíteni az n8n-t.

Ezt az oldalt a Figala írta. Az n8n-re vonatkozó tények az n8n dokumentációjából, az árak a szolgáltatók saját oldalairól származnak,
2026. december 23-i állapot szerint, és a [Források](sources.md#host-n8n-with-postgres) között szerepelnek.

## Miért PostgreSQL

Az n8n alapértelmezés szerint SQLite-ot használ: egyetlen fájlt a program mellett. A PostgreSQL 16-os, 17-es és 18-as verzióját is támogatja. PostgreSQL-lel

- a munkafolyamatok, a hitelesítő adatok és a futások előzményei egy valódi mentésekkel rendelkező adatbázisban vannak,
- a konténer ezek elvesztése nélkül cserélhető vagy frissíthető,
- később áttérhetsz a több háttérfolyamattal (workerrel) működő queue módra.

## Mire van szüksége az n8n-nek

| Igény | Miért |
|---|---|
| Egy konténer, amely mindig fut | az ütemezett vagy webhookkal induló munkafolyamat nem indul el egy alvó alkalmazáson |
| Körülbelül 1 GB memória | a szerkesztő és a futások egy folyamaton osztoznak |
| PostgreSQL | lásd fent |
| Egy állandó `N8N_ENCRYPTION_KEY` | az n8n ezzel titkosítja a mentett hitelesítő adatokat; új kulccsal nem olvashatók |
| A nyilvános cím az `N8N_WEBHOOK_URL` változóban | különben az n8n olyan webhookcímeket mutat, amelyeket senki sem ér el |
| SMTP | meghívók és jelszó-visszaállítások |
| Egy kis kötet a `/home/node/.n8n` számára | beállítások és a munkafolyamatok által írt fájlok |

## Mennyibe kerül

Havi ár áfa nélkül, egy n8n-re és a hozzá tartozó PostgreSQL-re:

| Hol | Ár | Ki frissít és ki ment |
|---|---|---|
| **Figala** Pro | 12 € | a Figala üzemelteti a Postgrest és a mentéseit; az n8n verzióját te módosítod |
| **Hostim.dev** | körülbelül 3.50 € | napi adatbázismentés, 7 napig; az n8n verzióját te módosítod |
| **Sliplane** Starter szerver | 9 € | saját Postgres-konténer ugyanazon a szerveren, felügyelt mentések nélkül; felügyelt Postgresszel 28 € |
| **Pethost** Starter | 9.99 € | éjszakánkénti pillanatképek; a gépen további alkalmazásoknak is van hely |
| **n8n Cloud** Starter | 20 €, éves számlázással | mindent az n8n végez; havi 2,500 futás |

A saját üzemeltetésű n8n-ben nincs korlát a futások számára. A Figalán a Pro teljes memóriáját használja, ezért külön projektként tervezd meg.

## Telepítés a Figalára

A sablon itt található: [figala.dev/templates](https://figala.dev/templates). A CLI-vel:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Vagy kérd meg az ügynöködet:

<!-- prompt -->

> Telepítsd az n8n sablont a Figalára egy Postgres adatbázissal, és add meg a címét.

<!-- /prompt -->

Fizetős csomag kell hozzá, mert soha nem alszik el, és kötete van; a parancs megadja a fizetési linket. A sablon
a következőket tartalmazza, ha inkább a saját repódban tartanád:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

A titkosítási kulcs egyszer jön létre, és minden telepítésnél ugyanaz marad. Amikor lemértük a sablont, az n8n 130 másodperccel az indulás után
válaszolt az állapot-ellenőrzési címén, a táblák pedig már létrejöttek.

**Az első látogató lesz az n8n tulajdonosa.** Ezért a cím rajtad kívül mindenki előtt zárva marad, amíg létre nem hoztad a
tulajdonosi fiókot, és meg nem nyitottad a címet.

## Meglévő n8n átköltöztetése

1. Állítsd be a régi titkosítási kulcsot az új n8n-en: `figala env set N8N_ENCRYPTION_KEY`, a régi `.env` fájlban vagy a régi n8n `.n8n` mappájában lévő
   `config` fájlban található értékkel. Enélkül a mentett hitelesítő adatok nem olvashatók.
2. Ha a régi PostgreSQL-t használ, másold át az adatbázist az [Átköltözés másik platformról](../migrate.md) című oldal leírása szerint; a
   munkafolyamatok, a felhasználók és a hitelesítő adatok is átkerülnek vele.
3. Ha SQLite-ot használ, töltsd le a munkafolyamatokat a régi szerkesztőben, importáld őket az újban, és add meg újra a hitelesítő adatokat.
4. Nyisd meg az összes webhookkal induló munkafolyamatot, és írd át a címet annál a szolgáltatásnál, amelyik meghívja.

Ha van Compose-fájlod, [az átalakító](../docker-compose.md) abból írja meg a konfigurációt.

## Mikor nem a Figala a megfelelő hely

- **Queue módra van szükséged több háttérfolyamattal (workerrel).** Ez egy fő n8n-t, workereket és Valkeyt jelent, ami több a Pro memóriájánál: számolj
  a Business csomaggal, 49 €.
- **Az ügyfeleidnek kínálod az n8n-t.** Az n8n licence a saját belső használatot engedi meg, bármelyik tárhelyen.
- **A munkafolyamataid naponta több óra processzoridőt használnak.** Egy saját szerver olcsóbb.

## Kérdések

### Futhat az n8n ingyenes csomagban?

Használhatóan nem. A Figala ingyenes csomagjában az alkalmazás 15 perc látogató nélküli idő után elalszik, és az n8n-en belüli ütemezés nem ébreszti
fel.

### Hogyan frissítem az n8n-t?

Módosítsd a verziót az `image` értékében, és telepíts. Az n8n egy pillanatra leáll, mert két példány nem használhatja ugyanazt a kötetet. Nagyobb
lépés előtt olvasd el az n8n megjegyzéseit a kompatibilitást törő változásokról; ha valami elromlik, állítsd vissza az adatbázist a frissítés előtti percre, és
térj vissza az előző verzióra.

### Eléri az n8n a másik szolgáltatónál lévő adatbázisomat?

Igen, a kimenő kapcsolatok nyitva vannak, kivéve a 25-ös, 465-ös és 587-es SMTP-portot.
