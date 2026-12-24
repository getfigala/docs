---
description: Alle limieten van Figala op één plek, eerlijk op een rij: de edge, de sandbox, builds, geheugen, databases, logs, e-mail, namen en wat Figala niet doet.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Limieten

Wat Figala niet kan, en de getallen waarbinnen je app moet passen. De limieten die met het abonnement meegroeien, staan op de
[prijspagina](https://figala.dev/pricing.md); deze pagina noemt de limieten die overal gelden, en wat je aan elk ervan kunt doen.

## Requests (de edge)

Elke request gaat via de edge van Cloudflare en een Cloudflare Tunnel naar de servers in Neurenberg.

| Wat | Limiet | Wat je kunt doen |
|---|---|---|
| Body van de request | 100 MB | Upload grote bestanden rechtstreeks naar [bestandsopslag](storage.md#large-uploads) met een presigned URL. |
| Tijd tot de eerste byte van de response | 125 seconden | Stream de response, of verplaats het werk naar een [job](cli.md#figala-job) of een worker en poll het resultaat. |
| SSE en WebSocket | blijven open, maar stuur minstens elke 30 seconden een heartbeat | Een inactieve verbinding wordt door de edge gesloten. |
| Cookies onder `figala.app` | niet van elkaar geïsoleerd tussen apps | `figala.app` staat nog niet op de Public Suffix List: zet nooit een cookie op `figala.app` zelf, en gebruik je eigen domein voor een app met inloggen of betalingen. |
| Het adres van de bezoeker | `CF-Connecting-IP` | De eerste waarde in `X-Forwarded-For` wordt door de bezoeker geschreven en kan vervalst worden. |

## De sandbox

Apps en builds draaien onder gVisor, een sandbox tussen je code en de kernel van de server.

- **Geen raw ICMP**: `ping` werkt niet vanuit een app (een uptimecheck via HTTP wel).
- **Geen Docker in de app**, geen privileged containers, geen kernelmodules.
- **Uitgaande verbindingen zijn alleen IPv4**, en de poorten 25, 465 en 587 zijn naar het internet gesloten: verstuur mail via
  [app-e-mail](email.md) of de HTTP API van een provider.
- **Geheugen is een harde limiet.** Daarboven wordt de app herstart (`deploy.oom`); de factuur groeit nooit.
- **Images die voor musl (Alpine) gebouwd zijn, zijn trager** onder gVisor dan glibc-images (Debian, Ubuntu): kies bij voorkeur een glibc-base-image.

## Builds

| Wat | Limiet |
|---|---|
| Machine | 2 vCPU en 2 GiB geheugen per build; een build die meer nodig heeft, mislukt met `build.oom` |
| Tijd | 15 minuten (`build.timeout`) |
| Upload (`figala deploy`) | 100 MB ingepakt, 1 GB uitgepakt, 100,000 bestanden |
| Een upload wacht | 24 uur op zijn build |
| Buildminuten en gelijktijdige builds | volgens het abonnement |

De dependency-cache maakt de volgende build sneller; de eerste build van een project is een koude build.

## Services

- **Geheugen** wordt gedeeld door de services van een project, geteld als grootte × instanties, binnen het abonnement (gratis 512 MB, Pro
  1 GB, Business 4 GB, bijvoorbeeld twee instanties van 2 GB). Een service krijgt `256mb`, `512mb`, `1gb`, `2gb` of `4gb` (`size` in `figala.toml`).
- **0-10 instanties** per service (`replicas`). Zonder deze instelling beslist het abonnement: op Business draait in de productieomgeving
  een web-, static- of image-service zonder volume **2 instanties op afzonderlijke machines**; al het andere draait er 1
  (previews, workers, cronjobs, services met een volume, elk ander abonnement). `replicas = 1` draait er één. Een service met een volume
  heeft één instantie, en een nieuwe versie vervangt die met een korte onderbreking.
- **Cron**-schema's bestaan uit vijf velden, in UTC.
- **Eenmalige jobs**: maximaal drie tegelijk per project, elk maximaal een uur.
- **Eén regio**: Neurenberg, Duitsland. Er is geen tweede regio en geen edge-functie.

## Data

- **Eén database per omgeving** (Postgres; MariaDB en Valkey vanaf het Pro-abonnement). Herstel naar een tijdstip is er
  alleen voor Postgres; MariaDB herstelt de laatste dagelijkse dump, Valkey de laatste uurlijkse snapshot.
- **Preview-databases** beginnen leeg en er wordt geen back-up van gemaakt.
- **Vijf buckets** per project.
- **Logs** worden 30 dagen bewaard; met het gratis abonnement kun je de laatste dag doorzoeken. Boven het maandelijkse logvolume van het abonnement wordt tot het einde van de maand
  één op de tien regels bewaard; de app blijft draaien.

## E-mail

Alleen transactioneel: geen mailboxen, geen doorsturen, geen nieuwsbrieven of bulkmail. Eén ontvanger per bericht, maximaal
10 MB, en een maandelijks aantal volgens het abonnement. [App-e-mail](email.md#limits).

## Namen

- De naam van een project is 3-24 tekens lang, die van een service en een database 1-20: `[a-z0-9-]`, beginnend met een letter, zonder
  `--`. Een naam is uniek binnen heel Figala, omdat hij deel uitmaakt van het adres.
- Namen als `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` zijn gereserveerd; dat geldt ook voor elke servicenaam die begint
  met `pg-`.

## Support

E-mailsupport loopt via `support@figala.dev`, vanaf het adres van je Figala-account (zo wordt je abonnement
herkend). Pro, Studio en Agency krijgen binnen 1 werkdag antwoord, Business binnen 4 kantooruren en als eerste in de
wachtrij. Kantooruren zijn maandag tot en met vrijdag, 9:00-17:00 Hongaarse tijd (Europe/Budapest), behalve op Hongaarse feestdagen;
één werkdag is 8 kantooruren. Het gratis abonnement heeft geen e-mailsupport: daar helpen de documentatie en de foutverklaring
(`figala deploy` toont die als een deployment mislukt; via MCP is dat `explain_failure`). Betaalde hulp van een expert vind je in het dashboard, naast een mislukte deployment.

Op de pagina van een mislukte deployment kan het dashboard ook een AI-systeem vragen waarom die mislukt is. Dit is als AI gemarkeerd, en het
taalmodel (Anthropic, in de Verenigde Staten) krijgt het einde van de logs van de deployment, de laatste 100 regels met de secrets van je
project verwijderd, en de regelgebaseerde diagnose. Het antwoordt in jouw taal en kan zich vergissen. Eén antwoord per
deployment, maximaal 10 per maand per organisatie zonder abonnement en 50 met een abonnement; de teller wordt op de 1e van
de maand (UTC) teruggezet. Agents gebruiken de regelgebaseerde `explain_failure`: het zijn zelf taalmodellen.

## Wat Figala niet doet

GPU's en het draaien van AI-modellen, edge-functies, Windows-containers, mailboxen en het doorsturen van e-mail, het beheren van je DNS-zone,
en telefonische support 24/7. Figala koopt nog geen domeinen voor je.
