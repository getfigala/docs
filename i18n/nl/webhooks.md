---
description: Meldingen van Figala per e-mail, webhook, Slack, Discord en Telegram: de events, het ondertekende webhookverzoek en hoe je het verifieert, herhaalpogingen gedurende 24 uur, en hoe je elk kanaal koppelt.
nav: Meldingen en webhooks
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Meldingen en webhooks

Figala laat je weten wanneer iets je aandacht nodig heeft: een deployment is mislukt, een domein is live gegaan, een limiet is bijna bereikt, een
back-up mislukt. Elk event kan naar e-mail gaan, als ondertekende webhook naar je eigen endpoint, en naar Slack, Discord of
Telegram. Je kiest per event op de pagina **Meldingen** in de instellingen van je organisatie, of met de
[API](/docs/api).

## Kanalen

| Kanaal | Hoe je koppelt | Wat er binnenkomt |
|---|---|---|
| E-mail | altijd aan | een bericht aan elke eigenaar en admin met een geverifieerd adres |
| Webhook | een https-URL van jezelf | een ondertekende JSON-`POST` per event |
| Slack | een URL van een incoming webhook (`https://hooks.slack.com/services/…`) | een kort bericht met een link |
| Discord | een webhook-URL van het kanaal (`https://discord.com/api/webhooks/…`) | een kort bericht met een link; mentions staan uit |
| Telegram | een eenmalige link naar de Figala-bot, in een privéchat of een groep | een kort bericht met een link |

Een organisatie kan maximaal 10 kanalen hebben. Een nieuw Slack-, Discord- of Telegram-kanaal krijgt meteen een testbericht.
Bestemmingen worden versleuteld opgeslagen; het dashboard en de API tonen alleen de host en de laatste vier tekens.

## Events

| Event | Wanneer | Standaard per e-mail |
|---|---|---|
| `deployment.failed` | een build of een start is mislukt, in elke omgeving | ja |
| `deployment.succeeded` | een nieuwe deployment is live in productie | nee |
| `deployment.rolled_back` | een rollback is live in productie | nee |
| `deployment.created` | een deployment is in de wachtrij gezet | nee |
| `preview.approval_required` | een pull request vanuit een fork wacht op je goedkeuring | ja |
| `job.finished` | een eenmalige job is klaar of mislukt | nee |
| `service.crashed` | een live service in productie blijft herstarten: 3 herstarts binnen 10 minuten, of 4 binnen 30; `data.restarts` bevat het aantal en het tijdvenster, `data.exit` de laatste exitcode | ja |
| `service.oom` | een live service in productie had geen geheugen meer en is herstart; `data.memory.limit_mb` is de limiet van de service, `data.memory.plan_limit_mb` het app-geheugen van het project binnen het abonnement, `data.memory.instances` het aantal instances waarin de service draait (die delen dat geheugen) | ja |
| `domain.verified` | een eigen domein is geverifieerd en het certificaat wordt uitgegeven | ja |
| `certificate.issued` | een eigen domein is live via HTTPS | ja |
| `domain.failed` | het instellen van een eigen domein loopt vast of de records zijn verdwenen | ja |
| `domain.down` | een live eigen domein reageert niet meer (drie controles op rij van buitenaf: geen verbinding of een 5xx); één keer per storing | ja |
| `domain.recovered` | het domein reageert weer na een storing; `data.domain.down_minutes` is de duur | ja |
| `certificate.expiring` | het certificaat van een live eigen domein verloopt binnen 7 dagen (de verlenging loopt vast) | ja |
| `mail.domain_verified` | een verzenddomein voor app-e-mail is klaar | ja |
| `mail.domain_failed` | een verzenddomein kan niet verzenden (records verdwenen, instelling verlopen, gepauzeerd) | ja |
| `mail.suspended` | het verzenden van app-e-mail is opgeschort (bounces of klachten boven de drempel) | ja |
| `quota.warning` | een limiet staat op 80% | ja |
| `quota.reached` | een limiet is bereikt | ja |
| `project.plan_changed` | een project is naar een ander abonnement gegaan, bijvoorbeeld terug naar het gratis abonnement toen een betaald contract afliep | ja |
| `project.paused` | een gratis project is gepauzeerd na 7 dagen zonder echt verkeer | altijd |
| `project.deletion_warning` | een gepauzeerd gratis project wordt over 30 of over 7 dagen verwijderd; er wordt een nieuwe export van de gegevens voorbereid, die zodra hij klaar is 7 dagen te downloaden is op de projectpagina | altijd |
| `project.deleted` | een gepauzeerd gratis project is na zes maanden verwijderd | altijd |
| `billing.payment_failed` | een betaling is mislukt | altijd |
| `database.backup_failed` | de continue back-up van een database mislukt | ja |
| `database.restore_test_failed` | de maandelijkse hersteltest van een database is mislukt | ja |
| `database.restored` | een herstel is voltooid | nee |
| `security.scan_findings` | de controle vóór het deployen heeft een secret in de code, een kritieke kwetsbaarheid of een gecommitte `.env` gevonden | altijd |
| `maintenance.scheduled` | Figala heeft onderhoud aan het platform aangekondigd: minstens 5 dagen vooraf gepland, een dringende beveiligingsfix met kortere aankondiging; `data.maintenance` bevat de titel, het soort, het begin, het einde en de getroffen componenten | altijd |
| `maintenance.reminder` | het aangekondigde onderhoud begint over 24 uur | altijd |
| `maintenance.canceled` | het aangekondigde onderhoud gaat niet door; `data.maintenance.cancel_reason` geeft de reden | altijd |

