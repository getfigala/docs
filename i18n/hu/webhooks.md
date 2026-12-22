---
description: A Figala értesítései e-mailben, webhookon, Slacken, Discordon és Telegramon: az események, az aláírt webhook-kérés és az ellenőrzése, az újrapróbálkozások 24 órán át, és az egyes csatornák bekötése.
nav: Értesítések és webhookok
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Értesítések és webhookok

A Figala szól, ha valami a figyelmedet igényli: egy telepítés sikertelen volt, egy domain élővé vált, egy korlát közel van, egy
mentés hibára fut. Minden esemény mehet e-mailben, aláírt webhookként a saját végpontodra, valamint Slackre, Discordra vagy
Telegramra. Eseményenként választhatsz a szervezeted beállításainak **Értesítések** oldalán, vagy az
[API](/docs/api) segítségével.

## Csatornák

| Csatorna | Bekötés módja | Mi érkezik |
|---|---|---|
| E-mail | mindig be van kapcsolva | üzenet minden tulajdonosnak és adminnak, akinek ellenőrzött címe van |
| Webhook | egy saját https URL | aláírt JSON `POST` minden eseménynél |
| Slack | egy bejövő webhook URL (`https://hooks.slack.com/services/…`) | rövid üzenet egy linkkel |
| Discord | egy csatorna-webhook URL (`https://discord.com/api/webhooks/…`) | rövid üzenet egy linkkel; az említések ki vannak kapcsolva |
| Telegram | egyszer használható link a Figala bothoz, privát csevegésben vagy csoportban | rövid üzenet egy linkkel |

Egy szervezetnek legfeljebb 10 csatornája lehet. Egy új Slack-, Discord- vagy Telegram-csatorna azonnal kap egy tesztüzenetet.
A célcímek titkosítva tárolódnak; az irányítópult és az API csak a hosztot és az utolsó négy karaktert mutatja.

## Események

| Esemény | Mikor | E-mail alapértelmezetten |
|---|---|---|
| `deployment.failed` | egy build vagy egy indítás sikertelen volt, bármely környezetben | igen |
| `deployment.succeeded` | egy új telepítés él az éles környezetben | nem |
| `deployment.rolled_back` | egy visszaállítás él az éles környezetben | nem |
| `deployment.created` | egy telepítés sorba állt | nem |
| `preview.approval_required` | egy forkból érkező pull request a jóváhagyásodra vár | igen |
| `job.finished` | egy egyszeri feladat befejeződött vagy sikertelen volt | nem |
| `service.crashed` | egy élő szolgáltatás az éles környezetben folyamatosan újraindul: 3 újraindulás 10 percen belül, vagy 4 újraindulás 30 percen belül; a `data.restarts` tartalmazza a számot és az időablakot, a `data.exit` az utolsó kilépési kódot | igen |
| `service.oom` | egy élő szolgáltatás az éles környezetben kifogyott a memóriából, és újraindult; a `data.memory.limit_mb` a korlátja, a `data.memory.plan_limit_mb` a projekt app-memóriája a csomagja szerint, a `data.memory.instances` azon példányok száma, amelyekben fut (ezek osztoznak ezen a memórián) | igen |
| `domain.verified` | egy saját domain ellenőrizve van, és a tanúsítványának kiállítása folyamatban van | igen |
| `certificate.issued` | egy saját domain él HTTPS-en keresztül | igen |
| `domain.failed` | egy saját domain beállítása elakadt, vagy eltűntek a rekordjai | igen |
| `domain.down` | egy élő saját domain már nem válaszol (három egymást követő külső ellenőrzés: nincs kapcsolat vagy 5xx); kiesésenként egyszer | igen |
| `domain.recovered` | a domain egy kiesés után újra válaszol; a `data.domain.down_minutes` a kiesés hossza | igen |
| `certificate.expiring` | egy élő saját domain tanúsítványa 7 napon belül lejár (a megújítás elakadt) | igen |
| `mail.domain_verified` | egy küldő domain az app-levelekhez készen áll | igen |
| `mail.domain_failed` | egy küldő domain nem tud küldeni (eltűntek a rekordok, lejárt a beállítás, szüneteltetve) | igen |
| `mail.suspended` | felfüggesztették az app-levelek küldését (a visszapattanások vagy a panaszok túllépték a küszöböt) | igen |
| `quota.warning` | egy korlát 80%-on áll | igen |
| `quota.reached` | elértél egy korlátot | igen |
| `project.plan_changed` | egy projekt másik csomagra váltott, például vissza az ingyenes csomagra, amikor egy fizetős szerződés lejárt | igen |
| `project.paused` | egy ingyenes projekt szünetel, miután 7 napig nem kapott valós forgalmat | mindig |
| `project.deletion_warning` | egy szüneteltetett ingyenes projekt 30 vagy 7 nap múlva törlődik; az adatairól friss export készül, amely elkészülte után 7 napig letölthető a projekt oldalán | mindig |
| `project.deleted` | egy szüneteltetett ingyenes projekt hat hónap után törlődött | mindig |
| `billing.payment_failed` | egy fizetés sikertelen volt | mindig |
| `database.backup_failed` | egy adatbázis folyamatos mentése hibára fut | igen |
| `database.restore_test_failed` | egy adatbázis havi visszaállítási tesztje sikertelen volt | igen |
| `database.restored` | egy visszaállítás befejeződött | nem |
| `security.scan_findings` | a telepítés előtti ellenőrzés titkot talált a kódban, kritikus sebezhetőséget, vagy egy commitolt `.env` fájlt | mindig |
| `maintenance.scheduled` | a Figala karbantartást jelentett be a platformon: legalább 5 nappal előre tervezve, sürgős biztonsági javításnál rövidebb értesítéssel; a `data.maintenance` tartalmazza a címet, a típust, a kezdést, a befejezést és az érintett komponenseket | mindig |
| `maintenance.reminder` | a bejelentett karbantartás 24 óra múlva kezdődik | mindig |
| `maintenance.canceled` | a bejelentett karbantartás elmarad; a `data.maintenance.cancel_reason` megmondja, miért | mindig |

