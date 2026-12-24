---
description: Ein Railway-Projekt zu Figala umziehen: railway.json oder railway.toml als figala.toml, Variablen, Railway Postgres mit Abgleich der Zeilenzahlen, Volumes, Cron, die Domain und die Unterschiede.
nav: Von Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Von Railway migrieren

Ein Railway-Projekt zieht Service für Service zu Figala um: derselbe Startbefehl, dasselbe Build-Werkzeug (beide verwenden Railpack), eine
Postgres-Datenbank und ihre Variablen.

Die alte App bedient Ihre Nutzer bis zum letzten Schritt weiter, Sie können also jederzeit aufhören. Diese Seite stammt von Figala; was sie
über Railway sagt, wurde am 24. Dezember 2026 in der Dokumentation von Railway selbst nachgelesen ([Quellen](#sources)).

## 1. figala.toml schreiben

Railway liest `railway.json` und `railway.toml` bis zum 1. Januar 2027; danach zählt nur noch die neuere `.railway/railway.ts`. Wenn Sie
die Datei ohnehin neu schreiben müssen, wird auf Figala aus den einzelnen Schlüsseln Folgendes:

| Auf Railway | In `figala.toml` |
|---|---|
| ein Service des Projekts | `[services.<name>]`; der öffentliche erhält `primary = true` |
| `build.buildCommand` | `build`, nur wenn der erkannte Befehl nicht stimmt |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | ein Service mit `type = "cron"`, `schedule` (UTC) und `command` |
| `deploy.numReplicas` | `replicas` |
| ein Volume | `volume = { path = "/data", size = "1gb" }` |
| der Postgres-Service | `[databases.db]` mit `engine = "postgres"` |
| der Redis-Service | `engine = "valkey"`, wenn er die einzige Datenbank ist, oder ein Valkey-Container neben Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: dieselbe Syntax, mit dem Namen, den Sie der Datenbank gegeben haben |
| privates Netzwerk (`<service>.railway.internal`) | `<service>` als Hostname, innerhalb des Projekts |

Ein vollständiges Beispiel:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Danach `npx figala deploy`. Wie auf Railway lauscht die App auf `PORT`. Ein Worker benötigt den Tarif Pro; im kostenlosen Tarif laufen ein
Web-Service und ein Cronjob.

## 2. Die Variablen umziehen

```bash
railway variable list --kv -s <service> > .env
```

Entfernen Sie `DATABASE_URL` und die übrigen Adressen der Railway-eigenen Services aus der Datei: Auf Figala kommen sie aus den
eigenen Ressourcen des Projekts. Danach:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agenten ist es `set_env`. Code, der `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` oder `RAILWAY_GIT_COMMIT_SHA` liest, benötigt einen eigenen Wert von Ihnen. Löschen Sie die Datei `.env`, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Die Datenbanken von Railway sind standardmäßig privat. Fügen Sie für die Kopie in den Settings des Postgres-Service unter Networking **Public Access** hinzu; die
Adresse steht dann in der Variable `DATABASE_PUBLIC_URL`. Railway berechnet den ausgehenden Datenverkehr. Schalten Sie den Zugriff nach dem
Wechsel wieder ab.

Figala kopiert die Datenbank für Sie und vergleicht die Anzahl der Zeilen in jeder Tabelle auf beiden Seiten. Im Panel ist das die Seite
**Migration**; mit der API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` ist die ID des Kompatibilitätsberichts ([so starten Sie einen](../migrate.md#the-compatibility-report)). Die Verbindungszeichenfolge wird
verschlüsselt gespeichert und gelöscht, wenn die Kopie endet.

Von Hand:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` führt das `psql` Ihres Computers über einen Tunnel gegen die Figala-Datenbank aus; nichts muss zum Internet hin geöffnet
werden.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die
endgültige Kopie in den Nur-Lese- oder Wartungsmodus, oder kopieren Sie einmal zum Testen und unmittelbar vor dem Wechsel erneut, in eine frische Datenbank. Wenn die alte Datenbank Erweiterungen verwendet
(`pgvector`, `postgis`), führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

## 4. Prüfen, dann die Domain umstellen

Die App läuft zunächst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Datenverkehr umzieht ([eine Live-Domain umziehen](../domains.md#moving-a-live-domain-without-downtime)). Ersetzen Sie bei Ihrem DNS-Anbieter den `CNAME` zu Railway durch den, den Figala ausgibt, und löschen Sie nach dem Wechsel den `TXT`-Eintrag,
den Railway selbst zur Verifizierung verwendet.

Behalten Sie die alte App noch einige Tage. Um zurückzukehren, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Ein Festpreis statt Abrechnung nach Nutzung.** Railway berechnet Arbeitsspeicher, Prozessor, Volume und Datenverkehr nach Nutzung. Auf Figala kostet Pro 12 € pro Monat
  ohne MwSt. pro Projekt, einschließlich der Datenbank, und der Preis wächst nicht: Am Limit wird die App langsamer oder startet neu, und bei 80 % erhalten Sie einen Hinweis.
  [Figala im Vergleich mit Railway](https://figala.dev/compare/railway) rechnet drei Workloads Zeile für Zeile durch, auch dort, wo Railway günstiger ist.
- **Der Arbeitsspeicher hat eine Obergrenze.** Railway lässt einen Service mit der Last wachsen. Auf Figala teilen sich die Services eines Projekts den Arbeitsspeicher des Tarifs: 1 GB bei Pro,
  4 GB bei Business. Eine App mit kurzen, hohen Spitzen ist mit einer nutzungsabhängigen Abrechnung möglicherweise besser bedient.
- **Eine Region**, Nürnberg in Deutschland.
- **E-Mail** ist Teil der Plattform: [App-E-Mail](../email.md) über SMTP.
- **Agenten:** Figala hat einen [gehosteten MCP-Server](../mcp.md) und eine CLI mit JSON-Ausgabe; ein Agent kann bereitstellen, bevor sich jemand angemeldet hat, und Sie
  [übernehmen die App](../claim.md) mit einem Link.

## Zwei Monate Guthaben

Mit Ihrer letzten Railway-Rechnung erhalten Sie zwei Monate Figala-Gebühren als Guthaben, einmal pro Organisation: [so reichen Sie
sie ein](../migrate.md#migration-credit).

## Mit einem KI-Agenten

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agenten ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Railway zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/railway.md. Schreibe
> figala.toml, stelle die App bereit und sag mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [Infrastructure as Code, mit dem Ende von railway.json und railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Referenz zu Config as Code](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL auf Railway](https://docs.railway.com/databases/postgresql)
- [Health-Checks und die Variable PORT](https://docs.railway.com/deployments/healthchecks)
- [Mit Domains arbeiten](https://docs.railway.com/networking/domains/working-with-domains)
- [Referenz der Variablen](https://docs.railway.com/variables/reference)
