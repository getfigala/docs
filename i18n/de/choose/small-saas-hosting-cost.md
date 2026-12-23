---
description: Ein kleines SaaS (Web, Worker, stündlicher Cronjob, Postgres mit Wiederherstellung zu einem Zeitpunkt, Dateien, 2,000 E-Mails), Posten für Posten berechnet für sieben Hosting-Plattformen, dazu die günstigsten Postgres-Tarife mit Wiederherstellung zu einem Zeitpunkt.
nav: Was ein kleines SaaS kostet
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Was das Hosting eines kleinen SaaS kostet

**Kurze Antwort.** Für einen Webservice, einen Worker, einen stündlichen Cronjob, Postgres mit Wiederherstellung zu einem Zeitpunkt, einige Dateien und 2,000
E-Mails im Monat kommen wir auf 12 € bei Figala Pro, 15 € auf einem eigenen Server mit Coolify, 20 bis 31 € bei Railway, 43 € bei Fly.io, 48 €
bei Render, 60 € bei Heroku und 75 bis 143 € bei Vercel mit Neon. Die Datenbank mit Wiederherstellung ist meist der größte Posten. E-Mail ist
bei Figala enthalten und kostet bei den anderen extra.

Diese Seite wurde von Figala geschrieben. Die Berechnung verwendet die öffentlichen Preislisten der Anbieter, abgerufen am 22. Dezember 2026 und aufgeführt
unter [Quellen](sources.md#what-a-small-saas-costs). Wir lesen sie jeden Monat erneut.

## Die Anforderungen

| Teil | Größe |
|---|---|
| Webservice, immer aktiv | 0.5 vCPU, 512 MB |
| Worker, immer aktiv | 0.25 vCPU, 256 MB |
| Cronjob | eine Minute pro Stunde |
| Postgres | 2 GB, tägliche Backups und Wiederherstellung zu einem Zeitpunkt |
| Dateien | 5 GB |
| Traffic | 50 GB ausgehend |
| E-Mail | 2,000 Nachrichten |
| Team | zwei Personen |
| Region | in der EU |

## Die Rechnung pro Monat, ohne MwSt.

| Plattform | Summe | In der Währung des Anbieters | Der größte Posten | Wiederherstellungszeitraum | E-Mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | der Tarif; alles ist darin enthalten | jede Sekunde der letzten 14 Tage | enthalten, 2,500 |
| **Coolify Cloud** mit einem Hetzner-Server | **14.67 €** | $5 + 9.99 € | der Server; Updates, Backups und Störungen sind Ihre Arbeit | nur geplante Dumps | extra |
| **Railway** Pro | **20.02 bis 31.38 €** | $21.40 bis $33.54 | Web und Datenbank; hängt davon ab, wie stark der Prozessor ausgelastet ist | etwa 4 Wochen | extra |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, mit einer Standby-Maschine | 10 Tage | extra |
| **Render** Pro | **47.94 €** | $51.25 | der Workspace für zwei Personen, $25 | 7 Tage | extra |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | bis zu 4 Tage | extra |
| **Vercel** Pro mit Neon | **75.20 bis 142.95 €** | $80.39 bis $152.81 | zwei Nutzerplätze und die Prozessorzeit | 7 Tage | extra |

Umgerechnet zum Kurs der Europäischen Zentralbank vom 22. Dezember 2026: 1 € = $1.069. **Extra** bei E-Mail bedeutet einen zweiten Anbieter:
Resend zum Beispiel ist bis 100 E-Mails am Tag kostenlos und kostet darüber $20 im Monat.

Jeden Posten mit der zugrunde liegenden Annahme finden Sie auf unseren Vergleichsseiten: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) und
[Coolify](https://figala.dev/compare/coolify). Sie zeigen auch ein Hobbyprojekt und eine Agentur mit zehn Websites sowie die Fälle, in denen die andere
Plattform besser abschneidet.

## Wodurch die Summe sinken kann

- **Ohne Wiederherstellung zu einem Zeitpunkt.** Nur mit täglichen Backups kostet Heroku $23.12, und Fly.io deutlich weniger mit einem Postgres, das Sie
  selbst auf einer Maschine betreiben. Sie können dann Daten von bis zu einem Tag verlieren.
- **Allein.** Der Workspace von Render für eine Person hat keine monatliche Gebühr: Die Summe liegt dann bei etwa $29, mit weniger enthaltenem Traffic und
  einem Wiederherstellungszeitraum von 3 Tagen.
- **Auf Ihrem eigenen Server.** Der Server ist günstig; der Preis ist Ihre Zeit. Rechnen Sie die Updates ein, das Backup, das Sie testen müssen, und
  wer wach ist, wenn die Festplatte voll ist.
- **In einem kostenlosen Tarif.** Für einen Test oder ein Nebenprojekt. Der von Figala umfasst einen Webservice, einen Cronjob und ein Postgres mit täglichen
  Backups für 0 €, aber keinen separaten Worker und keine eigene Domain, und die App geht in den Ruhezustand, wenn niemand sie besucht.

## Wodurch die Summe steigen kann

- **Traffic.** 50 GB sind wenig. Nutzungsbasierte Plattformen und solche mit einem Freikontingent berechnen jedes GB darüber. Siehe
  [App-Hosting zum Festpreis](fixed-price-app-hosting.md).
- **Mehr Arbeitsspeicher.** Bei festen Tarifen wechseln Sie in einen größeren; bei nutzungsbasierten folgt die Rechnung dem Arbeitsspeicher.
- **Eine zweite Umgebung.** Eine Staging-Kopie verdoppelt auf den meisten Plattformen das Web, den Worker und die Datenbank.
- **Personen.** Einige Plattformen rechnen pro Nutzerplatz ab.

## Postgres mit Wiederherstellung zu einem Zeitpunkt: die kleinsten Tarife

Ein tägliches Backup bringt den Stand der letzten Nacht zurück. Die Wiederherstellung zu einem Zeitpunkt bringt die Minute vor dem falschen `DELETE` zurück. Dies sind die
kleinsten Tarife, bei denen wir sie dokumentiert gefunden haben:

| Datenbank | Kleinster Tarif damit | Preis pro Monat | Wie weit zurück |
|---|---|---|---|
| **Neon** | Free | $0 | 6 Stunden |
| **Nodion** | 256 MB mit der Backup-Option | 1.80 € | 7 Tage |
| **PlanetScale Postgres** | PS-5, ein Knoten | $5 | 2 Tage |
| **Render** | 256 MB in einem Hobby-Workspace | $6 | 3 Tage |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 Tage |
| **Crunchy Bridge** | Hobby-0 | $9 und Speicherplatz | 10 Tage |
| **UpCloud** | Developer, 1 GB | 9 € | 3 Tage |
| **Figala** Pro | 512 MB, im Tarif mit der App | 12 € | 14 Tage |
| **DigitalOcean** | ein Knoten, 1 GB | $15 | 7 Tage |
| **Sliplane** | PG Starter | 19 € | 7 Tage |
| **Ubicloud** | hobby-1 | $19.54 | 7 Tage |
| **Fly.io** | Managed Postgres Basic | $38 und Speicherplatz | 10 Tage |
| **Heroku** | Standard-0 | $50 | bis zu 4 Tage |
| **Aiven** | Startup | $75 | 2 Tage |
| **Supabase** | Pro mit dem Add-on | $125 | 7 Tage |

Railway bewahrt etwa vier Wochen ohne gesonderte Gebühr auf, berechnet aber den dafür belegten Speicherplatz; standardmäßig ist die Funktion ausgeschaltet. Hostim.dev gibt
an, keine zu haben. Für Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio und Ploi Cloud haben wir in deren Dokumentation nichts dazu
gefunden.

Stellen Sie drei weitere Fragen: Erfolgt die Wiederherstellung **neben** der laufenden Datenbank oder überschreibt sie diese, wie lange dauert sie, und hat
sie schon jemand ausprobiert? Bei Figala erfolgt sie in eine neue Datenbank neben der alten; Sie vergleichen die beiden und wechseln dann. Einmal im Monat
stellen wir das Backup jedes bezahlten Postgres in einem temporären Cluster wieder her und zählen seine Tabellen und Zeilen, und das Ergebnis steht auf der
Seite der Datenbank. [Datenbanken](../databases.md)

## Fragen

### Warum ist die Datenbank so teuer?

Ein verwaltetes Postgres ist eine eigene Maschine, oft mit einem Standby, und jemand kümmert sich um die Backups. Bei Figala Pro hat die
Datenbank 512 MB Arbeitsspeicher und kein Standby; ein Standby auf einer zweiten Maschine ist in Business enthalten, 49 €.

### Reichen 12 €, wenn die App wächst?

Pro hat 1 GB Arbeitsspeicher und 2 vCPU für die App, 5 GB Datenbank und 500 GB Traffic. Darüber ist der nächste Schritt Business
oder ein Add-on. Die App verursacht nicht von selbst eine Rechnung: Die App erreicht ein Limit, Sie erhalten einen Hinweis, und Sie entscheiden.

### Kann ich die Zahlen überprüfen?

Ja. Die [Quellen](sources.md#what-a-small-saas-costs) sind öffentlich, die Annahmen stehen auf den Vergleichsseiten. Wenn Sie einen Fehler finden, schreiben Sie an support@figala.dev, und wir
korrigieren ihn.
