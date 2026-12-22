---
description: Stellen Sie Ihre erste App auf Figala mit Ihrem KI-Agenten oder einem Befehl bereit, noch bevor Sie ein Konto haben, und übernehmen Sie sie anschließend.
nav: Ihre erste App bereitstellen
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Ihre erste App bereitstellen

<!-- box: fit -->

### Wofür Figala gedacht ist

Vollständige Apps: Web-Services, Hintergrund-Worker, Cronjobs, Postgres mit Wiederherstellung zu einem Zeitpunkt, Dateispeicher und
App-E-Mail in einem Projekt, zu einem festen Monatspreis, mit den Daten in der EU (Nuremberg). Ihr KI-Agent kann all das erledigen.

### Wofür es nicht gedacht ist

GPU-Arbeit und das Ausführen von KI-Modellen, Edge-Funktionen, Postfächer und Newsletter. Eine Anfrage darf höchstens 125 Sekunden dauern
und ein Upload höchstens 100 MB groß sein.

<!-- /box -->

Diese Seite führt Sie zu Ihrer ersten App, die live ist. Es gibt zwei Wege: Ihr Agent stellt sie bereit, oder Sie führen einen Befehl aus. Beide
starten ohne Konto; am Ende erhalten Sie einen Link, der das Projekt in Ihr Konto überführt.

## 1. Ihren Agenten verbinden

Der lokale MCP-Server ist Teil des Befehls `figala`, installieren Sie diesen daher zuerst (Node.js 22 oder neuer):

```bash
npm i -g figala
```

Fügen Sie ihn anschließend Ihrem Agenten hinzu:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

Der gehostete Server meldet sich per OAuth im Browser an. Er kann nicht auf Ihren Computer zugreifen und stellt daher Repositorys und
Vorlagen bereit.

<!-- /tabs -->

Weitere Agenten und die Plugins mit Skills: [Ihren Agenten verbinden](agents.md).

## 2. Um das Deployment bitten

Öffnen Sie den Ordner der App in Ihrem Agenten und schreiben Sie:

<!-- prompt -->

> Stell diese App auf Figala bereit.

<!-- /prompt -->

Der Agent liest den Ordner, schreibt eine `figala.toml`, falls die App eine benötigt, und stellt sie bereit. Benötigt die App eine Datenbank,
legt er eine an und übergibt der App deren Adresse als Variable. Der Build startet sofort, ohne Konto.

## 3. Das Projekt übernehmen

Am Ende gibt Ihnen der Agent einen Übernahme-Link. Öffnen Sie ihn, melden Sie sich mit GitHub, Google oder E-Mail an, und das Projekt gehört Ihnen.

1. **Öffnen Sie den Link.** Er zeigt, was bereitgestellt wurde: die Services, die Datenbank, die Adresse.
2. **Melden Sie sich an oder registrieren Sie sich.** Das Projekt wird als kostenloses Projekt in Ihre persönliche Organisation verschoben, unter `<name>.figala.app`.
   Eine Zahlungskarte ist nicht nötig; Ihre eigene Domain und eine App, die nie schläft, gibt es mit Pro.
3. **Fertig.** Verbinden Sie GitHub, und jeder Push löst ein Deployment aus.

Eine App, die vor der Anmeldung bereitgestellt wurde, wartet eine Stunde auf Sie; ein Übernahme-Link ist 15 Minuten gültig, und `figala claim` erzeugt
einen neuen. Mehr dazu: [Vor der Anmeldung bereitstellen](claim.md).

## 4. Dasselbe ohne Agenten

Im Ordner der App, ohne etwas zu installieren:

```bash
npx figala deploy
```

Die CLI packt den Ordner (ohne `.git`, `node_modules`, `.env*` und das, was `.gitignore` ausschließt), führt den Build aus, wartet, bis die App live ist,
und gibt die Adresse aus. Jeder Befehl bietet eine `--json`-Ausgabe; unter einem Agenten oder in CI stellt sie nie eine Rückfrage.
Ist eine Anmeldung erforderlich, beendet sie sich mit Code 3, und der Link steht in der Ausgabe.

## Limits für den ersten Tag

| Was | Limit | Was zu tun ist |
|---|---|---|
| Anfrage-Body | 100 MB | Laden Sie große Dateien mit einer vorsignierten URL direkt in den Dateispeicher hoch. |
| Antwortzeit | 125 s | Die Antwort muss bis dahin beginnen; längere Arbeit gehört in einen Job oder einen Worker. |
| Live-Verbindung | 30 s | SSE und WebSocket senden mindestens in diesem Abstand einen Heartbeat. |
| Cookies unter `figala.app` | nicht isoliert | Setzen Sie nie ein Cookie auf der übergeordneten Domain; verwenden Sie für eine sensible App Ihre eigene Domain. |
| Secrets | nicht in der Datei | Schlüssel und Passwörter sind Variablen (`figala env set`) und stehen nie in `figala.toml`. |

Alle Limits, ehrlich aufgeführt: [Limits](limits.md).

## Wie es weitergeht

<!-- next -->

- [Frameworks](frameworks/README.md): Next.js, Nuxt, React Router, Nitro und Astro, mit der getesteten Konfiguration.
- [figala.toml](figala-toml.md): Services, Datenbanken und Variablen in einer Datei.
- [Eigene Domains](domains.md): die zu setzenden Einträge, je DNS-Anbieter, mit der Apex-Domain.

<!-- /next -->
