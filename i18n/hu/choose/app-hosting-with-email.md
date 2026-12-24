---
description: Mely apphoszting-platformok tudják elküldeni az appod e-mailjeit (belépési linkek, nyugták), mennyibe kerül ez, és melyek blokkolják a 25-ös, a 465-ös és az 587-es SMTP-portot.
nav: E-mailt küldő hoszting
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: dd3c73349aa08f5b
translation: machine
---
# Apphoszting, amely e-mailt is tud küldeni

**Röviden.** A legtöbb app-platform nem küld e-mailt, és több is blokkolja az SMTP-portokat, ezért az appodnak szüksége van egy második szolgáltatóra,
amely HTTP API-t kínál. A Figala és az Upsun csomagjainak része az appból küldött e-mail. A Nodionnak és a Scalewaynek saját, üzenetenként árazott
szolgáltatása van, a Cloudflare a Workers Paid csomagban 3,000 üzenetet ad, a Heroku és a Clever Cloud pedig kiegészítőként kínálja.

Ezt az oldalt a Figala írta. A többiekre vonatkozó tények a saját oldalaikról származnak, ezeket 2026. december 23-án olvastuk el, és
a [Források](sources.md#hosting-that-sends-email) alatt soroljuk fel. Az oldal a **tranzakciós** e-mailekről szól: belépési link, nyugta, értesítés. A hírlevelekhez
minden platformon hírlevélküldő szolgáltatás kell.

## Benne van az e-mail a csomagban?

| Platform | E-mail az appból | Ár |
|---|---|---|
| **Figala** | minden csomagban, SMTP-n keresztül, a fizetősökben a saját domainedről | havi 200 üzenet a Free, 2,500 a Pro, 5,000 a Business csomagban |
| **Upsun** | a csomagban, SendGriden keresztüli továbbítással; kézbesítési garancia nincs | benne van az árban |
| **Nodion** | saját SMTP-továbbító | 0.00025 € kézbesített üzenetenként |
| **Scaleway** | saját szolgáltatás, külön termék | 300 üzenet ingyen, utána 0.25 € 1,000 üzenetenként |
| **Cloudflare** | saját szolgáltatás a Workers Paid csomaggal, API-n vagy SMTP-n keresztül | havi 3,000 benne van az árban, utána $0.35 1,000 üzenetenként |
| **Clever Cloud** | kiegészítő (MailPace) | a kiegészítő méretétől függ |
| **Heroku** | más cégek kiegészítői | az egyes cégek határozzák meg |
| **Scalingo**, **Hostim.dev** | nincs, ezt ők maguk is leírják | |
| **Pethost** | nincs benne; megnevezi azokat a portokat, amelyek egy másik szolgáltatóval működnek | |

A Render, a Railway, a Vercel, a Fly.io, a Sliplane, a Northflank és a Zerops dokumentációjában nem találtunk saját
e-mail-szolgáltatást.

## Mely platformok blokkolják az SMTP-t

Ha a keretrendszered SMTP-n keresztül küld, ezt ellenőrizd először: az app a gépeden működik, a szerveren viszont a kapcsolat
időtúllépéssel megszakad.

| Platform | 25-ös port | 465-ös port | 587-es port |
|---|---|---|---|
| **Figala** | zárva | mások felé zárva, a saját `smtp.figala.app` felé nyitva | zárva |
| **DigitalOcean App Platform** | zárva | zárva | zárva |
| **Pethost** | zárva | zárva | zárva; a 2525 és a 2587 működik |
| **Railway** a Free, a Trial és a Hobby csomagban | zárva | zárva | zárva; a Pro csomagtól nyitva |
| **Render** az ingyenes webszolgáltatásoknál | zárva | zárva | zárva; a fizetősöknél csak a 25-ös van zárva |
| **Scaleway** Serverless Containers | zárva | zárva | nem szerepel a zárt portok listáján |
| **Zerops** | zárva | zárva | nyitva |
| **Vercel**, **Upsun** | zárva | nyitva | nyitva |
| **Scalingo**, **Koyeb** | zárva | nincs dokumentálva | az ajánlott port |
| **Heroku** | a Common Runtime-on zárva | nincs dokumentálva | nincs dokumentálva |

A Clever Cloud, a Sliplane, a Northflank, a Nodion, a Hostim.dev és a Fly.io esetében nem találtunk listát a zárt portokról.

A platformok azért zárják le ezeket a portokat, mert egyetlen feltört, spamet küldő app mindenkinek tönkreteszi a címét, aki ugyanazon a szerveren van.

## E-mail küldése az appodból a Figalán

```toml
[mail]
smtp = true
domains = ["example.com"]
```

A következő telepítés után minden szolgáltatás megkapja ezeket: `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` és
`SMTP_FROM`. Bármely könyvtár működik velük, amely ismeri az SMTP-t:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

A saját domainedhez vegyél fel három `CNAME` rekordot; a Figala DKIM-mel aláírja az üzeneteket, és kezeli a visszapattanó leveleket. A Google-nél
vagy a Microsoftnál lévő postafiókod nem változik. Amíg a domain nem aktív, az app egy `apps.figala.app` alatti címről küld, legfeljebb napi 50
és havi 200 üzenetet. Minden mást az [App-levél](../email.md) oldalon találsz.

Az ügynököd is meg tudja csinálni:

<!-- prompt -->

> Kapcsold be az e-mailt ehhez az apphoz a Figalán, küldd a jelszó-visszaállító levelet az example.com domainről, és mondd meg, milyen DNS-rekordokat kell felvennem.

<!-- /prompt -->

## Mikor jobb egy külön e-mail-szolgáltató

- **Havi körülbelül 15,000 üzenetnél több,** vagy dedikált IP-cím.
- **Hírlevelek és marketing.** A Figala elutasítja a tömeges küldést: ha egy üzenet sok címre megy, a küldés leáll.
- **E-mail fogadása.** A Figala nem fogad üzeneteket az appod számára.
- **A többi appod már ugyanazon a szolgáltatón keresztül küld.** Használd a HTTP API-ját a Figalán; ez a 443-as porton megy, amely
  nyitva van.

## Kérdések

### Szükségem van SPF-re, DKIM-re és DMARC-ra?

Igen, minden platformon. Nélkülük az üzenet a spam mappába kerül. A Figalán a három `CNAME` rekord tartalmazza az SPF-et és
a DKIM-et, és mutatunk egy DMARC-rekordot, ha a domainednek még nincs.

### Mi történik a havi korlát felett?

A Figalán 80%-nál értesítést kapsz. 100%-nál a szerver egyértelmű hibával elutasítja az új üzeneteket a következő hónapig, vagy amíg nem veszel
egy 10,000 darabos üzenetcsomagot. Automatikus terhelés nincs.

### Látom, hogy megérkezett-e egy üzenet?

A `figala mail log --recipient anna@example.org` megmutatja, mi történt az egyes üzenetekkel. Az a cím, amelyről visszapattant a levél,
tiltólistára kerül, így a domained megőrzi a hírnevét.
