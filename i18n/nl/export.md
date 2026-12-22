---
description: Exporteer een Figala-project en stap over naar een andere aanbieder of je eigen infrastructuur, of vertrek met wissing (EU-dataverordening): de inhoud en formaten van de export, de herstelcommando's, de stappen voor de overstap, de bekende beperkingen en de open interfaces.
nav: Export en overstappen
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Export en overstappen

Alles wat je op Figala draait, kun je er kosteloos, op elk moment en zonder voorafgaande melding uithalen. Deze pagina is het exitplan
onder de EU-dataverordening (Verordening (EU) 2023/2854, artikelen 25 en 26): de procedure, de tools, de formaten, de bekende
beperkingen en hoe je de benodigde tijd inschat. De contractuele kant staat in de [Voorwaarden voor overstappen en export](/legal/switching).

## Een export starten

Eén export bevat het hele project: elke database, elk volume, elke variabele, de instellingen en de laatst geüploade broncode.

| Waar | Hoe |
|---|---|
| Dashboard | in het project onder Settings, Export |
| CLI | `figala export --download ./export` (wacht en slaat daarna elk onderdeel op in de map) |
| API | `POST /v1/projects/{id}/export`, daarna `GET /v1/exports/{id}` tot `status` gelijk is aan `ready` |
| MCP | `export_project` |

Alleen eigenaren en admins kunnen een export starten, omdat die alle secrets bevat. De onderdelen worden samengesteld uit verse snapshots
en blijven 7 dagen downloadbaar. `GET /v1/exports/{id}` geeft voor elk afgerond onderdeel een ondertekende link die één uur geldig is;
elk verzoek levert nieuwe links op en wordt vastgelegd in de auditlog.

## Wat erin zit

| Pad in de export | Inhoud | Formaat en standaard | Herstellen |
|---|---|---|---|
| `figala.toml` | services, databases, volumes, bestandsopslag, instellingen voor app-e-mail | TOML 1.0; het schema staat in [figala.toml](/docs/figala-toml) | wordt gelezen door `figala deploy`, of vertaal het naar de configuratie van je nieuwe platform |
| `variables.json` | de variabelen van elke scope, met de secrets | JSON (RFC 8259) | importeer het in de secretopslag van het nieuwe platform |
| `env/<service>.env` | de opgeloste runtimevariabelen van elke service | dotenv (`KEY=value`, één per regel) | `--env-file` in Docker, of lees het in met source |
| `databases/<name>.dump` | Postgres-database | Postgres-dump in custom format | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | MariaDB-database | SQL-dump, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | Valkey-database | RDB-bestand (Valkey en Redis) | plaats het vóór het starten als `dump.rdb` in de datamap |
| `volumes/<name>.tar.gz` | een volume | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (als root blijven eigenaren en rechten behouden) |
| `file-storage/<bucket>.json` | de lijst met objecten in elke bucket | JSON | kopieer de objecten met de S3-sleutel van de bucket (zie hieronder) |
| `source/` | de laatst geüploade broncode van elke service | de bestanden zoals ze zijn geüpload | build het op het nieuwe platform; code van GitHub blijft in je repository |
| `manifest.json`, `README.md` | de onderdelen met hun grootte, de stappen hierboven | JSON, Markdown | |

De objecten in de bestandsopslag worden niet naar de export gekopieerd: ze blijven in de bucket tot het account wordt verwijderd, en
je kopieert ze rechtstreeks met een willekeurige S3-tool. Haal de sleutel van de bucket op met `GET /v1/buckets/{id}/credentials`, en daarna bijvoorbeeld:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Wat je nog meer kunt meenemen

| Gegevens | Hoe |
|---|---|
| Container-image van de draaiende versie | op verzoek, kosteloos: schrijf naar support@figala.dev met het project en de service. Je krijgt een OCI-image-archief (OCI Image Format Specification), te laden met `docker load`, `podman load` of `skopeo copy oci-archive:...` |
| App-, build- en deploymentlogs | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (binnen de bewaartermijn van het abonnement) |
| Deploymentgeschiedenis, gebruik, domeinen, leden en rollen, meldingsinstellingen, auditlog | de API, als JSON ([API](/docs/api)) |
| Afleverlog en suppressielijst van app-e-mail | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Facturen | PDF, op de pagina Billing |

Niet exporteerbaar, omdat ze alleen de interne werking van het platform betreffen: de interne logs en metrics van de
eigen componenten van het platform, de configuratie van onze infrastructuur, onze regels voor misbruikdetectie en onze software. De
privésleutels waarmee je app-e-mail wordt ondertekend, blijven bij ons; de nieuwe aanbieder maakt zijn eigen sleutels aan.

## Overstappen of vertrekken

Gebruik de overstapoptie van het opzeggingsformulier (Billing, End contracts here), of
`POST /v1/orgs/{org}/cancellations` met `switching`, of schrijf naar legal@figala.dev. Dit werkt voor het hele abonnement of
voor één project.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Wat er gebeurt |
|---|---|
| `provider` | overstappen naar een andere aanbieder: de opzegtermijn (de rest van de betaalde periode, maximaal twee maanden, ook bij jaarlijkse facturering), daarna de overgangsperiode die je hebt gekozen (0-30 dagen) tegen het gebruikelijke tarief |
| `on_premises` | verhuizen naar je eigen infrastructuur: hetzelfde als `provider` |
| `erase` | vertrekken zonder over te stappen: het contract eindigt aan het einde van de opzegtermijn en de gegevens worden direct daarna gewist (op verzoek kunnen ze nog 7 dagen worden hersteld); met `keep_data: true` blijven ze in plaats daarvan 76 dagen downloadbaar |