`service.crashed` en `service.oom` komen hoogstens één keer per uur per service, en elk van beide hoogstens één keer per dag voor dezelfde
deployment; ze blijven stil zolang de service deployt, slaapt of gestopt is. Een crash tijdens het deployen komt binnen als `deployment.failed`.

E-mail kan niet worden uitgezet voor `billing.payment_failed`, `security.scan_findings`, de events van gratis projecten
(`project.paused`, `project.deletion_warning`, `project.deleted`) en platformonderhoud (`maintenance.*`; de live
status en elk incident staan op https://status.getfigala.com). Een nieuw webhook-, Slack-, Discord- of Telegram-kanaal krijgt
de mislukte en live gegane deployments, crashes en herstarts wegens geheugentekort in productie, previews die op goedkeuring wachten,
domeinen, de events van gratis projecten, mislukte back-ups en hersteltests, beveiligingsbevindingen en platformonderhoud; je kunt dit per
event aanpassen.

## Het webhookverzoek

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

- `id` is bij elke herhaalpoging van hetzelfde event gelijk: verwerk elke `id` één keer.
- `ping` is het testevent (via **Test versturen** op de pagina, of `POST /v1/webhooks/{id}/test`).
- Antwoord binnen 10 seconden met een willekeurige `2xx`. Redirects worden niet gevolgd.

## De handtekening verifiëren

Het ondertekeningssecret (`fgl_whsec_…`) wordt één keer getoond, wanneer je de webhook aanmaakt of het secret roteert. De handtekening is
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Bereken die over de ruwe body, vóór het parsen van de JSON, en weiger een
`t` die meer dan 5 minuten van je klok afwijkt.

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

Na het roteren van een secret bevat elk verzoek 24 uur lang twee `v1`-waarden, één met het nieuwe en één met het
vorige secret, zodat je kunt overstappen zonder een event te missen.

## Herhaalpogingen

Een bezorging die geen `2xx` krijgt, wordt opnieuw geprobeerd na ongeveer 1 minuut, 5 minuten, 30 minuten, 2 uur, 6 uur, 12 uur
en 24 uur na het event (8 pogingen). Een `429` met `Retry-After` wordt gerespecteerd. Na 10 mislukte bezorgingen op rij
wordt het kanaal uitgeschakeld en krijgen de eigenaren een e-mail; schakel het op de pagina weer in. Slack- en Discord-kanalen worden
direct uitgeschakeld wanneer de bestemming verdwenen is (het kanaal is gearchiveerd of de webhook verwijderd), Telegram wanneer de bot
is geblokkeerd of uit de groep is verwijderd. De laatste 50 bezorgingen van een kanaal, met de responscode, staan op de pagina
en op `GET /v1/notification-channels/{id}/deliveries`; een mislukte bezorging kun je opnieuw versturen.

## Webhookadressen

De URL moet beginnen met `https://`, mag geen gebruikersnaam of wachtwoord bevatten, moet poort 443 of 1024-65535 gebruiken en mag alleen naar publieke
adressen resolven. Dit wordt gecontroleerd wanneer je de webhook toevoegt en opnieuw vóór elk verzoek, en het verzoek gaat naar het
adres dat is gecontroleerd.

## Slack, Discord of Telegram koppelen

- **Slack:** maak in Slack een incoming webhook voor het kanaal aan (een app waarin Incoming Webhooks aanstaat), kopieer de
  URL en plak die op de pagina onder **Slack**.
- **Discord:** maak in de kanaalinstellingen, **Integraties**, **Webhooks**, een webhook aan, kopieer de URL en plak die onder
  **Discord**.
- **Telegram:** kies **Koppelen** onder **Telegram**. De link opent de Figala-bot; druk op **Start** (of kies een groep waaraan je de bot
  toevoegt). De link is 30 minuten geldig en werkt één keer.
