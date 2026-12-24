---
description: Eine Website oder App von Netlify zu Figala umziehen: netlify.toml, Netlify Functions und Forms, Umgebungsvariablen, geplante Funktionen, die Datenbank, die Domain und die Unterschiede.
nav: Von Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Von Netlify migrieren

Eine statische Website zieht mit zwei Zeilen Konfiguration zu Figala um. Eine App mit einem Serverteil läuft als ein dauerhaft laufender Server statt als
Funktionen. Funktionen, Formulare und geplante Funktionen erfordern eine kleine Änderung im Code.

Die alte App bedient Ihre Benutzer bis zum letzten Schritt weiter, Sie können also jederzeit aufhören. Diese Seite wurde von Figala verfasst; was sie
über Netlify sagt, wurde am 24. Dezember 2026 in der Dokumentation von Netlify nachgelesen ([Quellen](#sources)).

## 1. Den Code prüfen

Starten Sie einen [Kompatibilitätsbericht](../migrate.md#the-compatibility-report): Er liest das Repository und listet jeden dieser Punkte mit den Dateien auf.

| Bei Netlify | Bei Figala |
|---|---|
| `[build] command` | `build`, nur wenn der erkannte Befehl nicht stimmt |
| `[build] publish` einer statischen Website | ein Service mit `type = "static"`; der Ausgabeordner des Builds wird erkannt |
| `[build] base` | `root` |
| `netlify/functions/` | Routen der App (Next.js Route Handlers, Express, Hono) oder ein separater Service |
| `schedule` einer Funktion | ein Service mit `type = "cron"`, `schedule` (bei beiden UTC) und einem `command`; das Limit von 30 Sekunden entfällt |
| `netlify/edge-functions/` | Middleware oder Routen auf Node |
| `[[redirects]]`, `[[headers]]` | die Mechanismen des Frameworks |
| Netlify Forms (`data-netlify="true"`) | eine Route, die das Formular entgegennimmt und es per [App-E-Mail](../email.md) sendet |
| Netlify Blobs | [Dateispeicher](../storage.md) mit einem beliebigen S3-Client |
| `URL`, `DEPLOY_PRIME_URL` | eine eigene Variable |

`figala.toml` für eine statische Website:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Für eine App mit einem Server und einem geplanten Job:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Führen Sie dann `npx figala deploy` aus. Entfernen Sie den Netlify-Adapter des Frameworks (`@netlify/plugin-nextjs`, `@astrojs/netlify` und ähnliche) und verwenden Sie dessen
Node-Adapter; die [Framework-Anleitungen](../frameworks/README.md) zeigen, wie das geht.

## 2. Die Variablen umziehen

```bash
netlify env:list --plain --context production > .env
```

Netlify gibt den Wert einer als geheim markierten Variable nicht zurück: Holen Sie diese Werte dort, wo sie herkommen, oder erstellen Sie neue. Dann:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agent ist es `set_env`. Ohne `--context production` schreibt Netlify die Werte der lokalen Entwicklung. Löschen Sie die Datei `.env`, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Wenn Ihre Daten bei einem anderen Anbieter liegen (Neon, Supabase), können Sie sie dort lassen und nur die Variable umziehen. Bei einer Netlify Database zeigt dieser Befehl die
Verbindungszeichenfolge mit dem Passwort an:

```bash
netlify database status --branch production --show-credentials
```

Die Dokumentation von Netlify sagt nicht, ob diese Adresse von außerhalb von Netlify antwortet. Probieren Sie es zuerst mit `psql` aus. Wenn sie antwortet:

Figala kopiert die Datenbank für Sie und vergleicht die Anzahl der Zeilen in jeder Tabelle auf beiden Seiten. Im Panel ist das die Seite
**Migration**; mit der API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` ist die ID des Kompatibilitätsberichts ([so starten Sie einen](../migrate.md#the-compatibility-report)). Die Verbindungszeichenfolge wird
verschlüsselt gespeichert und gelöscht, wenn der Kopiervorgang endet.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die endgültige Kopie in den Nur-Lese- oder Wartungsmodus,
oder kopieren Sie einmal zum Testen und unmittelbar vor der Umstellung noch einmal, in eine neue Datenbank. Wenn die alte Datenbank Erweiterungen verwendet
(`pgvector`, `postgis`), führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

## 4. Prüfen, dann die Domain umstellen

Die App läuft zunächst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine live genutzte Domain umziehen](../domains.md#moving-a-live-domain-without-downtime)). Ersetzen Sie bei Ihrem DNS-Anbieter den `CNAME` auf `….netlify.app` durch den, den Figala ausgibt; bei einer Root-Domain entfernen Sie den `A`-Eintrag `75.2.60.5`
und folgen Sie dem Abschnitt [die Apex-Domain](../domains.md#the-apex-domain-examplecom). Wenn die Nameserver die von Netlify sind, ziehen Sie die Zone zuerst zu einem DNS-Anbieter um: Figala
betreibt keine DNS-Zonen.

Behalten Sie die alte App noch einige Tage. Um zurückzukehren, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Ein Server, keine Funktionen:** WebSockets funktionieren, der Arbeitsspeicher bleibt zwischen Anfragen erhalten, und eine Anfrage wird nicht am Zeitlimit einer Funktion abgebrochen; das
  erste Byte muss innerhalb von 125 Sekunden eintreffen.
- **Ein Festpreis, keine Credits.** Netlify rechnet Bandbreite, Rechenleistung und Anfragen in Credits ab. Bei Figala kostet Pro 12 € pro Monat ohne MwSt. je Projekt, einschließlich
  der Datenbank, 2.500 E-Mails und 500 GB Traffic, und es gibt keine Gebühr für Mehrverbrauch ([Preise](https://figala.dev/pricing.md)).
- **Wenn Sie nur eine statische Website haben**, reicht Ihnen möglicherweise der kostenlose Tarif von Netlify: Er endet bei 300 Credits pro Monat und liefert aus einem globalen Netzwerk aus.
  Figala liefert statische Dateien aus Nürnberg über die Edge von Cloudflare aus.
- **Kein Split-Testing, kein visueller Editor, kein Identitätsdienst.**

## Mit einem KI-Agent

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agent ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Netlify zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/netlify.md. Schreibe
> figala.toml, stelle die App bereit und sag mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Sources

Gelesen am 24. Dezember 2026:

- [Dateibasierte Konfiguration](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Umgebungsvariablen](https://docs.netlify.com/build/environment-variables/get-started)
- [Geheime Werte](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Geplante Funktionen](https://docs.netlify.com/build/functions/scheduled-functions)
- [Netlify Database CLI](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [Externes DNS](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Preisänderungen, April 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
