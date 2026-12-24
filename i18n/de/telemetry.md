---
description: Was die Figala CLI und die MCP-Server senden und was nicht. Keine Telemetrie, keine Installations-ID, keine Absturzberichte; die genauen Header, was Ihren Ordner bei einem Deployment verlässt und wie lange es aufbewahrt wird.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Was die CLI sendet

Die Figala CLI hat keine Telemetrie. Sie sendet keine Nutzungsereignisse, keine Installations-ID und keine Absturzberichte, und sie sucht nicht nach Updates. Es gibt
nichts abzuschalten.

Sie verbindet sich mit `api.figala.dev`, und zwar nur, wenn ein Befehl die Plattform benötigt: `figala help` und `figala --version` öffnen keine Verbindung
(gemessen mit Version 0.3.0 am 2026-12-24). In zwei Fällen verbindet sie sich mit anderen Zielen: Ein Deployment aus einem Ordner lädt das Paket an die
Adresse hoch, die die API angibt, und `figala db connect`, `figala db shell` und `figala run` öffnen einen Tunnel zu Ihrer Datenbank.

## Bei jeder Anfrage

- Ein `User-Agent`-Header: die Version der CLI, das Betriebssystem und die Version von Node.js, zum Beispiel `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Ihr Token, wenn Sie angemeldet sind, und die Organisation, in der Sie arbeiten.

Das Verbindungsprotokoll (IP-Adresse, Pfad, Uhrzeit) wird 30 Tage lang für Sicherheit und Fehlerbehebung aufbewahrt.

## Bei einem Deployment aus einem Ordner

- Die Dateien des Ordners, außer denen, die `.gitignore` und `.figalaignore` ausschließen. `.git`, `node_modules`, `.figala` und jede `.env*`-Datei
  bleiben immer auf Ihrem Computer.
- Ohne Konto ([Bereitstellen vor der Anmeldung](claim.md)) auch die Version der CLI und der Name des Agenten, der sie ausführt, wenn der Agent ihn
  in einer Umgebungsvariable angibt (`claude-code`, `codex`, `cursor`), andernfalls `figala-cli`. Zusammen mit Ihrer IP-Adresse dienen sie zur Durchsetzung des
  Tageslimits, und sie werden nach 30 Tagen gelöscht.

## Die MCP-Server

- **Lokal** (`figala mcp`): Das ist die CLI, daher gilt alles oben Genannte. Der Server sendet weder Ihre Unterhaltung noch Ihre Prompts; ein Tool-Aufruf
  sendet nur seine eigenen Parameter.
- **Gehostet** (`mcp.figala.dev`): Der Server erhält die Tool-Aufrufe Ihres Agenten mit ihren Parametern und den Namen des Clients, den Sie
  zugelassen haben. Er kann weder Ihren Computer noch die Unterhaltung sehen.

Änderungen, die eine Person oder ein Agent vornimmt, stehen ein Jahr lang im Audit-Log Ihrer Organisation: welche Person oder welches Token, was, wann und von welcher
IP-Adresse.

## Auf Ihrem Computer

- `.figala/` im Projekt: zu welchem Projekt der Ordner gehört. Vor der Anmeldung auch das Token der temporären App.
- Das Anmeldetoken im Schlüsselbund des Systems; ohne Schlüsselbund in einer Datei, die nur Sie lesen können.

Der Quellcode der CLI und des lokalen MCP-Servers ist öffentlich: [github.com/getfigala/cli](https://github.com/getfigala/cli). Die vollständige Liste
der Daten, die wir verarbeiten, steht in der [Datenschutzerklärung](https://figala.dev/legal/privacy).
