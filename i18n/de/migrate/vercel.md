---
description: Eine Next.js- oder andere App von Vercel zu Figala umziehen: was sich im Code ändert, Umgebungsvariablen, die Postgres-Datenbank, Cronjobs, die Domain und was auf einem dauerhaft laufenden Server anders ist.
nav: Von Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Von Vercel migrieren

Bei Vercel laufen Ihre Routen als Funktionen; bei Figala ist die App ein einziger, dauerhaft laufender Node-Server. Die meisten Next.js-Apps lassen sich ohne Codeänderung umziehen. Arbeit
erfordert das, was auf Vercels eigenen Diensten aufgebaut wurde.

Die alte App bedient Ihre Nutzer bis zum letzten Schritt weiter, Sie können also jederzeit aufhören. Diese Seite wurde von Figala verfasst; was sie
über Vercel aussagt, wurde am 24. Dezember 2026 in Vercels eigener Dokumentation nachgelesen ([Quellen](#sources)).

## 1. Den Code prüfen

Starten Sie einen [Kompatibilitätsbericht](../migrate.md#the-compatibility-report): Er liest das Repository und listet jeden dieser Punkte mit den Dateien auf.

| Bei Vercel | Bei Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | der eigene Server des Frameworks; siehe die [Framework-Anleitungen](../frameworks/README.md) |
| `export const runtime = "edge"` | löschen Sie die Zeile: Die Route läuft auf Node |
| `api/`-Funktionen ohne Framework | Routen eines kleinen Servers (Express, Hono) |
| `crons` in `vercel.json` | ein Service mit `type = "cron"`, `schedule` (bei beiden UTC) und einem `command`; Vercel ruft einen Pfad auf, Figala führt einen Befehl aus |
| `redirects`, `rewrites`, `headers` in `vercel.json` | die entsprechenden Einstellungen des Frameworks (`next.config`) |
| `maxDuration` | nicht nötig: Das erste Byte muss innerhalb von 125 Sekunden ankommen, ein Job kann eine Stunde lang laufen |
| `@vercel/postgres` | das Paket `pg` mit `DATABASE_URL` |
| `@vercel/kv` | Valkey mit `REDIS_URL` |
| `@vercel/blob` | [Dateispeicher](../storage.md) mit einem beliebigen S3-Client |
| `@vercel/analytics`, `@vercel/speed-insights` | entfernen Sie sie oder stellen Sie das Umami-Template bereit |
| `VERCEL_URL`, `VERCEL_ENV` | eine eigene Variable |
| Preview-Deployments | [Previews](../previews.md) pro Pull Request, ab dem Tarif Pro |

`figala.toml` für eine Next.js-App mit einem täglichen Job:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Danach `npx figala deploy`. Die [Next.js-Anleitung](../frameworks/nextjs.md) enthält die Einzelheiten: Bilder, Caching, Standalone-Ausgabe.

## 2. Die Variablen umziehen

```bash
vercel env pull .env --environment=production
```

Vercel gibt den Wert eines **Secret** nicht zurück: In der Datei steht dort ein Platzhalter. Holen Sie diese Werte dort, wo sie ursprünglich herkamen (Stripe, Ihr
E-Mail-Anbieter), oder erstellen Sie neue; das ist ein guter Zeitpunkt, sie zu rotieren. Entfernen Sie auch `DATABASE_URL` oder `POSTGRES_URL`, wenn die Datenbank umzieht. Danach:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agenten ist es `set_env`. Werte vom Typ `NEXT_PUBLIC_*` werden in den Browser-Code eingebaut: Sie benötigen einen Build, und `figala deploy` erstellt einen. Löschen Sie die Datei `.env`, wenn Sie fertig sind.

## 3. Die Postgres-Datenbank kopieren

Vercel hat seit Dezember 2024 kein eigenes Postgres mehr: Ihre Datenbank liegt bei Neon, Supabase oder einem anderen Anbieter des Marketplace. Sie können sie
dort belassen und nur die Variable umziehen. Wenn Sie sie neben der App haben möchten, verwenden Sie die **direkte** Adresse des Anbieters, nicht die gepoolte:

Figala kopiert die Datenbank für Sie und vergleicht die Anzahl der Zeilen in jeder Tabelle auf beiden Seiten. Im Panel ist das die
Seite **Migration**; mit der API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` ist die ID des Kompatibilitätsberichts ([so starten Sie einen](../migrate.md#the-compatibility-report)). Die Verbindungszeichenfolge wird
verschlüsselt gespeichert und gelöscht, wenn der Kopiervorgang endet.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Versetzen Sie die alte App für die endgültige Kopie in den Nur-Lese- oder Wartungsmodus,
oder kopieren Sie einmal zum Testen und unmittelbar vor der Umstellung noch einmal, in eine neue Datenbank. Wenn die alte Datenbank Erweiterungen verwendet
(`pgvector`, `postgis`), führen Sie diese zuerst in `figala.toml` auf ([Datenbanken](../databases.md#postgres-only)).

## 4. Prüfen, dann die Domain umstellen

Die App läuft zuerst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine live geschaltete Domain umziehen](../domains.md#moving-a-live-domain-without-downtime)). Ersetzen Sie bei Ihrem DNS-Anbieter den `CNAME` von Vercel, oder bei einer Root-Domain dessen `A`-Eintrag, durch das, was Figala ausgibt. Wenn die Nameserver der Domain
die von Vercel sind, ziehen Sie die Zone zuerst zu einem DNS-Anbieter um: Figala betreibt keine DNS-Zonen.

Behalten Sie die alte App noch einige Tage. Um zurückzukehren, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Ein Server, keine Funktionen.** Der Arbeitsspeicher bleibt zwischen Anfragen erhalten, WebSockets funktionieren, und in einem kostenpflichtigen Tarif gibt es keinen Kaltstart. Auch ein Prozess mit
  Speicherleck fällt auf: Am Limit startet er neu.
- **Kein Edge-Netzwerk für Ihren Code.** Anfragen kommen über die Edge von Cloudflare an; der Code läuft an einem Ort, in Nürnberg in Deutschland.
- **Ein Festpreis pro Projekt, nicht pro Benutzerplatz.** Pro kostet 12 € im Monat ohne MwSt., die Datenbank ist darin enthalten.
  [Figala und Vercel im Vergleich](https://figala.dev/compare/vercel) rechnet drei Workloads Zeile für Zeile durch, auch dort, wo Vercel günstiger ist.
- **Der kostenlose Tarif erlaubt die kommerzielle Nutzung.** Vercels Tarif Hobby ist für die persönliche, nicht kommerzielle Nutzung bestimmt.

## Zwei Monate Guthaben

Mit Ihrer letzten Vercel-Rechnung erhalten Sie zwei Monate Figala-Gebühren als Guthaben, einmal pro Organisation: [so senden Sie
sie ein](../migrate.md#migration-credit).

## Mit einem KI-Agenten

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agenten ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Vercel zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/vercel.md. Schreibe
> figala.toml, stelle die App bereit und sage mir Bescheid, bevor du die Datenbank kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Sensible Umgebungsvariablen](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres bei Vercel](https://vercel.com/docs/postgres)
- [Cronjobs](https://vercel.com/docs/cron-jobs)
- [Laufzeit von Funktionen](https://vercel.com/docs/functions/configuring-functions/duration)
- [System-Umgebungsvariablen](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Eine Domain hinzufügen](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Nutzungsbedingungen: der Tarif Hobby](https://vercel.com/legal/terms)
