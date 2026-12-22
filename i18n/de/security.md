---
description: Wie Sie eine Sicherheitslücke in Figala, der CLI oder dem MCP-Server melden, was wir mit der Meldung tun, welche CLI-Versionen Korrekturen erhalten und wo die SBOM liegt.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Sicherheit

Wenn Sie eine Sicherheitslücke in Figala gefunden haben, informieren Sie zuerst uns und geben Sie uns Zeit, sie zu beheben.
Diese Seite beschreibt, wie das geht und was Sie von uns erwarten können.

## Eine Sicherheitslücke melden

Schreiben Sie an **support@figala.dev** mit „Security“ im Betreff. Geben Sie an:

- was betroffen ist (figala.dev, das Dashboard, die API, eine Adresse unter `figala.app`, die CLI, der MCP-Server, das
  Agent-Plugin) und die Version, falls es die CLI ist;
- die Schritte zur Reproduktion und was ein Angreifer dadurch erreicht;
- ob Sie es jemand anderem mitgeteilt haben und wann Sie eine Veröffentlichung planen.

Bitte stellen Sie die Details nicht in ein öffentliches GitHub-Issue.

| Wir | Frist |
|---|---|
| bestätigen, dass die Meldung eingegangen ist | 2 Werktage |
| teilen Ihnen mit, ob wir das Problem reproduzieren können und wie schwer wir es einschätzen | 10 Werktage |
| beheben ein Problem mit kritischem oder hohem Schweregrad | so schnell wir können, und wir nennen Ihnen das Datum |
| veröffentlichen einen Sicherheitshinweis und nennen Sie, wenn Sie möchten | sobald die Korrektur verfügbar ist; standardmäßig spätestens 90 Tage nach Ihrer Meldung, früher, wenn die Lücke ausgenutzt wird |

Dieselbe Adresse steht in [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Im Geltungsbereich

- figala.dev, das Dashboard, die API (`/v1`), der Remote-MCP-Server (`/mcp`), die Anmeldung;
- die Isolation zwischen Kunden: Von Ihrem eigenen Projekt aus auf die App, die Datenbank, die Dateien, die Logs oder den
  Build-Cache eines anderen Kunden zuzugreifen, ist für uns die wichtigste Fehlerklasse;
- die CLI `figala` und ihr MCP-Server, das Agent-Plugin und die Skills;
- die Plattformteile einer App unter `figala.app`: Routing, TLS, der Aufweck-Proxy, die Fehlerseiten.

**Außerhalb des Geltungsbereichs:** der Code der Apps, die unsere Kunden auf Figala betreiben. Wenn eine App unter
`figala.app` oder einer eigenen Domain verwundbar ist, informieren Sie deren Eigentümer; wenn sie für Phishing oder Malware
genutzt wird, verwenden Sie das [Meldeformular](https://figala.dev/report).

## Regeln für Tests

Gegen Forschung, die in gutem Glauben erfolgt und diese Regeln einhält, gehen wir nicht rechtlich vor:

- Verwenden Sie nur Ihr eigenes Konto und Ihre eigenen Projekte; der kostenlose Tarif reicht für fast alles;
- hören Sie auf, sobald Sie Daten sehen, die nicht Ihnen gehören, behalten Sie sie nicht und teilen Sie uns mit, was Sie
  gesehen haben;
- kein Denial of Service, keine Lasttests, kein Spam, kein Social Engineering und keine physischen Angriffe;
- kein automatisiertes Scannen von Adressen unter `figala.app` oder von eigenen Domains: Sie gehören unseren Kunden.

## Die CLI: unterstützte Versionen und Updates

- Sicherheitskorrekturen erscheinen in einem neuen Release der CLI. Die neueste Version ist für alle kostenlos und läuft auf
  denselben Systemen wie die früheren, daher korrigieren wir die neueste Version und portieren Korrekturen nicht zurück.
- Wir unterstützen die CLI mindestens fünf Jahre lang mit Sicherheitsupdates: mindestens bis Dezember 2031.
- Das Flag `--version` zeigt Ihre Version. Aktualisieren Sie mit `npm install -g figala@latest`, `brew upgrade figala` oder dem
  [Installationsskript](https://figala.dev/install.sh).
- Sicherheitshinweise werden auf GitHub unter [getfigala/cli](https://github.com/getfigala/cli/security/advisories) veröffentlicht.

## Software-Stückliste

Jedes Release der CLI enthält eine SBOM im CycloneDX-Format: `dist/figala.cdx.json` im npm-Paket sowie
`figala.cdx.json` und `figala-binaries.cdx.json` beim Release auf GitHub. Ihre Prüfsummen stehen in `SHA256SUMS`, das
eine Build-Provenance-Attestierung trägt.

## Wie wir Ihre Daten schützen

Die technischen und organisatorischen Maßnahmen sind in Anhang 1 des
[Auftragsverarbeitungsvertrags](https://figala.dev/legal/dpa) aufgeführt. Die Sandbox und die Netzwerk-Limits Ihrer Apps
stehen auf der [Seite zu den Limits](limits.md).