Tijdens de overstap:

- **De overstap is voltooid:** `POST /v1/orgs/{org}/cancellations/{id}/completed`, of de knop op de pagina Billing. Het
  contract eindigt dan zo snel mogelijk: aan het einde van de opzegtermijn, of ongeveer een uur later als die al voorbij is.
- **Niet voltooid:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. Het contract loopt tegen het gebruikelijke tarief door tot
  je een nieuwe overstapmelding stuurt; er stopt niets en er wordt niets gewist. Schrijf naar support@figala.dev over wat er vastliep.
- **Meer tijd:** `POST /v1/orgs/{org}/cancellations/{id}/transition` met `ends_at`. Je kunt de overgangsperiode één keer verlengen, met maximaal 12
  maanden, en inkorten tot het einde van de opzegtermijn, tot uiterlijk één uur voor het einde.
- Zonder bericht geldt de overstap aan het einde van de overgangsperiode als voltooid; zeven dagen daarvoor vragen we het je per e-mail.

Na het einde worden al betaalde kosten voor de periode na het einde terugbetaald met een creditnota. Een project dat is overgestapt, gaat niet
terug naar het gratis abonnement, tenzij je `stay_free: true` instelt; het stopt en de gegevens ervan kunnen 76 dagen worden geëxporteerd. Daarna worden de
gegevens gewist; op verzoek kunnen ze nog 7 dagen worden hersteld, daarna worden ze definitief gewist, inclusief de backups, en dat
bevestigen we per e-mail. Facturen bewaren we zoals de wet vereist.

## De procedure

1. **Bereid het doel voor.** Maak de services, databases en buckets aan op het nieuwe platform; `figala.toml` geeft aan wat je nodig hebt.
2. **Proefexport.** Voer vroeg één export uit: `manifest.json` toont de grootte van elk onderdeel en de export laat zien hoe lang hij duurde.
   Dit is je tijdsinschatting voor de definitieve run.
3. **Regel eerst e-mail.** App-e-mail stopt zodra de records van je domein niet meer naar ons wijzen: stel de nieuwe afzender in voordat
   je het domein verhuist.
4. **Stop schrijfacties, laatste export.** Een export is een snapshot: wat je app daarna schrijft, zit er niet in. Zet de app in
   onderhoudsmodus of schaal hem naar nul (`figala scale 0 --service <service>`), en exporteer daarna opnieuw.
5. **Herstel** met de commando's in de tabel hierboven, en kopieer de bestandsopslag.
6. **Verhuis de domeinen.** Verlaag de TTL van het DNS-record een dag van tevoren; resolvers kunnen het oude adres gebruiken tot de oude TTL is verlopen.
7. **Laat ons weten** dat de overstap is voltooid.

## De tijd inschatten

De tijd is grotendeels de omvang van de gegevens gedeeld door de snelheid van de traagste schakel: onze export, je download en het
herstel op het doel. De `manifest.json` van de export geeft de grootte van elk onderdeel, en een proefexport geeft de duur aan
onze kant (`started_at` en `finished_at` van `GET /v1/exports/{id}`). De hersteltijd van Postgres hangt af van de indexen; `pg_restore --jobs=<n>` herstelt tabellen parallel. Bij een grote
bestandsopslag is het rechtstreeks kopiëren van de objecten uit de bucket met `rclone copy --transfers=<n>` het snelst.

## Een project verwijderen en herstellen

Als je een project verwijdert (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`), stoppen de apps ervan direct en worden
de openbare adressen, de eigen domeinen, de app-e-maildomeinen en de SMTP-inloggegevens verwijderd. De volumes, databases, bestandsopslag,
variabelen, images en backups blijven 7 dagen bewaard, en het project kan worden hersteld:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

Het herstelde project heeft de gegevens die het had op het moment van verwijderen, en de apps starten opnieuw. Voeg de eigen domeinen opnieuw toe
(`figala domains add <host>`; ze blijven 30 dagen gereserveerd voor je organisatie), en ook de app-e-maildomeinen en
SMTP-inloggegevens. Een betaald project blijft betaald als de betaalde periode nog niet is afgelopen; anders gaat het terug naar het gratis abonnement als het
daarin past, of blijft het gestopt tot je opnieuw een abonnement afsluit.

Na 7 dagen wordt het project definitief verwijderd, inclusief de backups. Om het direct te wissen, zonder de 7 dagen:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`), of voor een project dat al is
verwijderd `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). De namespace, volumes en
databases verdwijnen binnen enkele minuten, de bestandsopslag en backups binnen een uur, de images binnen een dag. Dit kan niet ongedaan worden gemaakt.

Een verwijderde service kan ook 7 dagen lang worden hersteld, met het volume en het adres: `figala services deleted`, daarna
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Open interfaces en standaarden

| Interface | Specificatie |
|---|---|
| REST API | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | het PostgreSQL frontend/backend-protocol, standaardclients en `pg_dump` |
| MariaDB | het MariaDB client/server-protocol, standaardclients |
| Bestandsopslag | de Amazon S3 API (de subset die Cloudflare R2 ondersteunt) |
| App-e-mail | SMTP (RFC 5321) met TLS |
| Container-images | OCI Image Format Specification en OCI Distribution Specification |
| Databestanden | JSON (RFC 8259), TOML 1.0, tar en gzip (RFC 1952), dotenv |

Ze zijn allemaal open en kosteloos, voor jou en voor de aanbieder waarnaar je overstapt.
