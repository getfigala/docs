---
description: Meldingen van Figala via e-mail, webhook, Slack, Discord en Telegram: de events, het ondertekende webhookverzoek en hoe je het verifieert, nieuwe pogingen gedurende 24 uur, en hoe je elk kanaal koppelt.
nav: Meldingen en webhooks
updated: 2026-12-23
source: webhooks.md
source_hash: 1c53cdead4126fec
translation: machine
---
# Meldingen en webhooks

Figala laat het je weten wanneer iets je aandacht nodig heeft: een deployment is mislukt, een domein is live gegaan, een limiet is bijna bereikt, een
back-up mislukt. Elk event kan naar e-mail gaan, naar je eigen endpoint als ondertekende webhook, en naar Slack, Discord of
Telegram. Je kiest dit per event op de pagina **Meldingen** in de instellingen van je organisatie, of met de
[API](/docs/api).

## Kanalen

| Kanaal | Hoe je het koppelt | Wat er aankomt |
|---|---|---|
| E-mail | altijd aan | een bericht aan elke eigenaar en beheerder met een geverifieerd adres |
| Webhook | een https-URL van jou | een ondertekende JSON-`POST` voor elk event |
| Slack | de URL van een inkomende webhook (`https://hooks.slack.com/services/…`) | een kort bericht met een link |
| Discord | de webhook-URL van een kanaal (`https://discord.com/api/webhooks/…`) | een kort bericht met een link; vermeldingen staan uit |
| Telegram | een eenmalige link naar de Figala-bot, in een privéchat of een groep | een kort bericht met een link |

Een organisatie kan maximaal 10 kanalen hebben. Een nieuw Slack-, Discord- of Telegram-kanaal krijgt meteen een testbericht.
Bestemmingen worden versleuteld opgeslagen; het dashboard en de API tonen alleen de host en de laatste vier tekens.

## Events

| Event | Wanneer | Standaard per e-mail |
|---|---|---|
| `deployment.failed` | een build of een start is mislukt, in een willekeurige omgeving | ja |
| `deployment.succeeded` | een nieuwe deployment is live in productie | nee |
| `deployment.rolled_back` | een rollback is live in productie | nee |
| `deployment.created` | een deployment is in de wachtrij gezet | nee |
| `preview.approval_required` | een pull request vanuit een fork wacht op je goedkeuring | ja |
| `job.finished` | een eenmalige job is voltooid of mislukt | nee |
| `service.crashed` | een live service in productie blijft herstarten: 3 herstarts binnen 10 minuten, of 4 binnen 30; `data.restarts` bevat het aantal en het tijdvenster, `data.exit` de laatste exitcode | ja |
| `service.oom` | een live service in productie had geen geheugen meer en is herstart; `data.memory.limit_mb` is de limiet van de service, `data.memory.plan_limit_mb` het app-geheugen van het project binnen het abonnement, `data.memory.instances` het aantal instanties waarin de service draait (ze delen dat geheugen) | ja |
| `service.down` | een live app van een betaald project antwoordt niet meer op het `figala.app`-adres (drie controles op rij van buitenaf: geen verbinding of een 5xx); één keer per storing | ja |
| `service.recovered` | de app antwoordt weer na een storing; `data.outage.down_minutes` is de duur | ja |
| `service.errors` | veel verzoeken aan een live app van een betaald project eindigen met een serverfout: minstens 10 antwoorden met een 5xx binnen 5 minuten, en minstens 20% van het totaal; `data.errors` bevat het aantal, het aantal verzoeken en het percentage | ja |
| `domain.verified` | een eigen domein is geverifieerd en het certificaat wordt uitgegeven | ja |
| `certificate.issued` | een eigen domein is live via HTTPS | ja |
| `domain.failed` | de configuratie van een eigen domein zit vast of de records zijn verdwenen | ja |
| `domain.down` | een live eigen domein antwoordt niet meer (drie controles op rij van buitenaf: geen verbinding of een 5xx); één keer per storing | ja |
| `domain.recovered` | het domein antwoordt weer na een storing; `data.domain.down_minutes` is de duur | ja |
| `certificate.expiring` | het certificaat van een live eigen domein verloopt binnen 7 dagen (de verlenging zit vast) | ja |
| `mail.domain_verified` | een verzenddomein voor app-e-mail is klaar | ja |
| `mail.domain_failed` | een verzenddomein kan niet verzenden (records verdwenen, configuratie verlopen, gepauzeerd) | ja |
| `mail.suspended` | het verzenden van app-e-mail is opgeschort, of het gedeelde adres is voor het project gesloten (bounces of klachten boven de drempel) | ja |
| `quota.warning` | een limiet staat op 80% | ja |
| `quota.reached` | een limiet is bereikt | ja |
| `project.plan_changed` | een project is overgegaan naar een ander abonnement, bijvoorbeeld terug naar het gratis abonnement toen een betaald contract eindigde | ja |
| `project.paused` | een gratis project is gepauzeerd na 7 dagen zonder echt verkeer | altijd |
| `project.deletion_warning` | een gepauzeerd gratis project wordt over 30 of over 7 dagen verwijderd; er wordt een nieuwe export van de gegevens voorbereid, die na voltooiing 7 dagen te downloaden is op de projectpagina | altijd |
| `project.deleted` | een gepauzeerd gratis project is na zes maanden verwijderd | altijd |
| `billing.payment_failed` | een betaling is mislukt | altijd |
| `database.backup_failed` | de continue back-up van een database mislukt | ja |
| `database.restore_test_failed` | de maandelijkse hersteltest van een database is mislukt | ja |
| `database.restored` | een herstel is voltooid | nee |
| `security.scan_findings` | de controle vóór het deployen heeft een secret in de code, een kritieke kwetsbaarheid of een gecommitte `.env` gevonden | altijd |
| `maintenance.scheduled` | Figala heeft onderhoud van het platform aangekondigd: gepland onderhoud minstens 5 dagen vooraf, een dringende beveiligingsfix op kortere termijn; `data.maintenance` bevat de titel, het soort, het begin, het einde en de betrokken componenten | altijd |
| `maintenance.reminder` | het aangekondigde onderhoud begint over 24 uur | altijd |
| `maintenance.canceled` | het aangekondigde onderhoud gaat niet door; `data.maintenance.cancel_reason` vermeldt waarom | altijd |