A `service.crashed` és a `service.oom` szolgáltatásonként legfeljebb óránként egyszer érkezik, és mindkettő legfeljebb naponta egyszer ugyanarra
a telepítésre; nem érkeznek, amíg a szolgáltatás telepítés alatt áll, alszik vagy le van állítva. A telepítés közbeni összeomlás `deployment.failed` eseményként érkezik.

Az e-mailt nem lehet kikapcsolni ezeknél: a `billing.payment_failed`, a `security.scan_findings`, az ingyenes projektek eseményei
(`project.paused`, `project.deletion_warning`, `project.deleted`) és a platform karbantartása (`maintenance.*`; az aktuális
állapot és minden incidens a https://status.getfigala.com oldalon található). Egy új webhook-, Slack-, Discord- vagy Telegram-csatorna megkapja
a sikertelen és az élővé vált telepítéseket, az éles környezetben történt összeomlásokat és memóriahiány miatti újraindulásokat, a jóváhagyásra váró előnézeteket,
a domain-eseményeket, az ingyenes projektek eseményeit, a hibára futó mentéseket és visszaállítási teszteket, a biztonsági találatokat és a platform karbantartásait; ezt
eseményenként módosíthatod.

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

- Az `id` ugyanannak az eseménynek minden újrapróbálkozásánál azonos: minden `id`-t csak egyszer dolgozz fel.
- A `ping` a tesztesemény (az oldalon a **Teszt küldése** gombbal, vagy a `POST /v1/webhooks/{id}/test` hívással).
- Válaszolj bármilyen `2xx` kóddal 10 másodpercen belül. A Figala nem követi az átirányításokat.

## Az aláírás ellenőrzése

Az aláíró titok (`fgl_whsec_…`) egyszer jelenik meg: amikor létrehozod a webhookot, vagy lecseréled a titkát. Az aláírás:
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. A nyers törzsből számold ki, még a JSON feldolgozása előtt, és utasítsd el azt a
`t` értéket, amely 5 percnél többel eltér az órádtól.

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

Titokcsere után 24 órán át minden kérés két `v1` értéket tartalmaz, egyet az új és egyet az
előző titokkal, így úgy válthatsz át, hogy egyetlen eseményt sem veszítesz el.

## Újrapróbálkozások

A `2xx` választ nem kapó kézbesítést a Figala megismétli az esemény után nagyjából 1 perccel, 5 perccel, 30 perccel, 2 órával, 6 órával, 12 órával
és 24 órával (8 kísérlet). A `Retry-After` fejléces `429` választ a Figala tiszteletben tartja. 10 egymást követő sikertelen kézbesítés után
a csatorna letiltódik, és a tulajdonosok e-mailt kapnak; az oldalon kapcsold be újra. A Slack- és Discord-csatornák azonnal
letiltódnak, ha a cél megszűnt (a csatornát archiválták, vagy a webhookot törölték), a Telegram-csatornák pedig akkor, ha a botot
letiltották vagy eltávolították a csoportból. Egy csatorna utolsó 50 kézbesítése a válaszkóddal együtt megtalálható az oldalon
és a `GET /v1/notification-channels/{id}/deliveries` végponton; a sikerteleneket újra elküldheted.

## Webhook-címek

Az URL-nek `https://` előtaggal kell kezdődnie, nem tartalmazhat felhasználónevet vagy jelszót, a 443-as vagy egy 1024-65535 közötti portot kell használnia, és csak nyilvános
címekre oldódhat fel. Ezt a Figala a webhook hozzáadásakor és minden kérés előtt újra ellenőrzi, a kérés pedig
az ellenőrzött címre megy.

## Slack, Discord vagy Telegram bekötése

- **Slack:** a Slackben hozz létre egy bejövő webhookot a csatornához (egy appot, amelyben be van kapcsolva az Incoming Webhooks), másold ki
  az URL-jét, és illeszd be az oldalon a **Slack** résznél.
- **Discord:** a csatorna beállításaiban, az **Integrációk**, **Webhookok** alatt hozz létre egy webhookot, másold ki az URL-jét, és illeszd be a
  **Discord** résznél.
- **Telegram:** a **Telegram** résznél válaszd a **Bekötés** lehetőséget. A link megnyitja a Figala botot; nyomd meg az **Indítás** gombot (vagy válassz egy csoportot,
  amelyhez hozzáadod a botot). A link 30 percig érvényes, és egyszer használható.
