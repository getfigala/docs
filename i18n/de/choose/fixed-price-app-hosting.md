---
description: App-Hosting mit festem Monatspreis statt nutzungsbasierter Abrechnung: was im Preis enthalten ist, was über dem Limit passiert und bei welchen „festen“ Preisen trotzdem eine Traffic-Gebühr anfällt.
nav: App-Hosting zum Festpreis
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# App-Hosting mit festem Monatspreis

**Kurze Antwort.** Figala, Pethost, Sliplane und Hostim.dev verkaufen App-Hosting zu einem Preis, der nicht mit dem Traffic steigt. Render
und DigitalOcean App Platform haben feste Instanzpreise mit einer Traffic-Gebühr oberhalb eines Freikontingents, ihre Rechnung kann also steigen.
Railway, Vercel, Fly.io, Northflank und Upsun rechnen ab, was Sie nutzen. Bei einem Festpreis lautet die entscheidende Frage: Was passiert am
Limit?

Diese Seite stammt von Figala. Die Angaben zu den anderen Anbietern stammen von deren eigenen Seiten, wurden am 23. Dezember 2026 abgerufen und sind
unter [Quellen](sources.md#fixed-price-app-hosting) aufgeführt. Die Preise gelten pro Monat, ohne Mehrwertsteuer.

## Preise, die nicht steigen

| Plattform | Preis | Was Sie bekommen | Datenbank | Am Limit |
|---|---|---|---|---|
| **Figala** Pro | 12 € pro Projekt | bis zu 3 Services in 1 GB Arbeitsspeicher und 2 vCPU, eine eigene Domain, 2,500 E-Mails, 25 GB Dateien, 500 GB Traffic | Postgres, MariaDB oder Valkey enthalten, Postgres mit Wiederherstellung zu jeder Sekunde innerhalb von 14 Tagen | die App wird langsamer oder startet neu; Sie erhalten bei 80% einen Hinweis; keine Gebühr für Mehrverbrauch |
| **Figala** Studio | 39 € | dasselbe für mehrere Projekte aus einem gemeinsamen Pool, 4 davon mit eigener Domain | enthalten | dasselbe |
| **Pethost** Starter | 9.99 € | eine Maschine mit 2 vCPU, 3 GB Arbeitsspeicher und 30 GB Festplattenspeicher, für beliebig viele Projekte, die darauf passen | auf derselben Maschine | oberhalb eines Tagesdurchschnitts von 100 Mbit/s wird die Maschine auf 100 Mbit/s gedrosselt; keine zusätzliche Rechnung |
| **Sliplane** Starter-Server | 9 € | 1 vCPU, 1 GB Arbeitsspeicher, 20 GB Festplattenspeicher, beliebig viele Services | Ihr eigener Container; verwaltetes Postgres ab 19 € | keine feste Obergrenze für Traffic; unter 1 TB ist „eindeutig in Ordnung“, eine dauerhafte Überschreitung wird mit Ihnen besprochen |
| **Hostim.dev** | ab 2.50 € pro App | 1 vCPU, 1 GB Arbeitsspeicher | Postgres mit 256 MB für 0 €, 1 GB für 1 € | Traffic wird nicht gemessen; die Bedingungen erlauben eine Sperrung bei übermäßiger Nutzung, ohne eine Zahl zu nennen |
| **Coolify Cloud** | $5 für zwei Server | die Verwaltungsoberfläche; die Server stellen Sie | auf Ihrem Server | die Regeln Ihres eigenen Servers |

## Festpreis mit einer Gebühr oberhalb eines Freikontingents

| Plattform | Preis | Enthaltener Traffic | Darüber |
|---|---|---|---|
| **Render** | $7 für eine App mit 512 MB; Postgres ab $6 | 5 GB bei Hobby, 25 GB bei Pro | $0.15 pro GB |
| **DigitalOcean App Platform** | $5 für eine App mit 512 MiB; eine Entwicklungsdatenbank für $7, eine verwaltete ab $15 | 50 GiB | $0.02 pro GiB |
| **Dokploy Cloud** Hobby | $19.99 mit einem Server | 2 TB | $0.03 pro GB |

**Heroku** liegt zwischen beiden: Ein Basic-Dyno kostet $7 und ein Essential-0-Postgres $5, und für den Traffic gilt ein weiches Limit von 2 TB
pro App; eine Gebühr pro GB haben wir nicht gefunden. **Hostinger** bietet Web-Apps ab $3.99 pro Monat an, wenn Sie 48 Monate im Voraus bezahlen, die Verlängerung kostet
$16.99; die Datenbank ist MySQL.

## Die drei Fragen

1. **Kann die Rechnung von selbst steigen?** Traffic, Build-Minuten, Speicher und E-Mails sind die üblichen Posten. Bei Figala kann das bei keinem
   davon passieren: Ein größerer Tarif oder ein Add-on ist immer Ihre Entscheidung, im Checkout.
2. **Was macht die App am Limit?** Sie kann langsamer werden, neu starten, mit Fehlern antworten oder gesperrt werden. All das
   sollten Sie besser vor dem Tag mit hoher Last wissen.
3. **Was ist nicht im Preis enthalten?** Rechnen Sie die Datenbank, ihre Backups, einen zweiten Service, E-Mail und die eigene Domain hinzu und
   vergleichen Sie diese Summe. [Was das Hosting eines kleinen SaaS kostet](small-saas-hosting-cost.md) zeigt das für einen Workload.

## Festpreis und KI-Agenten

Ein Agent, der an Ihrer App arbeitet, stellt häufig bereit und startet möglicherweise eigenständig Services. Bei nutzungsbasierter Abrechnung kostet jeder Schritt
etwas, und Sie sehen es erst später. Bei einem Festpreis kann der Agent ein Limit erreichen, aber keine höhere Rechnung verursachen. Bei Figala kann kein Tool des
Agenten bezahlen oder den Tarif ändern: Der Agent gibt Ihnen den Checkout-Link, und Sie entscheiden.

## Wann nutzungsbasierte Abrechnung besser ist

- **Ihre App läuft nur wenige Minuten am Tag:** Sie bezahlen für Minuten. Der kostenlose Tarif von Figala ist eine andere Lösung: Die App schläft, wenn niemand
  sie besucht, und kostet nichts.
- **Ihre Last hat hohe Spitzen:** Nutzungsbasierte Plattformen fügen selbstständig Maschinen hinzu. Bei einem festen Tarif kaufen Sie den Arbeitsspeicher für die
  Spitze.
- **Sie benötigen mehr als eine Region.** Figala hat eine.

## Fragen

### Drosselt Figala den Traffic?

Nein. In einem kostenpflichtigen Tarif ist der monatliche Traffic ein Richtwert: Sie erhalten bei 80% einen Hinweis, und wenn Sie ihn dauerhaft überschreiten, kontaktieren wir Sie und
schlagen einen passenden Tarif vor. Es gibt keine zusätzlichen Kosten und keine automatische Verlangsamung. Im kostenlosen Tarif ist es ein hartes Limit von 10 GB: Darüber
zeigt die App bis zum Ende des Monats eine Hinweisseite an.

### Gilt der Preis pro App oder pro Konto?

Bei Free, Pro und Business gilt er pro Projekt: Web, Worker, Cronjob, Datenbank, Dateien und E-Mail zusammen. Studio und Agency haben
einen Preis für die gesamte Organisation.

### Ist die Mehrwertsteuer enthalten?

Nein. Alle Preise auf dieser Seite sind Nettopreise. Ein Unternehmen in der EU mit einer gültigen USt-IdNr. bezahlt bei Figala den Nettopreis; einer
Privatperson zeigt der Checkout vor der Bestellung den Gesamtbetrag mit Mehrwertsteuer an.
