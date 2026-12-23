---
description: Tranzakciós e-mail az appodból a Figalán: bekapcsolás, az SMTP-változók, a küldő domained három CNAME rekorddal és DMARC-kal, a havi korlátok, a visszapattanások és a napló.
nav: App-levél
updated: 2026-12-23
source: email.md
source_hash: d0e09d7578c55a34
translation: machine
---
# App-levél

Az appod tranzakciós e-maileket (regisztrációs megerősítéseket, jelszó-visszaállításokat, nyugtákat, értesítéseket) küldhet a saját
domainedről SMTP-n keresztül. A Figala fogadja az üzenetet, megőrzi a kézbesítésig, és rögzíti a visszapattanásokat és a panaszokat.
Nincsenek postafiókok, nincs továbbítás és nincsenek hírlevelek: az app-levél olyan üzenetekre való, amelyeket egyetlen ember kap, mert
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
| `SMTP_FROM` | `noreply@<your domain>`, amint egy küldő domain aktív; addig az ingyenes csomagban `<name>@apps.figala.app`, fizetős csomagban a tesztfeladó |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

A `figala.toml` fájlban így hivatkozz rájuk: `${{mail.SMTP_URL}}`. A hitelesítő adat csak az adott szolgáltatás saját
környezetéből működik; egy máshol futó app nem tudja használni.

## A küldő domained

A feladónak (a `From` mezőben és a borítékban is) a projekt egyik küldő domainjén vagy annak egy aldomainjén kell lennie. Add hozzá a gyökérdomaint
(`example.com`); a Figala három `CNAME` rekordot ad, és egy `DMARC` rekordot is, ha a domainnek még nincs:

| Típus | Név | Erre mutat |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | egy név a `dk.figala.app` alatt (a kimenetből) |
| `CNAME` | `ahasend2._domainkey.example.com` | egy név a `dk.figala.app` alatt (a kimenetből) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (ide érkeznek vissza a visszapattanó levelek) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, csak ha még nincs DMARC rekordod (a szigorítása rajtad múlik) |

A meglévő levelezésed (a postafiók-szolgáltatód MX és SPF rekordja) nem változik. A `figala mail domains status example.com` (vagy a
`mail_dns_status`) minden rekordnál megmutatja, mit válaszol most a DNS.

Amíg nincs aktív domain:

- **Az ingyenes csomagban** nincs saját küldő domain (a saját domainhez fizetős csomag kell). Az app a
  `<name>@apps.figala.app` címről küld, ahol a `<name>` a projekt figala.app címe, bármilyen címzettnek. A válaszok a
  projekt tulajdonosához érkeznek, kivéve, ha az app saját `Reply-To` értéket állít be.
- **Fizetős csomagban** az app tesztüzeneteket küldhet a `<project>@sandbox.figala.dev` címről, kizárólag a projekt csapatának
  megerősített címeire (projektenként napi 50).

## Korlátok

- **Havonta**, a csomag részeként: ingyenes 200 (legfeljebb napi 50), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  üzenet; több 10,000 darabos csomagokban vehető (az ingyenes csomagban nem). 80%-nál értesítést kapsz; 100%-nál a szerver elutasítja az új üzeneteket (`550 [mail.quota]`) a következő
  hónapig vagy egy üzenetcsomag vásárlásáig.
- **Egy új projekt első 14 napjában**: fizetős csomagban legfeljebb napi 100 üzenet (az ingyenes csomagban marad a napi 50).
- **Üzenetenként egy címzett**, legfeljebb 10 MB.
- **A tömeges küldést a rendszer elutasítja.** Ha ugyanaz az üzenet egy órán belül sok különböző címre megy (új projektnél
  20), a projekt küldése leáll: így néz ki egy eltérített kapcsolatfelvételi űrlap.
- Az átmeneti elutasítás kódja `451`: próbáld újra később, ahogy az SMTP-kliensek maguktól is teszik.

## Visszapattanások, panaszok és a napló

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Végleges visszapattanás vagy spampanasz esetén a cím a projekt tiltólistájára kerül: a rá küldött üzeneteket a rendszer
`550` kóddal elutasítja, így a feladói hírneved tiszta marad. Ha a cím újra működik, vedd le a listáról a
`figala mail suppressions remove <address>` paranccsal. MCP-vel: `mail_log`, `mail_suppressions`.

## Kimenő SMTP más szolgáltatókhoz

A szerverek nem engedélyeznek kimenő kapcsolatot az internet felé a 25, 465 és 587 porton. Ha másik
szolgáltatón (például egy hírlevél-szolgáltatáson) keresztül küldenél, használd annak HTTP API-ját.
