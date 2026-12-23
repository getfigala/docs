---
description: So erhalten Sie Hilfe zu Figala: die Support-Adresse, die Antwortzeiten je Tarif, was in die Nachricht gehört und wo Sie einen Ausfall, Missbrauch oder eine Sicherheitslücke melden.
updated: 2026-12-23
source: support.md
source_hash: de441f828532afeb
translation: machine
---
# Support

Schreiben Sie an **support@figala.dev**, auf Englisch oder Ungarisch.

| Tarif | Erste Antwort |
|---|---|
| Free | kein persönlicher Support: die Dokumentation, die [Fehlercodes](errors.md) und Ihr Agent |
| Pro, Studio, Agency | innerhalb von 1 Geschäftstag |
| Business | innerhalb von 4 Geschäftsstunden, an erster Stelle in der Warteschlange |

Die Geschäftszeiten sind Montag bis Freitag, 9:00 bis 17:00 Uhr ungarischer Zeit (Europe/Budapest), außer an ungarischen Feiertagen.
Fragen zu Ihrem Konto, einer Rechnung, einer Kündigung, einer Erstattung oder Ihren personenbezogenen Daten werden in jedem Tarif beantwortet.

## Bevor Sie schreiben

- **Ein Deployment ist fehlgeschlagen:** `figala deployments` zeigt den Grund an, und [Fehlercodes](errors.md) nennt zu jedem den nächsten Schritt.
  Ihr Agent kann denselben Grund mit dem Tool `explain_failure` auslesen.
- **Etwas scheint ausgefallen zu sein:** Prüfen Sie [status.getfigala.com](https://status.getfigala.com). Die Seite läuft außerhalb von Figala und antwortet daher
  auch dann, wenn Figala nicht antwortet.

## Was in die Nachricht gehört

- das Projekt und der Service oder die Adresse der App;
- die Deployment-ID oder der Fehlercode, falls vorhanden;
- was Sie getan haben, was Sie erwartet haben und was passiert ist, mit der Uhrzeit und Ihrer Zeitzone.

Senden Sie niemals Passwörter, Tokens oder die Werte von Secret-Variablen. Wir fragen nicht danach.

## Weitere Adressen

| Anliegen | Wohin |
|---|---|
| Eine Sicherheitslücke | [Sicherheit](security.md) |
| Phishing, Malware oder illegale Inhalte in einer App, die auf Figala läuft | das [Meldeformular](https://figala.dev/report) |
| Rechtliche Mitteilungen | legal@figala.dev |
| Eine Beschwerde über den Umgang mit Ihren Daten | das [Formular für Datenschutzbeschwerden](https://figala.dev/privacy-complaint) |
