---
description: A Figala értesítései e-mailben, webhookon, Slacken, Discordon és Telegramon: az események, az aláírt webhook-kérés és az ellenőrzése, újrapróbálkozás 24 órán át, és az egyes csatornák bekötése.
nav: Értesítések és webhookok
updated: 2026-12-23
source: webhooks.md
source_hash: 1c53cdead4126fec
translation: machine
---
# Értesítések és webhookok

A Figala szól, ha valami a figyelmedet igényli: egy telepítés nem sikerült, egy domain élő lett, egy korlát közel van, egy
biztonsági mentés hibára fut. Minden esemény mehet e-mailbe, a saját végpontodra aláírt webhookként, valamint Slackre, Discordra vagy
Telegramra. Eseményenként választhatsz a szervezeted beállításainak **Értesítések** oldalán vagy az
[API](/docs/api) segítségével.

## Csatornák

| Csatorna | Hogyan kötöd be | Mi érkezik |
|---|---|---|
| E-mail | mindig be van kapcsolva | egy üzenet minden tulajdonosnak és adminnak, akinek ellenőrzött címe van |
| Webhook | egy saját https URL | egy aláírt JSON `POST` minden eseményről |
| Slack | egy bejövő webhook URL-je (`https://hooks.slack.com/services/…`) | egy rövid üzenet linkkel |
| Discord | egy csatorna webhookjának URL-je (`https://discord.com/api/webhooks/…`) | egy rövid üzenet linkkel; az említések ki vannak kapcsolva |
| Telegram | egy egyszer használható link a Figala bothoz, privát csevegésben vagy csoportban | egy rövid üzenet linkkel |

Egy szervezetnek legfeljebb 10 csatornája lehet. Az új Slack-, Discord- vagy Telegram-csatorna azonnal kap egy tesztüzenetet.
A célcímeket titkosítva tároljuk; a dashboard és az API csak a hosztot és az utolsó négy karaktert mutatja.

## Események

| Esemény | Mikor | E-mail alapból |
|---|---|---|
| `deployment.failed` | egy build vagy egy indítás nem sikerült, bármelyik környezetben | igen |
| `deployment.succeeded` | egy új telepítés él a production környezetben | nem |
| `deployment.rolled_back` | egy visszaállítás él a production környezetben | nem |
| `deployment.created` | egy telepítés bekerült a várólistára | nem |
| `preview.approval_required` | egy forkból érkező pull request a jóváhagyásodra vár | igen |
| `job.finished` | egy egyszeri feladat befejeződött vagy hibára futott | nem |
| `service.crashed` | egy élő szolgáltatás a production környezetben folyamatosan újraindul: 3 újraindulás 10 percen belül, vagy 4 újraindulás 30 percen belül; a `data.restarts` tartalmazza a darabszámot és az időablakot, a `data.exit` az utolsó kilépési kódot | igen |
| `service.oom` | egy élő szolgáltatás a production környezetben kifutott a memóriából, és újraindult; a `data.memory.limit_mb` a korlátja, a `data.memory.plan_limit_mb` a projekt app-memóriája a csomagja szerint, a `data.memory.instances` a futó példányainak száma (ezek osztoznak ezen a memórián) | igen |
| `service.down` | egy fizetős projekt élő appja már nem válaszol a `figala.app` címén (három egymást követő külső ellenőrzés: nincs kapcsolat vagy 5xx); kiesésenként egyszer | igen |
| `service.recovered` | az app egy kiesés után újra válaszol; a `data.outage.down_minutes` a kiesés hossza | igen |
| `service.errors` | egy fizetős projekt élő appjához érkező sok kérés végződik szerverhibával: legalább 10 válasz 5xx kóddal 5 percen belül, és az összes válasz legalább 20%-a; a `data.errors` tartalmazza a darabszámot, a kérések számát és a százalékot | igen |
| `domain.verified` | egy saját domain ellenőrzése sikeres, és a tanúsítványának kiállítása folyamatban van | igen |
| `certificate.issued` | egy saját domain él HTTPS-en | igen |
| `domain.failed` | egy saját domain beállítása elakadt, vagy a rekordjai eltűntek | igen |
| `domain.down` | egy élő saját domain már nem válaszol (három egymást követő külső ellenőrzés: nincs kapcsolat vagy 5xx); kiesésenként egyszer | igen |
| `domain.recovered` | a domain egy kiesés után újra válaszol; a `data.domain.down_minutes` a kiesés hossza | igen |
| `certificate.expiring` | egy élő saját domain tanúsítványa 7 napon belül lejár (a megújítás elakadt) | igen |
| `mail.domain_verified` | egy app-levelekhez használt küldő domain készen áll | igen |
| `mail.domain_failed` | egy küldő domain nem tud küldeni (a rekordok eltűntek, a beállítás lejárt, szüneteltetve van) | igen |
| `mail.suspended` | az app-levelek küldését felfüggesztettük, vagy a közös címet lezártuk a projekt számára (a visszapattanások vagy a panaszok száma a küszöb felett van) | igen |
| `quota.warning` | egy korlát 80%-on áll | igen |
| `quota.reached` | egy korlát betelt | igen |
| `project.plan_changed` | egy projekt másik csomagba került, például vissza az ingyenes csomagba, amikor egy fizetős szerződés véget ért | igen |
| `project.paused` | egy ingyenes projekt 7 nap valódi forgalom nélkül szünetel | mindig |
| `project.deletion_warning` | egy szüneteltetett ingyenes projektet 30 vagy 7 nap múlva törlünk; az adatairól friss export készül, amely az elkészülte után 7 napig letölthető a projekt oldaláról | mindig |
| `project.deleted` | egy szüneteltetett ingyenes projektet hat hónap után töröltünk | mindig |
| `billing.payment_failed` | egy fizetés nem sikerült | mindig |
| `database.backup_failed` | egy adatbázis folyamatos biztonsági mentése hibára fut | igen |
| `database.restore_test_failed` | egy adatbázis havi visszaállítási tesztje nem sikerült | igen |
| `database.restored` | egy visszaállítás befejeződött | nem |
| `security.scan_findings` | a telepítés előtti ellenőrzés titkot talált a kódban, kritikus sebezhetőséget vagy commitolt `.env` fájlt | mindig |
| `maintenance.scheduled` | a Figala bejelentette a platform karbantartását: a tervezettet legalább 5 nappal előre, a sürgős biztonsági javítást rövidebb határidővel; a `data.maintenance` tartalmazza a címet, a típust, a kezdetet, a véget és az érintett komponenseket | mindig |
| `maintenance.reminder` | a bejelentett karbantartás 24 óra múlva kezdődik | mindig |
| `maintenance.canceled` | a bejelentett karbantartás elmarad; a `data.maintenance.cancel_reason` megadja az okát | mindig |

