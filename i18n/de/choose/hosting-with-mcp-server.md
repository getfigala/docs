---
description: Siebzehn Hosting-Plattformen mit einem offiziellen MCP-Server, verglichen danach, was ein Agent damit tun kann: einen lokalen Ordner bereitstellen, Logs lesen, zurücksetzen, Postgres erstellen und zu einem Zeitpunkt wiederherstellen.
nav: Hosting mit einem MCP-Server
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# App-Hosting mit einem MCP-Server, der bereitstellt, Logs liest und zurücksetzt

**Kurze Antwort.** Fast jede App-Plattform hat inzwischen einen offiziellen MCP-Server, sodass ein Agent wie Claude Code, Cursor oder
Codex auf den meisten von ihnen bereitstellen kann. Sie unterscheiden sich darin, was geschieht, wenn etwas schiefgeht. Für die Rückkehr zu einer früheren
Version haben wir bei Vercel, Pethost und Figala ein dokumentiertes Tool gefunden. Für die Wiederherstellung einer Postgres-Datenbank zu einem Zeitpunkt haben wir
eines bei Railway, Fly.io, Sliplane und Figala gefunden. Wenn Ihr Projekt ein Ordner ohne Git-Repository ist, sehen Sie sich Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev oder Figala an.

Diese Seite wurde von Figala verfasst. Die Angaben zu den anderen stammen aus deren eigener Dokumentation, deren Repositorys und veröffentlichten
Paketen, gelesen am 23. Dezember 2026 und aufgeführt unter [Quellen](sources.md#hosting-with-an-mcp-server).

## Der Vergleich

**Ja** bedeutet, dass es dafür ein Tool oder eine Aussage des Anbieters gibt. **Teilweise** bedeutet, dass es mit einer Einschränkung funktioniert, die
unter den Tabellen erklärt wird. **Nicht dokumentiert** bedeutet, dass wir weder in die eine noch in die andere Richtung eine Aussage gefunden haben: Es kann trotzdem funktionieren.

### Bereitstellen, Logs und Rückkehr zu einer früheren Version

| Plattform | Stellt einen lokalen Ordner bereit | Laufzeit- und Build-Logs | Kehrt zu einer früheren Version zurück |
|---|---|---|---|
| **Figala** | ja, der lokale Server | beide | ja, `rollback` |
| **Vercel** | teilweise: Dateiinhalte, bis zu 300 Dateien und 4 MiB | beide | ja, `request_rollback` |
| **Netlify** | ja | Anfrage-Logs | nicht dokumentiert |
| **Render** | nicht dokumentiert | beide | nicht dokumentiert |
| **Railway** | ja, der lokale Server | beide | nicht dokumentiert |
| **Fly.io** | nicht dokumentiert | beide | teilweise: einen früheren Commit oder ein früheres Image bereitstellen |
| **Heroku** | ja, der lokale Server | Laufzeit | nicht dokumentiert |
| **Cloudflare** | nicht dokumentiert | beide | ja für Pages, über ein allgemeines Tool |
| **DigitalOcean** | nicht dokumentiert | beide | nicht dokumentiert |
| **Northflank** | nicht dokumentiert | ja, `diagnose` | nicht dokumentiert |
| **Koyeb** | ja | beide | nicht dokumentiert |
| **Zeabur** | nicht dokumentiert | beide | nicht dokumentiert |
| **Sliplane** | nicht dokumentiert | Laufzeit | teilweise: ein früheres Image-Tag bereitstellen |
| **Clever Cloud** | nein | Laufzeit | teilweise: einen früheren Commit bereitstellen |
| **Pethost** | ja | beide | ja, `DeployProject` mit einem früheren Deployment |
| **Nodion** | teilweise: ein Push an das Git-Remote der Plattform | ja | nicht dokumentiert |
| **Hostim.dev** | ja | beide | nicht dokumentiert |

### Datenbank und Domain

| Plattform | Erstellt Postgres | Stellt Postgres zu einem Zeitpunkt wieder her | Fügt eine eigene Domain hinzu |
|---|---|---|---|
| **Figala** | ja | ja, in eine neue Datenbank | ja |
| **Vercel** | nicht dokumentiert | nicht dokumentiert | ja |
| **Netlify** | teilweise: nur Anleitungen | nicht dokumentiert | nicht dokumentiert |
| **Render** | ja | nicht dokumentiert | nicht dokumentiert |
| **Railway** | ja | ja, im Tarif Pro, wenn es vorher aktiviert wurde | ja, der lokale Server |
| **Fly.io** | ja | ja, in einen neuen Cluster | nein, Zertifikate können nur gelesen werden |
| **Heroku** | teilweise: ein allgemeines Add-on-Tool | nicht dokumentiert | nicht dokumentiert |
| **Cloudflare** | nicht dokumentiert (D1 ist SQLite) | für Postgres nicht dokumentiert | ja |
| **DigitalOcean** | ja | nicht dokumentiert | ja |
| **Northflank** | ja | nicht dokumentiert | nicht dokumentiert |
| **Koyeb** | nicht dokumentiert | nicht dokumentiert | nicht dokumentiert |
| **Zeabur** | teilweise: aus einer Vorlage | nicht dokumentiert | ja |
| **Sliplane** | ja | ja, in eine neue Datenbank | ja |
| **Clever Cloud** | ja, über ein allgemeines Tool | nicht dokumentiert | ja, über ein allgemeines Tool |
| **Pethost** | ja | nicht dokumentiert; es stellt Snapshots wieder her | ja |
| **Nodion** | ja | nicht dokumentiert | nicht dokumentiert |
| **Hostim.dev** | ja | nein | ja |

### Adressen

| Plattform | Serveradresse oder Befehl |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp` oder `figala mcp` auf Ihrem Computer |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp` oder `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com` oder `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp` oder `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | wird aus dem Repository des Anbieters installiert |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

Für Scalingo haben wir weder in der Dokumentation noch in der GitHub-Organisation des Anbieters einen offiziellen MCP-Server gefunden.

Eine Tool-Liste ist nicht die ganze Plattform. Render hat zum Beispiel Rollbacks und die Wiederherstellung zu einem Zeitpunkt in seinem Dashboard;
die Tabellen sagen nur, was die dokumentierten MCP-Tools tun. Railway hat zwei Server mit unterschiedlichen Tools. Cloudflare, Clever Cloud
und Northflank haben außerdem ein allgemeines Tool, das mehr von ihrer API erreichen kann als die benannten Tools.

## Was Sie prüfen sollten, bevor Sie einen Agenten bereitstellen lassen

1. **Sieht er Ihre Dateien?** Ein entfernter Server kann Ihren Computer nicht lesen. Entweder liegt das Projekt in einem Git-Repository, oder Sie
   benötigen einen lokalen Server oder eine CLI.
2. **Kann er lesen, warum ein Deployment fehlgeschlagen ist?** Ohne das Build-Log und das Laufzeit-Log rät der Agent.
3. **Kann er es rückgängig machen?** Achten Sie auf ein Rollback der App und eine Wiederherstellung der Datenbank. Das sind zwei verschiedene Dinge: Die Rückkehr
   zur vorherigen Version bringt gelöschte Zeilen nicht zurück.
4. **Wer bestätigt einen destruktiven Schritt?** Der Agent sollte Sie vor einem Rollback, einer Wiederherstellung oder einer Löschung fragen.
5. **Wer kann Geld ausgeben?** Bei nutzungsabhängiger Abrechnung verändert ein Agent, der Services hinzufügt oder in einer Schleife bereitstellt, Ihre Rechnung.
6. **Erreichen Secrets das Modell?** Alles, was ein Tool zurückgibt, gelangt in den Kontext des Modells.

## So funktioniert es auf Figala

Die Tools sind auf beiden Servern gleich; die [MCP-Referenz](../mcp.md) führt sie alle mit ihren Parametern auf.

| Schritt | Tool |
|---|---|
| Einen Ordner, ein Repository oder eine Vorlage bereitstellen | `deploy` |
| Auf das Ergebnis warten, die Ursache eines Fehlschlags lesen | `deployment_status`, `explain_failure` |
| Das Laufzeit-Log oder ein Build-Log lesen | `logs` |
| Zu einem früheren Deployment zurückkehren | `rollback` (Sie bestätigen es) |
| Eine Datenbank erstellen, sie nur lesend abfragen | `add_database`, `query_database` |
| Zu einem Zeitpunkt wiederherstellen, in eine neue Datenbank neben der alten | `restore_database` |
| Eine Domain hinzufügen, E-Mail aus der App einrichten | `add_domain`, `mail_setup` |

- **Geld:** Kein Figala-Tool kann bezahlen, den Tarif ändern oder ein Projekt löschen. Der Agent gibt Ihnen stattdessen einen Link. Ein
  Tarif hat einen festen Preis, daher ändert eine Schleife von Deployments die Rechnung nicht.
- **Secrets:** Kein Ergebnis enthält den Wert eines Secrets, ein Passwort oder ein Token.
- **Bevor Sie ein Konto haben:** Der lokale Server stellt den Ordner zuerst bereit und gibt Ihnen einen Link, um die App zu übernehmen.
  [Vor dem Anmelden bereitstellen](../claim.md).

Um es auszuprobieren, installieren Sie die CLI und fügen Sie den Server zu Claude Code hinzu:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Andere Clients finden Sie unter [Ihren Agenten verbinden](../agents.md). Fragen Sie dann:

<!-- prompt -->

> Stelle diese App mit einer Postgres-Datenbank auf Figala bereit und sag mir, wenn sie live ist.

<!-- /prompt -->

## Wann eine andere Plattform besser passt

- **Ihre App ist ein Next.js-Frontend, das ein Edge-Netzwerk oder viele Regionen benötigt:** Vercel. Figala läuft in einer Region,
  Nuremberg.
- **Sie arbeiten bereits mit Railway, Render oder Fly.io:** Deren Server decken Deployments, Logs und Datenbanken ab. Ein MCP-Server allein ist
  kein Grund für einen Umzug.
- **Sie entwickeln auf Workers:** Cloudflare.
- **Sie möchten einen ganzen Server für viele kleine Projekte:** Pethost verkauft ihn zu einem festen Preis.

## Fragen

### Ist ein MCP-Server für einen Agenten besser als eine CLI?

Für einen Agenten in einem Terminal liegen die beiden nah beieinander: Er kann eine CLI mit JSON-Ausgabe genauso gut ausführen. Ein MCP-Server hilft dort, wo
es kein Terminal gibt (claude.ai, ChatGPT), und er beschreibt dem Modell seine Tools selbst. Figala hat beides, mit denselben
Funktionen.

### Kann der Agent selbstständig zurücksetzen?

Auf Figala kann er das Rollback starten, und Sie bestätigen es. Claude Code fragt Sie bei jedem Aufruf; in einem Lauf ohne Person lehnt es
den Schritt ab, und nichts ändert sich.

### Welche Clients funktionieren?

Jeder Client, der MCP über HTTP oder stdio unterstützt. Wir haben Figala mit Claude Code, Codex und claude.ai geprüft.
