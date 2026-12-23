---
description: Mely app-hoszting platformok tudják elküldeni az appod e-mailjeit (belépési linkek, nyugták), mennyibe kerül ez, és melyek blokkolják a 25-ös, 465-ös és 587-es SMTP-portot.
nav: E-mailt küldő hoszting
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: 13ae849d9fe97449
translation: machine
---
# App-hoszting, amely tud e-mailt küldeni

**Röviden.** A legtöbb app-platform nem küld e-mailt, és több közülük blokkolja az SMTP-portokat, ezért az appodnak szüksége van egy második szolgáltatóra,
amely HTTP API-t ad. A Figalánál és az Upsunnál az appból küldött e-mail a csomag része. A Nodionnak és a Scalewaynek saját szolgáltatása van, üzenetenkénti
árral, a Cloudflare a Workers Paid csomagban 3,000 üzenetet ad, a Heroku és a Clever Cloud pedig kiegészítőként kínálja.

Ezt az oldalt a Figala írta. A többiekről szóló tények a saját oldalaikról származnak, 2026. december 23-án olvastuk őket, és a
[Források](sources.md#hosting-that-sends-email) között vannak felsorolva. Az oldal a **tranzakciós** e-mailről szól: belépési link, nyugta, értesítés. A hírlevelekhez
minden platformon hírlevél-szolgáltatás kell.

## Benne van az e-mail a csomagban?

| Platform | E-mail az appból | Ár |
|---|---|---|
| **Figala** | minden csomagban, SMTP-n, a fizetős csomagokban a saját domainedről | havi 200 üzenet a Free, 2,500 a Pro, 5,000 a Business csomagban |
| **Upsun** | a csomagban, relay a SendGriden keresztül; kézbesítési garancia nincs | benne van az árban |
| **Nodion** | saját SMTP-relay | 0.00025 € kézbesített üzenetenként |
| **Scaleway** | saját szolgáltatás, külön termék | 300 üzenet ingyenes, utána 0.25 € 1,000 üzenetenként |
| **Cloudflare** | saját szolgáltatás a Workers Paid csomaggal, API-n vagy SMTP-n | havi 3,000 benne van, utána $0.35 1,000 üzenetenként |
| **Clever Cloud** | kiegészítő (MailPace) | a kiegészítő mérete szerint |
| **Heroku** | más cégek kiegészítői | az egyes cégek határozzák meg |
| **Scalingo**, **Hostim.dev** | nincs, ezt le is írják | |
| **Pethost** | nincs benne; megnevezi azokat a portokat, amelyek más szolgáltatóval működnek | |

A Render, a Railway, a Vercel, a Fly.io, a Sliplane, a Northflank és a Zerops dokumentációjában nem találtunk saját
e-mail-szolgáltatást.

## Mely platformok blokkolják az SMTP-t

Ha a keretrendszered SMTP-n küld, ezt ellenőrizd először: az app a gépeden működik, a szerveren viszont a kapcsolat
időtúllépésbe fut.

| Platform | 25-ös port | 465-ös port | 587-es port |
|---|---|---|---|
| **Figala** | zárva | mások felé zárva, a saját `smtp.figala.app` felé nyitva | zárva |
| **DigitalOcean App Platform** | zárva | zárva | zárva |
| **Pethost** | zárva | zárva | zárva; a 2525 és a 2587 működik |
| **Railway** a Free, Trial és Hobby csomagban | zárva | zárva | zárva; a Pro csomagtól nyitva |
| **Render** az ingyenes webszolgáltatásokon | zárva | zárva | zárva; a fizetősökön csak a 25-ös van zárva |
| **Scaleway** Serverless Containers | zárva | zárva | nincs a zárt portok listáján |
| **Zerops** | zárva | zárva | nyitva |
| **Vercel**, **Upsun** | zárva | nyitva | nyitva |
| **Scalingo**, **Koyeb** | zárva | nincs dokumentálva | az ajánlott port |
| **Heroku** | zárva a Common Runtime környezetben | nincs dokumentálva | nincs dokumentálva |

A Clever Cloud, a Sliplane, a Northflank, a Nodion, a Hostim.dev és a Fly.io esetében nem találtunk listát a zárt portokról.

A platformok azért zárják le ezeket a portokat, mert egyetlen feltört, spamet küldő app mindenkinek a címét tönkreteszi, aki ugyanazon a szerveren van.

## E-mail küldése az appodból a Figalán

```toml
[mail]
smtp = true
domains = ["example.com"]
```

A következő telepítés után minden szolgáltatásban elérhető az `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` és
`SMTP_FROM`. Bármely könyvtár, amely ismeri az SMTP-t, működik velük:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

A saját domainedhez vegyél fel három `CNAME` rekordot; a Figala DKIM-mel írja alá az üzeneteket, és kezeli a visszapattanó leveleket. A Google-nál
vagy a Microsoftnál lévő postafiókod nem változik. Amíg a domain nem aktív, az ingyenes csomag egy `apps.figala.app` alatti címről küld, a fizetős
csomag pedig tesztüzeneteket küld a csapatodnak. Minden mást az [App-levél](../email.md) oldalon találsz.

Az ügynököd is meg tudja csinálni:

<!-- prompt -->

> Kapcsold be az e-mailt ehhez az apphoz a Figalán, küldd a jelszó-visszaállító levelet az example.com domainről, és mondd meg, milyen DNS-rekordokat kell felvennem.

<!-- /prompt -->

## Mikor jobb egy külön e-mail-szolgáltató

- **Havi nagyjából 15,000 üzenet felett,** vagy ha dedikált IP-cím kell.
- **Hírlevelek és marketing.** A Figala elutasítja a tömeges küldést: ha egy üzenet sok címre megy, a küldés leáll.
- **E-mail fogadása.** A Figala nem fogad üzeneteket az appod számára.
- **A többi appod már ugyanazon a szolgáltatón keresztül küld.** Használd a szolgáltató HTTP API-ját a Figalán; ez a 443-as porton megy, amely
  nyitva van.

## Kérdések

### Szükségem van SPF-re, DKIM-re és DMARC-ra?

Igen, minden platformon. Nélkülük az üzenet a spam mappában landol. A Figalán a három `CNAME` rekord tartalmazza az SPF-et és a
DKIM-et, és mutatunk egy DMARC-rekordot, ha a domainednek nincs ilyen.

### Mi történik a havi korlát felett?

A Figalán 80%-nál értesítést kapsz. 100%-nál a szerver egyértelmű hibával utasítja el az új üzeneteket a következő hónapig, vagy amíg nem veszel egy
10,000 üzenetes keretet. Automatikus terhelés nincs.

### Látom, hogy megérkezett-e egy üzenet?

A `figala mail log --recipient anna@example.org` megmutatja, mi történt az egyes üzenetekkel. A visszapattant cím
tiltólistára kerül, így a domained megőrzi a hírnevét.