A `service.crashed`, a `service.oom` és a `service.errors` szolgáltatásonként legfeljebb óránként egyszer érkezik, és ugyanarra a telepítésre
mindegyik legfeljebb naponta egyszer; nem érkeznek, amíg a szolgáltatás települ, alszik vagy le van állítva. A telepítés közbeni összeomlás
`deployment.failed` eseményként érkezik.

A rendelkezésre állás ellenőrzése percenként egy `GET /` egy helsinki gépről, a platformon kívülről. Az élő saját domainnel rendelkező appot
azon a domainen ellenőrizzük (`domain.down`, `domain.recovered`), a fizetős projektek minden más appját a `figala.app` címén. Minden
500 alatti válasz működőnek számít, a belépési oldal és a 404 is. Az ingyenes projektek appjait nem ellenőrizzük: a kérések ébren
tartanák őket.

Az e-mail nem kapcsolható ki a `billing.payment_failed`, a `security.scan_findings`, az ingyenes projektek eseményei
(`project.paused`, `project.deletion_warning`, `project.deleted`) és a platform karbantartása (`maintenance.*`) esetén (az aktuális
állapot és minden incidens itt található: https://status.getfigala.com). Egy új webhook-, Slack-, Discord- vagy Telegram-csatorna megkapja
a sikertelen és az élő telepítéseket, a kieséseket, a szerverhibákat, az összeomlásokat és a memóriahiány miatti újraindulásokat a production környezetben, a jóváhagyásra váró előnézeteket,
a domaineket, az ingyenes projektek eseményeit, a hibára futó biztonsági mentéseket és visszaállítási teszteket, a biztonsági találatokat és a platform karbantartását; ezt eseményenként
módosíthatod.

## A webhook-kérés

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
- A `ping` a tesztesemény (az oldalon a **Teszt küldése** gombbal, vagy a `POST /v1/webhooks/{id}/test` hívással).
- Válaszolj bármilyen `2xx` kóddal 10 másodpercen belül. Az átirányításokat nem követjük.

## Az aláírás ellenőrzése

Az aláíró titok (`fgl_whsec_…`) egyszer jelenik meg, amikor létrehozod a webhookot vagy lecseréled a titkát. Az aláírás:
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. A nyers törzsből számold ki, a JSON feldolgozása előtt, és utasítsd el azt a
`t` értéket, amely több mint 5 perccel eltér az órádtól.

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
előző titokkal, így eseményvesztés nélkül válthatsz.

## Újrapróbálkozás

Azt a kézbesítést, amelyre nem érkezik `2xx`, az esemény után körülbelül 1 perccel, 5 perccel, 30 perccel, 2 órával, 6 órával, 12 órával
és 24 órával újrapróbáljuk (8 kísérlet). A `Retry-After` fejléccel érkező `429` választ figyelembe vesszük. 10 egymást követő sikertelen kézbesítés után
a csatorna letiltásra kerül, és a tulajdonosok e-mailt kapnak; az oldalon kapcsolhatod be újra. A Slack- és a Discord-csatornákat
azonnal letiltjuk, ha a cél megszűnt (a csatornát archiválták vagy a webhookot törölték), a Telegramot akkor, ha a botot
letiltották vagy eltávolították a csoportból. Egy csatorna utolsó 50 kézbesítése a válaszkóddal együtt az oldalon
és a `GET /v1/notification-channels/{id}/deliveries` végponton látható; a sikertelen kézbesítés újraküldhető.

## Webhook-címek

Az URL-nek `https://` előtaggal kell kezdődnie, nem tartalmazhat felhasználónevet vagy jelszót, a 443-as vagy az 1024-65535 közötti portot kell használnia, és kizárólag nyilvános
címekre oldódhat fel. Ezt a webhook hozzáadásakor és minden kérés előtt újra ellenőrizzük, és a kérés arra a
címre megy, amelyet ellenőriztünk.

## A Slack, a Discord vagy a Telegram bekötése

- **Slack:** a Slackben hozz létre egy bejövő webhookot a csatornához (egy appot bekapcsolt Incoming Webhooks funkcióval), másold ki az
  URL-jét, és illeszd be az oldalon a **Slack** alatt.
- **Discord:** a csatorna beállításaiban, az **Integrációk**, **Webhookok** alatt hozz létre egy webhookot, másold ki az URL-jét, és illeszd be a
  **Discord** alatt.
- **Telegram:** válaszd a **Bekötés** lehetőséget a **Telegram** alatt. A link megnyitja a Figala botot; nyomd meg a **Start** gombot (vagy válassz egy csoportot,
  amelyhez hozzáadod a botot). A link 30 percig érvényes, és egyszer használható.
