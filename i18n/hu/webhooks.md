---
description: A Figala értesítései e-mailben, webhookon, Slacken, Discordon és Telegramon: az események, az aláírt webhookkérés és az ellenőrzése, az újrapróbálkozás 24 órán át, valamint az egyes csatornák bekötése.
nav: Értesítések és webhookok
updated: 2026-12-23
source: webhooks.md
source_hash: b4895c9efa39b04a
translation: machine
---
# Értesítések és webhookok

A Figala szól, ha valami a figyelmedet igényli: egy telepítés meghiúsult, egy domain élővé vált, egy korlát közel van, egy
biztonsági mentés hibára fut. Minden esemény mehet e-mailbe, a saját végpontodra aláírt webhookként, valamint Slackre, Discordra vagy
Telegramra. Eseményenként választhatsz a szervezeted beállításainak **Értesítések** oldalán vagy az
[API](/docs/api) segítségével.

## Csatornák

| Csatorna | Hogyan kötöd be | Mi érkezik |
|---|---|---|
| E-mail | mindig be van kapcsolva | üzenet minden tulajdonosnak és adminnak, akinek ellenőrzött címe van |
| Webhook | egy saját https URL | aláírt JSON `POST` minden eseményhez |
| Slack | egy bejövő webhook URL-je (`https://hooks.slack.com/services/…`) | rövid üzenet egy linkkel |
| Discord | egy csatorna webhookjának URL-je (`https://discord.com/api/webhooks/…`) | rövid üzenet egy linkkel; az említések ki vannak kapcsolva |
| Telegram | egyszer használható link a Figala bothoz, privát csevegésben vagy csoportban | rövid üzenet egy linkkel |

Egy szervezetnek legfeljebb 10 csatornája lehet. Az új Slack-, Discord- vagy Telegram-csatorna azonnal kap egy tesztüzenetet.
A célcímeket titkosítva tároljuk; az irányítópult és az API csak a hosztot és az utolsó négy karaktert mutatja.

## Események

