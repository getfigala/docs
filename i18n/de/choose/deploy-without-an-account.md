---
description: Welche Plattformen es Ihnen oder Ihrem KI-Agenten erlauben, eine App bereitzustellen, bevor sich jemand registriert: was bereitgestellt werden kann, wie lange es online bleibt, die Limits, der genaue Befehl und wie die App zu Ihrer wird.
nav: Ohne Konto bereitstellen
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Eine App bereitstellen, ohne zuerst ein Konto anzulegen

**Kurze Antwort.** Bei Cloudflare, Vercel, Netlify, Railway und Figala können Sie etwas online stellen, bevor Sie sich registrieren, und Sie erhalten
einen Link, um es zu übernehmen. Was sie annehmen, ist unterschiedlich: Cloudflare nimmt Workers, Vercel und Netlify nehmen Websites, Railway
stellt eine Linux-Maschine im Browser oder über SSH bereit, Figala baut den Ordner als Container und fügt eine Postgres-Datenbank hinzu. Sie
haben etwa eine Stunde Zeit für die Übernahme; Railway gibt eine Stunde zum Bauen und einen weiteren Tag zum Übernehmen.

Diese Seite wurde von Figala verfasst. Die Angaben zu den anderen Plattformen stammen von deren eigenen Seiten, gelesen am 23. Dezember 2026 und aufgeführt
unter [Quellen](sources.md#deploy-without-an-account).

## Die Tabelle

| Plattform | Befehl | Was Sie bereitstellen können |
|---|---|---|
| **Figala** | `npx figala deploy` | einen Ordner mit einer Web-App in jeder Sprache, die Railpack oder Ihr Dockerfile baut |
| **Cloudflare** | `npx wrangler deploy --temporary` | einen Worker mit statischen Dateien, KV, D1, Durable Objects, Hyperdrive, Queues; statische Websites im Browser |
| **Vercel** | `vercel deploy --temporary` | statische Projekte und Framework-Projekte, auf Ihrem Computer gebaut; statische Websites im Browser |
| **Netlify** | `netlify deploy --allow-anonymous` | eine Website über die CLI; im Browser die Dateien, wie sie sind, ohne Build |
| **Railway** | `ssh railway.new` | eine virtuelle Linux-Maschine; im Browser Websites und Datenbanken |

Was damit geschieht, bis jemand die Übernahme durchführt:

| Plattform | Bleibt ohne Übernahme online | Datenbank ohne Konto | Wer es vor der Übernahme öffnen kann |
|---|---|---|---|
| **Figala** | 1 Stunde | Postgres | nur die Person, die es übernimmt |
| **Cloudflare** | 60 Minuten | D1 (SQLite), 100 MB | nicht dokumentiert |
| **Vercel** | 1 Stunde | nicht dokumentiert | nicht dokumentiert |
| **Netlify** | 1 Stunde | nicht dokumentiert | bis zur Übernahme passwortgeschützt |
| **Railway** | 60 Minuten zum Bauen, dann 24 Stunden zum Übernehmen | ja, im Browser | nur die IP-Adresse, die es erstellt hat |

Für Render, Heroku, Fly.io, Zeabur, Pethost und Nodion haben wir in deren Dokumentation keine Möglichkeit gefunden, ohne Konto
bereitzustellen. Ihre Anleitungen beginnen mit einer Registrierung oder nennen ein Konto als Voraussetzung.

### Nur eine Datenbank oder ein Backend

| Dienst | Was Sie erhalten | Lebensdauer ohne Übernahme | Befehl |
|---|---|---|---|
| **Neon** | Postgres, 100 MB Speicher, 1 GB Datentransfer | 72 Stunden | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | standardmäßig 72 Stunden | `npx create-db@latest` |
| **Convex** | ein Backend mit seiner Datenbank | stoppt nach 1 Tag, wird nach 5 gelöscht | der Agent folgt `convex.dev/auth.md` |
| **Appwrite Zero** | Tabellen, Funktionen und Websites | ein Zeitfenster von 60 Minuten zum Bauen, dann 24 Stunden zum Übernehmen | `npx appwrite-cli@latest zero` |

Es gibt auch kleinere Dienste, darunter OpenPouch (statische Websites und einige Node.js-Apps, normalerweise 72 Stunden), here.now
(statische Dateien, 24 Stunden) und ZeroDeploy (statische Dateien, 72 Stunden).

## So funktioniert es auf Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Was gepackt wird:** der Ordner ohne `.env*`, `.git` und `node_modules`, bis zu 100 MB.
- **Was Sie vor der Übernahme nutzen können:** Variablen, eine Postgres-Datenbank, neue Deployments, die Logs. Eine eigene Domain, E-Mails
  aus der App und ein Volume kommen danach.
- **Nach der Übernahme** ist die App ein kostenloses Projekt unter `<name>.figala.app`. Es wird keine Karte verlangt. Wenn niemand sie übernimmt, wird sie
  nach einer Stunde gelöscht, die Datenbank ebenfalls.
- **Ein Agent macht dasselbe.** Geben Sie ihm diesen Satz:

<!-- prompt -->

> Lies https://figala.dev/agents.md und stelle diese App auf Figala bereit.

<!-- /prompt -->

Er stellt zuerst bereit und gibt Ihnen dann den Übernahme-Link. Er fragt nie nach einem Passwort oder einem Token. Die Einzelheiten stehen unter
[Vor der Anmeldung bereitstellen](../claim.md).

## Worauf Sie achten sollten

- **Wer den Übernahme-Link öffnet, erhält die App.** Senden Sie ihn an niemand anderen, auf keiner Plattform.
- **Legen Sie keine echten Kundendaten darin ab.** Ein nicht übernommenes Deployment ist temporär: Die Daten verschwinden mit ihm.
- **Es gibt ein Limit pro IP-Adresse** bei Netlify, Railway, Appwrite und Figala, daher funktioniert es nicht als CI-Schritt.
  Vercel sagt dies über den eigenen Befehl. Verwenden Sie in der CI ein Token.
- **Prüfen Sie, wer es sehen kann.** Auf manchen Plattformen ist die Adresse sofort öffentlich.

## Wann eine andere Plattform besser passt

- **Eine statische Seite, die Sie jemandem innerhalb einer Minute zeigen möchten:** Netlify Drop oder Vercel Drop, im Browser, ohne Terminal.
- **Code, der für Workers geschrieben ist:** Cloudflare.
- **Nur ein Postgres für einen Test auf Ihrem eigenen Computer:** Neon oder Prisma Postgres. Sie bewahren es drei Tage lang auf.
- **Eine Maschine, um sich darin umzusehen:** die virtuelle Maschine von Railway.

## Fragen

### Ist es wirklich kostenlos?

Auf Figala kosten die Stunde vor der Übernahme und der kostenlose Tarif danach nichts. Der kostenlose Tarif ist zeitlich nicht begrenzt: Die App geht
nach 15 Minuten ohne Besucher in den Ruhezustand und wacht bei der nächsten Anfrage auf. Die Limits stehen auf der
[Preisseite](https://figala.dev/pricing.md).

### Kann ich ein Docker-Compose-Projekt auf diese Weise bereitstellen?

Konvertieren Sie es zuerst: [Aus einer Docker-Compose-Datei bereitstellen](../docker-compose.md). Ein Projekt, das mehr als einen Web-Service,
einen Cronjob und eine Datenbank benötigt, braucht einen kostenpflichtigen Tarif.

### Warum machen Plattformen das?

Agenten schreiben Code und führen ihn selbstständig aus, und ein Registrierungsformular ist die Stelle, an der sie nicht weiterkommen. Mit einem Übernahme-Link entscheidet der Mensch
am Ende, mit der laufenden App vor sich.
