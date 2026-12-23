---
description: Draai je eigen n8n met PostgreSQL, HTTPS, webhooks, e-mail en back-ups: wat het nodig heeft, wat het op verschillende platforms kost en de configuratie waarmee je het op Figala deployt.
nav: n8n hosten met Postgres
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# n8n hosten met PostgreSQL

**Kort antwoord.** Een zelf gehoste n8n heeft één container nodig die nooit slaapt, ongeveer 1 GB geheugen, een PostgreSQL-database, een openbaar
HTTPS-adres voor de webhooks en een vaste encryptiesleutel. Op Figala zet de n8n-template dit allemaal in ongeveer twee minuten op met
Pro, 12 € per maand, en Postgres kan terug naar elke seconde van de laatste 14 dagen. Een eigen server of een platform dat elke
container draait, is goedkoper als je zelf voor de back-ups zorgt. n8n Cloud is de keuze als je n8n niet zelf wilt updaten.

Deze pagina is geschreven door Figala. De feiten over n8n komen uit de documentatie van n8n, de prijzen van de eigen pagina's van de aanbieders,
gelezen op 23 december 2026 en vermeld onder [Bronnen](sources.md#host-n8n-with-postgres).

## Waarom PostgreSQL

n8n gebruikt standaard SQLite: één bestand naast het programma. Het ondersteunt ook PostgreSQL 16, 17 en 18. Met PostgreSQL

- staan de workflows, de credentials en de geschiedenis van de uitvoeringen in een database met echte back-ups,
- kan de container worden vervangen of geüpdatet zonder dat je ze kwijtraakt,
- kun je later overstappen op queue-modus met meerdere workers.

## Wat n8n nodig heeft

| Benodigd | Waarom |
|---|---|
| Een container die altijd aan staat | een workflow met een schema of een webhook start niet op een slapende app |
| Ongeveer 1 GB geheugen | de editor en de uitvoeringen delen één proces |
| PostgreSQL | zie hierboven |
| Een vaste `N8N_ENCRYPTION_KEY` | n8n versleutelt er de opgeslagen credentials mee; met een nieuwe sleutel zijn ze niet te lezen |
| Het openbare adres in `N8N_WEBHOOK_URL` | anders toont n8n webhookadressen die niemand kan bereiken |
| SMTP | uitnodigingen en het opnieuw instellen van wachtwoorden |
| Een klein volume voor `/home/node/.n8n` | instellingen en bestanden die door workflows worden geschreven |

## Wat het kost

Per maand, zonder btw, voor één n8n en de bijbehorende PostgreSQL:

| Waar | Prijs | Wie updatet en back-ups maakt |
|---|---|---|
| **Figala** Pro | 12 € | Figala beheert Postgres en de back-ups ervan; jij wijzigt de n8n-versie |
| **Hostim.dev** | ongeveer 3.50 € | dagelijkse databaseback-ups, 7 dagen; jij wijzigt de n8n-versie |
| **Sliplane** Starter-server | 9 € | je eigen Postgres-container op dezelfde server, zonder beheerde back-ups; met beheerde Postgres 28 € |
| **Pethost** Starter | 9.99 € | nachtelijke snapshots; de machine heeft ruimte voor meer apps |
| **n8n Cloud** Starter | 20 €, jaarlijks gefactureerd | n8n doet alles; 2,500 uitvoeringen per maand |

Een zelf gehoste n8n heeft geen limiet op het aantal uitvoeringen. Op Figala gebruikt n8n het volledige geheugen van Pro, dus reken erop dat het een eigen project krijgt.

## Deploy het op Figala

De template staat op [figala.dev/templates](https://figala.dev/templates). Met de CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Of zeg tegen je agent:

<!-- prompt -->

> Deploy de n8n-template op Figala met een Postgres-database en geef me het adres.

<!-- /prompt -->

Je hebt er een betaald abonnement voor nodig, omdat n8n nooit slaapt en een volume heeft; het commando geeft je de link naar de checkout. Dit is wat
de template bevat, als je die liever in je eigen repository bewaart:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

De encryptiesleutel wordt één keer gegenereerd en blijft bij elke deployment hetzelfde. Toen we de template maten, antwoordde n8n 130 seconden na de start
op zijn health-adres, met de tabellen aangemaakt.

**De eerste bezoeker wordt de eigenaar van n8n.** Daarom blijft het adres voor iedereen behalve jou gesloten totdat je het
eigenaarsaccount hebt aangemaakt en het adres hebt opengesteld.

## Een bestaande n8n verhuizen

1. Stel de oude encryptiesleutel in op de nieuwe n8n: `figala env set N8N_ENCRYPTION_KEY`, met de waarde uit de oude `.env` of uit het
   bestand `config` in de map `.n8n` van de oude n8n. Zonder die sleutel zijn de opgeslagen credentials niet te lezen.
2. Als de oude n8n PostgreSQL gebruikt, kopieer je de database zoals beschreven in [Migreren vanaf een ander platform](../migrate.md); de
   workflows, de gebruikers en de credentials komen mee.
3. Als de oude n8n SQLite gebruikt, download je de workflows in de oude editor, importeer je ze in de nieuwe en voer je de credentials opnieuw in.
4. Open elke workflow die met een webhook start en wijzig het adres bij de dienst die de webhook aanroept.

Als je een Compose-bestand hebt, schrijft [de converter](../docker-compose.md) op basis daarvan de configuratie.

## Wanneer Figala niet de juiste plek is

- **Je hebt queue-modus met meerdere workers nodig.** Dat is een hoofd-n8n, workers en Valkey, meer dan het geheugen van Pro: reken op
  Business, 49 €.
- **Je biedt n8n aan je klanten aan.** De licentie van n8n staat je eigen interne gebruik toe, bij elke host.
- **Je workflows gebruiken elke dag uren processortijd.** Een eigen server is goedkoper.

## Vragen

### Kan n8n op een gratis abonnement draaien?

Niet op een bruikbare manier. Op het gratis abonnement van Figala gaat de app na 15 minuten zonder bezoeker slapen, en een schema binnen n8n maakt de app
niet wakker.

### Hoe update ik n8n?

Wijzig de versie in `image` en deploy. n8n stopt even, omdat twee kopieën niet hetzelfde volume kunnen gebruiken. Lees vóór een grote
stap de opmerkingen van n8n over breaking changes; als er iets misgaat, herstel je de database naar de minuut vóór de update en
ga je terug naar de vorige versie.

### Kan n8n mijn database bij een andere aanbieder bereiken?

Ja, uitgaande verbindingen zijn open, behalve op de SMTP-poorten 25, 465 en 587.