`service.crashed`, `service.oom` en `service.errors` komen hoogstens één keer per uur per service, en elk ervan hoogstens één keer per
dag voor dezelfde deployment; ze blijven stil terwijl de service deployt, slaapt of gestopt is. Een crash tijdens een deployment komt binnen als
`deployment.failed`.

De uptimecontrole is één `GET /` per minuut vanaf een machine in Helsinki, buiten het platform. Een app met een live eigen domein wordt
op dat domein gecontroleerd (`domain.down`, `domain.recovered`), elke andere app van een betaald project op het `figala.app`-adres. Elk
antwoord onder 500 telt als bereikbaar, ook een inlogpagina of een 404. Apps van gratis projecten worden niet gecontroleerd: de verzoeken zouden ze
wakker houden.

E-mail kan niet worden uitgeschakeld voor `billing.payment_failed`, `security.scan_findings`, de events voor gratis projecten
(`project.paused`, `project.deletion_warning`, `project.deleted`) en platformonderhoud (`maintenance.*`; de actuele
status en elk incident staan op https://status.getfigala.com). Een nieuw webhook-, Slack-, Discord- of Telegram-kanaal krijgt
de mislukte en live deployments, storingen, serverfouten, crashes en herstarts door geheugentekort in productie, previews die op goedkeuring wachten,
domeinen, de events voor gratis projecten, mislukte back-ups en hersteltests, beveiligingsbevindingen en platformonderhoud; je kunt dit per
event wijzigen.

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

- `id` is bij elke nieuwe poging voor hetzelfde event gelijk: verwerk elke `id` één keer.
- `ping` is het testevent (via **Test versturen** op de pagina, of `POST /v1/webhooks/{id}/test`).
- Antwoord binnen 10 seconden met een willekeurige `2xx`. Redirects worden niet gevolgd.

## De handtekening verifiëren

Het ondertekeningssecret (`fgl_whsec_…`) wordt één keer getoond, wanneer je de webhook aanmaakt of het secret ervan roteert. De handtekening is
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Bereken deze over de onbewerkte body, voordat je de JSON parset, en weiger een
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

Na een rotatie van het secret bevat elk verzoek 24 uur lang twee `v1`-waarden, één met het nieuwe en één met het
vorige secret, zodat je kunt overstappen zonder een event te missen.

## Nieuwe pogingen

Een aflevering die geen `2xx` krijgt, wordt opnieuw geprobeerd ongeveer 1 minuut, 5 minuten, 30 minuten, 2 uur, 6 uur, 12 uur
en 24 uur na het event (8 pogingen). Een `429` met `Retry-After` wordt gerespecteerd. Na 10 mislukte afleveringen op rij
wordt het kanaal uitgeschakeld en krijgen de eigenaren een e-mail; schakel het op de pagina weer in. Slack- en Discord-kanalen worden
meteen uitgeschakeld wanneer de bestemming niet meer bestaat (het kanaal is gearchiveerd of de webhook verwijderd), Telegram wanneer de bot
is geblokkeerd of uit de groep is verwijderd. De laatste 50 afleveringen van een kanaal, met de responscode, staan op de pagina
en op `GET /v1/notification-channels/{id}/deliveries`; een mislukte aflevering kan opnieuw worden verstuurd.

## Webhookadressen

De URL moet beginnen met `https://`, mag geen gebruikersnaam of wachtwoord bevatten, moet poort 443 of 1024-65535 gebruiken en mag alleen naar openbare
adressen verwijzen. Dit wordt gecontroleerd wanneer je de webhook toevoegt en opnieuw vóór elk verzoek, en het verzoek gaat naar het
adres dat is gecontroleerd.

## Slack, Discord of Telegram koppelen

- **Slack:** maak in Slack een inkomende webhook voor het kanaal aan (een app waarin Incoming Webhooks is ingeschakeld), kopieer de
  URL en plak die op de pagina onder **Slack**.
- **Discord:** maak in de kanaalinstellingen, **Integraties**, **Webhooks**, een webhook aan, kopieer de URL en plak die onder
  **Discord**.
- **Telegram:** kies **Koppelen** onder **Telegram**. De link opent de Figala-bot; druk op **Start** (of kies een groep om
  de bot aan toe te voegen). De link is 30 minuten geldig en werkt één keer.
