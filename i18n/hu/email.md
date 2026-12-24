---
description: Tranzakciós levelek az appodból a Figalán: bekapcsolás, az SMTP-változók, a küldő domained három CNAME rekorddal és DMARC-kal, a havi korlátok, a visszapattanások és a napló.
nav: App-levél
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# App-levél

Az appod tranzakciós leveleket (regisztráció megerősítése, jelszó-visszaállítás, bizonylatok, értesítések) küldhet a saját
domainedről, SMTP-n keresztül. A Figala átveszi az üzenetet, megőrzi, amíg kézbesítésre nem kerül, és rögzíti a visszapattanásokat és a panaszokat. Nincsenek
postafiókok, nincs továbbítás és nincs hírlevél: az app-levél olyan üzenetekre való, amelyeket egy ember azért kap, mert
csinált valamit az appodban.

## Bekapcsolás

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Vagy `figala mail enable` és `figala mail domains add example.com`; MCP-vel: `mail_setup`. Ezután a projekt minden szolgáltatása
saját SMTP-hitelesítő adatot kap ezekben a változókban:

| Változó | Érték |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS az első bájttól) |
| `SMTP_USER`, `SMTP_PASSWORD` | a szolgáltatás hitelesítő adatai |
| `SMTP_FROM` | `noreply@<your domain>`, amint egy küldő domain aktív; előtte a közös cím, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

A `figala.toml` fájlban így hivatkozz rájuk: `${{mail.SMTP_URL}}`. A hitelesítő adat csak az adott szolgáltatás saját
környezetéből működik; egy máshol futó app nem tudja használni.

## A küldő domained

A feladónak (a `From` mezőben és a borítékon is) a projekt egyik küldő domainjén vagy annak aldomainjén kell lennie. Add hozzá a csupasz domaint
(`example.com`); a Figala három `CNAME` rekordot ad, és egy `DMARC` rekordot is, ha a domainnek még nincs:

| Típus | Név | Hova mutat |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | egy név a `dk.figala.app` alatt (a kimenetből) |
| `CNAME` | `ahasend2._domainkey.example.com` | egy név a `dk.figala.app` alatt (a kimenetből) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (ide érkeznek vissza a visszapattanások) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, csak ha még nincs DMARC rekordod (a szigorítása rajtad múlik) |

A kimenet megnevezi a DNS-szolgáltatódat, linket ad a DNS-oldalára, és olyan formában adja meg a rekordok nevét, ahogy az az oldal kéri
(bővebben: [Saját domainek](domains.md)). A Cloudflare-nél hagyd ezeket a `CNAME` rekordokat DNS only állapotban (szürke felhő).

A meglévő levelezésed (MX, a postafiók-szolgáltatód SPF rekordja) nem változik. A `figala mail domains status example.com` (vagy a
`mail_dns_status`) minden rekordnál megmutatja, mit válaszol most a DNS.

## Amíg a domained nem aktív

Az app a közös `<name>@apps.figala.app` címről küld, ahol a `<name>` a projekt figala.app címe, bármely
címzettnek. A válaszok a projekt tulajdonosához érkeznek, kivéve, ha az app saját `Reply-To` fejlécet állít be. Ennek a címnek a szabályai
minden csomagban azonosak:

- projektenként legfeljebb **napi 50 és havi 200 üzenet**;
- egy spampanasz vagy három visszapattanás 30 napon belül lezárja a címet a projekt számára, mert a címet használó összes app
  hírneve közös. Fizetős csomagban a saját domainedről továbbra is mennek a levelek; az ingyenes csomagban a küldés leáll, amíg át nem néztük az esetet.

Az ingyenes csomagban ez az egyetlen feladó: saját küldő domainhez fizetős csomag kell. Fizetős csomagban, amint a domained
aktív, **telepíts újra**: a telepítés írja be az új címet az `SMTP_FROM` változóba. Addig a futó app továbbra is küldhet
a közös címről.

## Korlátok

- **Havonta**, a csomag szerint: ingyenes 200 (legfeljebb napi 50), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  üzenet; ennél több 10,000 üzenetes bővítőcsomagokban (az ingyenes csomagban nem elérhető). 80%-nál értesítést kapsz; 100%-nál a szerver elutasítja az új üzeneteket (`550 [mail.quota]`) a következő
  hónapig vagy egy bővítőcsomag vásárlásáig. A közös címről ebből legfeljebb 200 mehet ki.
- **Egy új projekt első 14 napjában**: fizetős csomagban legfeljebb napi 100 üzenet (az ingyenes csomagban marad a napi 50). Ezután
  nincs napi korlát: a havi számít, és annak legfeljebb a negyede mehet ki egy óra alatt (efölött `451`).
- **Üzenetenként egy címzett**, legfeljebb 10 MB.
- **A tömeges küldést elutasítjuk.** Ha ugyanaz az üzenet egy órán belül sok különböző címre megy (új projektnél 20),
  a projekt küldése leáll: így néz ki egy eltérített kapcsolatfelvételi űrlap.
- Az ideiglenes elutasítás kódja `451`: próbáld újra később, ahogy az SMTP-kliensek maguktól is teszik.

## Visszapattanások, panaszok és a napló

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Végleges visszapattanás vagy spampanasz esetén a cím a projekt tiltólistájára kerül: a rá küldött üzeneteket a szerver `550` kóddal
elutasítja, így a feladói hírneved tiszta marad. Ha a cím újra működik, vedd le a listáról a
`figala mail suppressions remove <address>` paranccsal. MCP-vel: `mail_log`, `mail_suppressions`.

## Kimenő SMTP más szolgáltatókhoz

A szerverek nem engednek kimenő kapcsolatot az internet felé a 25-ös, a 465-ös és az 587-es porton. Ha másik
szolgáltatón (például egy hírlevélküldő szolgáltatáson) keresztül küldenél, használd annak HTTP API-ját.
