---
description: Wie Sie eine Sicherheitslücke in Figala, der CLI oder dem MCP-Server melden, was wir mit der Meldung tun, welche CLI-Versionen Korrekturen erhalten und wo Sie die SBOM finden.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Sicherheit

Wenn Sie eine Schwachstelle in Figala gefunden haben, informieren Sie bitte zuerst uns und geben Sie uns Zeit, sie zu beheben. Diese Seite beschreibt, wie das geht und was
Sie von uns erwarten können.

## Eine Schwachstelle melden

Schreiben Sie an **support@figala.dev** mit „Security“ im Betreff. Geben Sie Folgendes an:

- was betroffen ist (figala.dev, das Dashboard, die API, eine Adresse unter `figala.app`, die CLI, der MCP-Server, das
  Agent-Plugin) und die Version, wenn es um die CLI geht;
- die Schritte, mit denen sich die Schwachstelle reproduzieren lässt, und was ein Angreifer dadurch gewinnt;
- ob Sie bereits jemand anderen informiert haben und wann Sie eine Veröffentlichung planen.

Bitte veröffentlichen Sie die Details nicht in einem öffentlichen GitHub-Issue.

| Wir | Frist |
|---|---|
| bestätigen, dass die Meldung eingegangen ist | 2 Arbeitstage |
| teilen Ihnen mit, ob wir die Schwachstelle reproduzieren können und für wie schwerwiegend wir sie halten | 10 Arbeitstage |
| beheben ein Problem mit kritischem oder hohem Schweregrad | so schnell wir können, und wir nennen Ihnen das Datum |
| veröffentlichen einen Sicherheitshinweis und nennen Sie darin, wenn Sie das möchten | sobald die Korrektur verfügbar ist; standardmäßig spätestens 90 Tage nach Ihrer Meldung, früher, wenn die Schwachstelle ausgenutzt wird |

Dieselbe Adresse ist in [/.well-known/security.txt](https://figala.dev/.well-known/security.txt) angegeben.

## Im Geltungsbereich

- figala.dev, das Dashboard, die API (`/v1`), der entfernte MCP-Server (`/mcp`), die Anmeldung;
- die Isolation zwischen Kunden: Der Zugriff auf App, Datenbank, Dateien, Logs oder Build-Cache eines anderen Kunden aus dem eigenen
  Projekt heraus ist für uns die wichtigste Fehlerklasse;
- die CLI `figala` und ihr MCP-Server, das Agent-Plugin und die Skills;
- die Plattformteile einer App unter `figala.app`: Routing, TLS, der Aufweck-Proxy, die Fehlerseiten.

**Außerhalb des Geltungsbereichs:** der Code der Apps, die unsere Kunden auf Figala betreiben. Wenn eine App unter `figala.app` oder einer eigenen Domain
eine Schwachstelle hat, informieren Sie ihren Betreiber; wenn sie für Phishing oder Malware genutzt wird, verwenden Sie das [Meldeformular](https://figala.dev/report).

## Regeln für Tests

Wir gehen nicht rechtlich gegen Sicherheitsforschung vor, die in gutem Glauben erfolgt und diese Regeln einhält:

- Verwenden Sie nur Ihr eigenes Konto und Ihre eigenen Projekte; der kostenlose Tarif reicht für fast alles aus;
- hören Sie auf, sobald Sie Daten sehen, die nicht Ihnen gehören, bewahren Sie diese nicht auf und teilen Sie uns mit, was Sie gesehen haben;
- keine Denial-of-Service-Angriffe, keine Lasttests, kein Spam, kein Social Engineering und keine physischen Angriffe;
- kein automatisiertes Scannen von Adressen unter `figala.app` oder von eigenen Domains: Sie gehören unseren Kunden.

## Die CLI: unterstützte Versionen und Updates

- Sicherheitskorrekturen werden in einem neuen Release der CLI ausgeliefert. Die neueste Version ist für alle kostenlos und läuft auf denselben Systemen wie
  die früheren, daher korrigieren wir die neueste Version und portieren Korrekturen nicht auf ältere Versionen zurück.
- Wir unterstützen die CLI mindestens fünf Jahre lang mit Sicherheitsupdates: mindestens bis Dezember 2031.
- Die Option `--version` zeigt Ihre Version an. Aktualisieren Sie mit `npm install -g figala@latest`, `brew upgrade figala` oder dem
  [Installationsskript](https://figala.dev/install.sh).
- Sicherheitshinweise werden auf GitHub unter [getfigala/cli](https://github.com/getfigala/cli/security/advisories) veröffentlicht.

## Software-Stückliste

Jedes CLI-Release hat eine SBOM im CycloneDX-Format: `dist/figala.cdx.json` im npm-Paket sowie
`figala.cdx.json` und `figala-binaries.cdx.json` beim Release auf GitHub. Ihre Prüfsummen stehen in `SHA256SUMS`; diese Datei
trägt eine Attestierung der Build-Herkunft.

## Wie wir Ihre Daten schützen

Die technischen und organisatorischen Maßnahmen sind in Anhang 1 des
[Auftragsverarbeitungsvertrags](https://figala.dev/legal/dpa) aufgeführt. Was Kunden voneinander trennt und was wir testen, mit dem
Datum des letzten Durchlaufs, steht auf [figala.dev/security](https://figala.dev/security). Das Unternehmen, jeder Anbieter, der mit Ihren
Daten in Berührung kommt, und was noch fehlt, finden Sie auf [figala.dev/trust](https://figala.dev/trust). Secrets haben eine eigene Seite:
[Wie Secrets gehandhabt werden](secrets.md). Die Sandbox und die Netzwerklimits Ihrer Apps sind auf der [Seite zu den Limits](limits.md) beschrieben.
