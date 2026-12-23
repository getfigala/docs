---
description: Dreizehn App-Hosting-Plattformen, die in Europa laufen, im Vergleich nach dem Unternehmen dahinter, dem Eigentümer der Server, Postgres-Backups, Hintergrundjobs und dem Einstiegspreis mit Datenbank.
nav: Europäisches App-Hosting
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Europäische App-Hosting-Plattformen im Vergleich

**Kurze Antwort.** Für eine App mit einer Datenbank, die in der EU bleiben muss, kommen Scalingo und Clever Cloud (Frankreich), Sliplane
und Nodion (Deutschland), Upsun und Scaleway (Frankreich), Zerops (Tschechien) und Figala (ein britisches Unternehmen mit Servern in
Deutschland) in Betracht. Wenn die Server keinem US-amerikanischen Unternehmen gehören dürfen, prüfen Sie zuerst Scalingo, Clever Cloud in Paris, Sliplane und
Hostim.dev, und fragen Sie dort nach der vollständigen Liste der Unterauftragsverarbeiter. Die gemeinsam genutzte Plattform von Northflank läuft auf Google Cloud und
Azure, und Figala nutzt Cloudflare, ein US-amerikanisches Unternehmen, an der Edge des Netzwerks.

Diese Seite wurde von Figala verfasst. Die Angaben zu den anderen Anbietern stammen von deren eigenen Seiten, abgerufen am 23. Dezember 2026 und aufgeführt
unter [Quellen](sources.md#european-app-hosting). „Nicht dokumentiert“ bedeutet, dass wir keine Aussage gefunden haben, es bedeutet nicht „nein“.

## Wer die Plattform betreibt und auf wessen Servern

| Plattform | Unternehmen | Wo Ihre App und Datenbank laufen | Wessen Server | Auftragsverarbeitungsvertrag |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Vereinigtes Königreich | Nuremberg, Deutschland | netcup (Deutschland); Cloudflare (USA) an der Edge des Netzwerks und zum Speichern von Dateien und Backups in seiner EU-Jurisdiktion | [öffentlich](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, Frankreich | Frankreich | 3DS Outscale (Frankreich) | öffentlich |
| **Clever Cloud** | Clever Cloud SAS, Frankreich | Paris und weitere Regionen, auch außerhalb Europas | eigene in Paris; andernorts OVHcloud, Scaleway, Ionos und andere | öffentlich |
| **Sliplane** | Sliplane GmbH, Deutschland | Deutschland, Finnland, auch USA und Singapur | Hetzner in Europa | öffentlich |
| **Nodion** | Nodion GmbH, Deutschland | Frankfurt, auch USA und Singapur | Leaseweb | im Dashboard |
| **Hostim.dev** | HOSTIM.DEV UG, Deutschland | Falkenstein, Deutschland | Hetzner | öffentlich |
| **Pethost** | ein in Polen eingetragenes Einzelunternehmen | in der EU, der Ort wird nicht genannt | wird auf Anfrage genannt | nicht dokumentiert |
| **Scaleway** (Serverless Containers) | Scaleway SAS, Frankreich | Paris, Amsterdam, Warschau, Mailand | eigene | öffentlich |
| **Upsun** | Platform.sh SAS, Frankreich | pro Projekt gewählt | AWS, Google Cloud, Azure, IBM Cloud oder OVHcloud | öffentlich |
| **Northflank** | Northflank Ltd, Vereinigtes Königreich | mehrere europäische Regionen | Google Cloud; Azure für den kostenlosen Tarif; Ihr eigenes Cloud-Konto ist möglich | nicht dokumentiert |
| **Zerops** | Zerops s.r.o., Tschechien | Prag, auch USA | vshosting in Prag | öffentlich |
| **Ploi Cloud** | Ploi Cloud B.V., Niederlande | Amsterdam, Frankfurt, London, auch USA | UpCloud (Finnland) | nicht geprüft |
| **Deploio** | Nine Internet Solutions AG, Schweiz | Schweiz | eigene | nicht geprüft |

## Datenbank, Jobs, E-Mail und Preis

Der Preis gilt für eine App, die nie in den Ruhezustand geht, mit 512 MB bis 1 GB Arbeitsspeicher und dem kleinsten verwalteten Postgres, das keine kostenlose
Testdatenbank ist, pro Monat, ohne Mehrwertsteuer. Außer bei Figala, Pethost und den Zeilen mit nur einem Preis ist er unsere eigene Summe der Listenpreise.

| Plattform | Postgres-Backups | Worker und Cron | E-Mail aus der App | App und Postgres |
|---|---|---|---|---|
| **Figala** Pro | auf jede beliebige Sekunde der letzten 14 Tage, enthalten | ja, beides | 2,500 pro Monat enthalten | 12 €, mit einer eigenen Domain |
| **Scalingo** | täglich und zu einem Zeitpunkt (7 Tage bei Starter), enthalten | ja; die Container des Schedulers werden berechnet | nicht enthalten | 21.60 € |
| **Clever Cloud** | täglich, 7 Tage aufbewahrt; Wiederherstellung zu einem Zeitpunkt über den Support | ja; keine Worker in Docker-Apps | kostenpflichtiges Add-on (MailPace) | etwa 10.90 € |
| **Sliplane** | zu einem Zeitpunkt, 7 Tage, enthalten | Worker als Services; Cron nicht dokumentiert | nicht dokumentiert | 28 € |
| **Nodion** | optional zubuchbar, 20% des Datenbankpreises für 7 Tage | ja, beides | eigenes Relay, 0.00025 € pro Nachricht | 5 €, nutzungsbasiert; 5.60 € mit 7-Tage-Backups |
| **Hostim.dev** | täglich, 7 Tage aufbewahrt; keine Wiederherstellung zu einem Zeitpunkt | ja | nicht enthalten | 3.50 € |
| **Pethost** | jede Nacht, 14 Tage aufbewahrt | alles in Docker; Cron der Plattform nicht dokumentiert | nicht enthalten | 9.99 € für eine Maschine, die sich Apps und Datenbanken teilen |
| **Scaleway** | täglich, 7 Tage aufbewahrt | Cron-Trigger | separates Produkt, 300 pro Monat kostenlos | etwa 26.60 € plus Speicher |
| **Upsun** | täglich, standardmäßig 2 Tage aufbewahrt | ja, beides | enthalten, über SendGrid | ab 9 € pro Projekt plus die Ressourcen |
| **Northflank** | stündliche, tägliche oder wöchentliche Zeitpläne | ja, beides | nicht dokumentiert | etwa $25 |
| **Zerops** | täglich, wöchentlich und monatlich | Cron enthalten | nur Port 587 | nutzungsbasiert; $3.60 für 1 GB Arbeitsspeicher und eine geteilte CPU |
| **Ploi Cloud** | automatisiert, Aufbewahrungsdauer nicht dokumentiert | ein Worker ist eine separate kostenpflichtige App | nicht geprüft | 30.66 € |
| **Deploio** | täglich | ja, beides | nicht geprüft | 23 CHF |

Die Einstiegspreise verdecken Unterschiede. Bei Sliplane können Sie auch Ihren eigenen Postgres-Container auf dem Server betreiben, für den Sie bezahlen, ohne
Zusatzkosten und ohne verwaltete Backups. Hostim.dev und Nodion sind am günstigsten für eine kleine App; Pethost für viele kleine.

## Was „in der EU“ bedeuten kann

Es gibt drei getrennte Fragen, und eine Plattform kann sie unterschiedlich beantworten:

1. **Wo werden die Daten gespeichert?** Die Region der App, der Datenbank und der Backups. Alle oben genannten Plattformen haben einen Standort in
   Europa; bei einigen müssen Sie ihn beim Anlegen des Projekts auswählen.
2. **Welches Unternehmen verarbeitet sie?** Ein Unternehmen außerhalb der EU benötigt eine Rechtsgrundlage für die Übermittlung. Die EU hat Angemessenheitsbeschlüsse
   für das Vereinigte Königreich und die Schweiz.
3. **Wem gehört die Infrastruktur darunter?** Ein US-amerikanischer Eigentümer kann eine Anordnung einer US-amerikanischen Behörde erhalten, auch wenn der
   Server in Frankfurt steht. Ob das von Bedeutung ist, entscheiden Sie oder Ihr Kunde.

Für Ihre DSGVO-Unterlagen benötigen Sie den Auftragsverarbeitungsvertrag und die Liste der Unterauftragsverarbeiter. Die von Figala sind öffentlich:
[Vertrag](https://figala.dev/legal/dpa), [Unterauftragsverarbeiter](https://figala.dev/legal/subprocessors).

## Wann Sie welche Plattform wählen sollten

- **Kein US-amerikanisches Unternehmen auf dem Weg Ihrer Daten:** Fragen Sie Scalingo oder Clever Cloud nach der Region Paris. Figala passt nicht:
  Cloudflare steht vor den Apps und speichert die Backups.
- **Eine zertifizierte Umgebung für den französischen öffentlichen Sektor:** Scalingo hat auf Anfrage eine SecNumCloud-Region.
- **Der niedrigste Preis für eine kleine App:** Hostim.dev oder Nodion.
- **Viele kleine Projekte zu einem Preis:** Pethost, ein Sliplane-Server oder die Tarife Studio und Agency von Figala.
- **Ein Festpreis, der Datenbank, Wiederherstellung, E-Mail und Domain enthält, betrieben von Ihrem KI-Agenten:** Figala.
- **Mehrere Regionen oder eine Region außerhalb Europas:** Clever Cloud, Northflank oder Upsun.

## Fragen

### Ist Figala ein EU-Unternehmen?

Nein. Figala Tech Ltd ist im Vereinigten Königreich eingetragen. Die Apps, Datenbanken und Builds laufen in Nuremberg, Deutschland, und die
Backups werden in der EU gespeichert.

### Welche Plattform hat einen kostenlosen Tarif?

Figala hat einen ohne zeitliche Begrenzung und ohne Karte; die App geht in den Ruhezustand, wenn niemand sie besucht. Northflank hat eine kostenlose Sandbox,
für die eine Karte verlangt wird. Scalingo bietet einen Testzeitraum von 30 Tagen, Upsun 15 Tage, Hostim.dev und Ploi Cloud 5 Tage.

### Wie ziehe ich von Heroku, Render, Railway oder Vercel um?

[Von einer anderen Plattform migrieren](../migrate.md) enthält die Schritte, und der [Docker-Compose-Konverter](../docker-compose.md)
schreibt die Konfiguration aus Ihrer Datei.