| Esemény | Mikor | E-mail alapértelmezés szerint |
|---|---|---|
| `deployment.failed` | egy build vagy egy indítás meghiúsult, bármelyik környezetben | igen |
| `deployment.succeeded` | egy új telepítés él az éles környezetben | nem |
| `deployment.rolled_back` | egy visszaállítás él az éles környezetben | nem |
| `deployment.created` | egy telepítés bekerült a várólistába | nem |
| `preview.approval_required` | egy forkból érkező pull request a jóváhagyásodra vár | igen |
| `job.finished` | egy egyszeri feladat befejeződött vagy meghiúsult | nem |
| `service.crashed` | egy élő szolgáltatás az éles környezetben folyamatosan újraindul: 3 újraindítás 10 percen belül vagy 4 újraindítás 30 percen belül; a `data.restarts` tartalmazza a darabszámot és az időablakot, a `data.exit` az utolsó kilépési kódot | igen |
| `service.oom` | egy élő szolgáltatás az éles környezetben kifutott a memóriából, és újraindult; a `data.memory.limit_mb` a korlátja, a `data.memory.plan_limit_mb` a projekt alkalmazásmemóriája a csomagja szerint, a `data.memory.instances` a futó példányainak száma (ezek osztoznak ezen a memórián) | igen |
| `service.down` | egy fizetős projekt élő appja nem válaszol többé a `figala.app` címén (három egymást követő ellenőrzés kívülről: nincs kapcsolat vagy 5xx); kiesésenként egyszer | igen |
| `service.recovered` | az app egy kiesés után újra válaszol; a `data.outage.down_minutes` a kiesés hossza | igen |
| `service.errors` | egy fizetős projekt élő appjához érkező sok kérés végződik szerverhibával: legalább 10 válasz 5xx kóddal 5 percen belül, és az összes válasz legalább 20%-a; a `data.errors` tartalmazza a darabszámot, a kérések számát és a százalékot | igen |
| `domain.verified` | egy saját domain ellenőrzése sikerült, és a tanúsítványának kiállítása folyamatban van | igen |
| `certificate.issued` | egy saját domain él HTTPS-en | igen |
| `domain.failed` | egy saját domain beállítása elakadt, vagy a rekordjai eltűntek | igen |
| `domain.down` | egy élő saját domain nem válaszol többé (három egymást követő ellenőrzés kívülről: nincs kapcsolat vagy 5xx); kiesésenként egyszer | igen |
| `domain.recovered` | a domain egy kiesés után újra válaszol; a `data.domain.down_minutes` a kiesés hossza | igen |
| `certificate.expiring` | egy élő saját domain tanúsítványa 7 napon belül lejár (a megújítás elakadt) | igen |
| `mail.domain_verified` | egy app-levelekhez használt küldő domain készen áll | igen |
| `mail.domain_failed` | egy küldő domain nem tud küldeni (a rekordok eltűntek, a beállítás lejárt, szünetel) | igen |
| `mail.suspended` | az app-levelek küldését felfüggesztettük (a visszapattanások vagy a panaszok száma a küszöb felett van) | igen |
| `quota.warning` | egy korlát 80%-on áll | igen |
| `quota.reached` | egy korlát betelt | igen |
| `project.plan_changed` | egy projekt másik csomagba került, például vissza az ingyenes csomagba, amikor egy fizetős szerződés véget ért | igen |
| `project.paused` | egy ingyenes projekt szünetel, miután 7 napig nem volt valódi forgalma | mindig |
| `project.deletion_warning` | egy szüneteltetett ingyenes projekt 30 vagy 7 nap múlva törlődik; az adatairól friss export készül, amely az elkészülte után 7 napig letölthető a projekt oldaláról | mindig |
| `project.deleted` | egy szüneteltetett ingyenes projekt hat hónap után törlődött | mindig |
| `billing.payment_failed` | egy fizetés meghiúsult | mindig |
| `database.backup_failed` | egy adatbázis folyamatos biztonsági mentése hibára fut | igen |
| `database.restore_test_failed` | egy adatbázis havi visszaállítási tesztje meghiúsult | igen |
| `database.restored` | egy visszaállítás befejeződött | nem |
| `security.scan_findings` | a telepítés előtti ellenőrzés titkot talált a kódban, kritikus sebezhetőséget vagy commitolt `.env` fájlt | mindig |
| `maintenance.scheduled` | a Figala karbantartást jelentett be a platformon: a tervezettet legalább 5 nappal előre, a sürgős biztonsági javítást rövidebb határidővel; a `data.maintenance` tartalmazza a címet, a típust, a kezdetet, a véget és az érintett összetevőket | mindig |
| `maintenance.reminder` | a bejelentett karbantartás 24 óra múlva kezdődik | mindig |
| `maintenance.canceled` | a bejelentett karbantartás elmarad; a `data.maintenance.cancel_reason` megadja az okát | mindig |

A `service.crashed`, a `service.oom` és a `service.errors` szolgáltatásonként legfeljebb óránként egyszer érkezik, és mindegyikük legfeljebb naponta
egyszer ugyanahhoz a telepítéshez; nem érkeznek, amíg a szolgáltatás települ, alszik vagy le van állítva. A telepítés közbeni összeomlás
`deployment.failed` eseményként érkezik.

Az elérhetőség ellenőrzése percenként egy `GET /` kérés egy helsinki gépről, a platformon kívülről. Az élő saját domainnel rendelkező appot
ezen a domainen ellenőrizzük (`domain.down`, `domain.recovered`), a fizetős projektek minden más appját a `figala.app` címén. Minden
500 alatti válasz elérhetőnek számít, a bejelentkező oldal és a 404 is. Az ingyenes projektek appjait nem ellenőrizzük: a kérések ébren
tartanák őket.

Az e-mail nem kapcsolható ki a `billing.payment_failed`, a `security.scan_findings`, az ingyenes projektek eseményei
(`project.paused`, `project.deletion_warning`, `project.deleted`) és a platform karbantartása (`maintenance.*`) esetében; az aktuális
állapot és minden incidens a https://status.getfigala.com oldalon található. Egy új webhook-, Slack-, Discord- vagy Telegram-csatorna megkapja
a meghiúsult és az élő telepítéseket, a kieséseket, a szerverhibákat, az éles környezetben történt összeomlásokat és memóriahiány miatti újraindításokat, a jóváhagyásra váró előnézeteket,
a domaineket, az ingyenes projektek eseményeit, a hibás biztonsági mentéseket és visszaállítási teszteket, a biztonsági találatokat és a platform karbantartását; ezt eseményenként
módosíthatod.

