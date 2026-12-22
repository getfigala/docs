---
description: Tranzakciós levelek az appodból a Figalán: bekapcsolás, az SMTP-változók, a küldő domained három CNAME-mel és DMARC-kal, a havi korlátok, a visszapattanások és a napló.
nav: App-levél
updated: 2026-12-05
source: email.md
source_hash: 523119124e08dc2e
translation: machine
---
# App-levél

Az appod tranzakciós leveleket (regisztráció-megerősítéseket, jelszó-visszaállító leveleket, nyugtákat, értesítéseket) küldhet
a saját domainedről SMTP-n keresztül. A Figala fogadja az üzenetet, megőrzi, amíg kézbesíti, és rögzíti a visszapattanásokat és a panaszokat.
Postafiókok, továbbítás és hírlevelek nincsenek: az app-levél olyan üzenetekre való, amelyeket egy-egy ember azért kap, mert
csinált valamit az appodban.

## Bekapcsolás

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Vagy `figala mail enable` és `figala mail domains add example.com`; MCP-vel: `mail_setup`. Ezután a projekt minden szolgáltatása
saját SMTP-hozzáférést kap a következő változókban:

| Változó | Érték |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS már az első bájttól) |
| `SMTP_USER`, `SMTP_PASSWORD` | a szolgáltatás hozzáférési adatai |
| `SMTP_FROM` | `noreply@<your domain>`, amint egy küldő domain aktív; addig az ingyenes csomagon `<name>@apps.figala.app`, fizetős csomagon a tesztfeladó |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

A `figala.toml` fájlban így hivatkozhatsz rájuk: `${{mail.SMTP_URL}}`. A hozzáférés csak az adott szolgáltatás saját
környezetéből működik; máshol futó app nem tudja használni.

## A küldő domained

A feladó címének (a `From` fejlécben és a borítékban is) a projekt egyik küldő domainjén vagy annak egy aldomainjén kell lennie. A gyökérdomaint
add hozzá (`example.com`); a Figala három `CNAME` rekordot ad, és egy `DMARC` rekordot, ha a domainnek még nincs:

| Típus | Név | Mire mutat |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | egy `dk.figala.app` alatti név (a kimenetből) |
| `CNAME` | `ahasend2._domainkey.example.com` | egy `dk.figala.app` alatti név (a kimenetből) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (ide érkeznek vissza a visszapattanások) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, csak ha még nincs DMARC-od (a szigorítása rád van bízva) |

A meglévő leveleződ (a postafiók-szolgáltatód MX- és SPF-rekordja) nem változik. A `figala mail domains status example.com` (vagy
a `mail_dns_status`) minden rekordot megmutat azzal együtt, amit a DNS most válaszol rá.

Amíg egy domain nem aktív:

- **Az ingyenes csomagon** nincs saját küldő domained (saját domainhez fizetős csomag kell). Az app a
  `<name>@apps.figala.app` címről küld, ahol a `<name>` a projekt figala.app alatti címe, bármely címzettnek. A válaszok a
  projekt tulajdonosához érkeznek, hacsak az app nem állít be saját `Reply-To` címet.
- **Fizetős csomagon** az app tesztüzeneteket küldhet a `<project>@sandbox.figala.dev` címről, kizárólag a projekt csapatának
  ellenőrzött címeire (projektenként napi 50-et).

## Korlátok

- **Havonta**, csomagtól függően: ingyenes 200 (naponta legfeljebb 50), Pro 2500, Business 5000, Studio 5000, Agency 10 000
  üzenet; továbbiak 10 000-es pótkeretekben (az ingyenes csomagon nem). 80%-nál értesítést kapsz; 100%-nál a szerver elutasítja az új üzeneteket (`550 [mail.quota]`) a következő
  hónapig vagy egy pótkeret megvásárlásáig.
- **Egy új projekt első 14 napjában**: fizetős csomagon naponta legfeljebb 100 üzenet (az ingyenes csomagon marad a napi 50).
- **Üzenetenként egy címzett**, legfeljebb 10 MB.
- **A tömeges küldést a rendszer elutasítja.** Ha ugyanaz az üzenet egy órán belül sok különböző címre megy (új projektnél már
  20 címre), a projekt küldése leáll: így néz ki egy eltérített kapcsolatfelvételi űrlap.
- Az átmeneti elutasítás kódja `451`: próbáld újra később, ahogy az SMTP-kliensek maguktól is teszik.

## Visszapattanások, panaszok és a napló

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Végleges visszapattanás vagy spampanasz esetén a cím a projekt tiltólistájára kerül: a neki szóló üzeneteket a szerver
`550` kóddal elutasítja, így a feladói hírneved tiszta marad. Ha a cím újra működik, vedd le a listáról a
`figala mail suppressions remove <address>` paranccsal. MCP-vel: `mail_log`, `mail_suppressions`.

## Kimenő SMTP más szolgáltatók felé

A szerverek nem engedélyeznek kimenő kapcsolatot az internet felé a 25-ös, 465-ös és 587-es porton. Ha egy másik
szolgáltatón keresztül küldenél (például egy hírlevélküldő szolgáltatáson át), annak HTTP API-ját használd.