## A webhookkérés

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: Figala-Webhooks/1 (+https://figala.dev/docs/webhooks)
Figala-Event: deployment.failed
Figala-Event-Id: evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB
Figala-Delivery: 01JD7Q2X6B8N4P2R7S5T3V9W1X
Figala-Signature: t=1763812345,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd

{"id":"evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB","type":"deployment.failed","created_at":"2026-11-22T10:12:25.000Z",
 "org":{"id":"…","slug":"acme"},"project":{"id":"…","name":"shop"},
 "data":{"deployment":{"id":"…","status":"failed","trigger":"build","reason":"build.step_failed: …"},
         "service":{"id":"…","name":"web"},"environment":{"id":"…","name":"production","kind":"production"}}}
```

- Az `id` ugyanaz marad ugyanannak az eseménynek minden újrapróbálásakor: minden `id` értéket egyszer dolgozz fel.
- A `ping` a tesztesemény (az oldalon a **Teszt küldése** gombbal vagy a `POST /v1/webhooks/{id}/test` hívással).
- Válaszolj bármilyen `2xx` kóddal 10 másodpercen belül. Az átirányításokat nem követjük.

## Az aláírás ellenőrzése

Az aláíró titok (`fgl_whsec_…`) egyszer jelenik meg, amikor létrehozod a webhookot vagy lecseréled a titkát. Az aláírás:
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. A nyers törzsből számítsd ki, a JSON feldolgozása előtt, és utasítsd el azt a
`t` értéket, amely 5 percnél jobban eltér az órádtól.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyFigala(header, rawBody, secret, toleranceSeconds = 300) {
  const parts = Object.groupBy(header.split(","), (p) => p.slice(0, p.indexOf("=")));
  const t = Number(parts.t?.[0]?.slice(2));
  if (!Number.isInteger(t) || Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest();
  return (parts.v1 ?? []).some((p) => {
    const got = Buffer.from(p.slice(3), "hex");
    return got.length === expected.length && timingSafeEqual(got, expected);
  });
}
```

A titok cseréje után 24 órán át minden kérés két `v1` értéket tartalmaz, egyet az új és egyet az
előző titokkal, így esemény kihagyása nélkül tudsz átállni.

## Újrapróbálkozás

Azt a kézbesítést, amely nem kap `2xx` választ, körülbelül 1 perccel, 5 perccel, 30 perccel, 2 órával, 6 órával, 12 órával
és 24 órával az esemény után újrapróbáljuk (8 kísérlet). A `Retry-After` fejlécet tartalmazó `429` választ figyelembe vesszük. 10 egymást követő sikertelen kézbesítés után
a csatorna letiltódik, és a tulajdonosok e-mailt kapnak; az oldalon engedélyezheted újra. A Slack- és Discord-csatornák
azonnal letiltódnak, ha a célcím megszűnt (a csatornát archiválták vagy a webhookot törölték), a Telegram-csatornák pedig akkor, ha a botot
letiltották vagy eltávolították a csoportból. Egy csatorna utolsó 50 kézbesítése a válaszkóddal együtt megtalálható az oldalon
és a `GET /v1/notification-channels/{id}/deliveries` végponton; a sikertelen kézbesítés újraküldhető.

## Webhookcímek

Az URL-nek `https://` előtaggal kell kezdődnie, nem tartalmazhat felhasználónevet vagy jelszót, a 443-as vagy egy 1024-65535 közötti portot kell használnia, és csak nyilvános
címekre oldódhat fel. Ezt a webhook hozzáadásakor és minden kérés előtt újra ellenőrizzük, a kérés pedig arra a
címre megy, amelyet ellenőriztünk.

## A Slack, a Discord vagy a Telegram bekötése

- **Slack:** a Slackben hozz létre egy bejövő webhookot a csatornához (egy appot, amelyben az Incoming Webhooks be van kapcsolva), másold ki az
  URL-jét, és illeszd be az oldalon a **Slack** alatt.
- **Discord:** a csatorna beállításaiban az **Integrációk**, **Webhookok** alatt hozz létre egy webhookot, másold ki az URL-jét, és illeszd be a
  **Discord** alatt.
- **Telegram:** válaszd a **Bekötés** lehetőséget a **Telegram** alatt. A link megnyitja a Figala botot; nyomd meg a **Start** gombot (vagy válassz egy csoportot,
  amelyhez hozzáadod a botot). A link 30 percig érvényes, és egyszer használható.
