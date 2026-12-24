---
description: Eine App von Deno Deploy zu Figala umziehen, bevor es im April 2027 abgeschaltet wird: Deno.serve unverändert, Deno KV zu Postgres mit einem getesteten Kopierskript, Deno.cron als Cron-Service, Variablen, eine Prisma-Postgres-Datenbank und die Domain.
nav: Von Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Von Deno Deploy migrieren

Deno Deploy wird im April 2027 abgeschaltet: Am 9. Oktober 2026 hat das Deno-Team bekannt gegeben, dass es zu Cloudflare geht und dass Deno Deploy
noch sechs Monate läuft. Zahlende Kunden erhalten vom Deno-Team Hilfe beim Umzug zu Cloudflare Workers. Wenn Sie lieber einen Serverprozess
und `Deno.serve` behalten möchten, ist dies der Weg zu Figala: Die App läuft in einem Container mit derselben Deno-Laufzeit.

Die alte App bedient Ihre Nutzer bis zum letzten Schritt weiter, Sie können also jederzeit aufhören. Diese Seite stammt von Figala; was sie
über Deno Deploy sagt, wurde am 24. Dezember 2026 in der Dokumentation von Deno selbst nachgelesen ([Quellen](#sources)). Am selben Tag haben wir die Beispiel-App dieser Seite mit ihrer Datenbank bereitgestellt
und den Befehl ihres nächtlichen Jobs im Container ausgeführt.

## 1. figala.toml schreiben

Der Code, der Anfragen beantwortet, bleibt, wie er ist. Ein Aufruf von `Deno.serve(handler)` lauscht auf Port 8000, geben Sie Figala also diesen Port an. Die Einstellungen
stammen aus dem Schlüssel `deploy` Ihrer `deno.json` oder aus der App-Konfiguration im Dashboard:

| Bei Deno Deploy | In `figala.toml` |
|---|---|
| Entrypoint | `start`, mit ausgeschriebenen Berechtigungen |
| Argumente | am Ende von `start` |
| Installationsbefehl, Build-Befehl | `build`; lassen Sie es weg, wo der erkannte Befehl stimmt |
| Pre-Deploy-Befehl | `predeploy` |
| App-Verzeichnis | `root` |
| `Deno.cron()` | ein Service mit `type = "cron"` |
| Prisma Postgres | `[databases.db]` mit `engine = "postgres"` |
| Deno KV | eine Tabelle in derselben Postgres-Datenbank ([Schritt 3](#3-replace-deno-kv)) |
| Secrets, Umgebungsvariablen | `figala env set KEY=value` |
| Timelines (Produktion, Branch, Preview) | die Produktionsumgebung und [Previews](../previews.md) für Pull Requests (ab dem Tarif Pro) |

Ein vollständiges Beispiel, eine App mit einer Datenbank, einer Migration und einem nächtlichen Job:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "deno run --allow-net --allow-env main.ts"
predeploy = "deno run --allow-net --allow-env migrate.ts"
port = 8000
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "0 3 * * *"
command = "deno run --allow-net --allow-env cleanup.ts"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Führen Sie dann `npx figala deploy` aus. Bei Deno Deploy hat die Laufzeit einen festen Satz von Flags; hier bestimmen Sie den Befehl selbst, erteilen Sie also die Berechtigungen, die die App braucht
(zum Beispiel `--allow-read` für Dateien), und keine weiteren.

## 2. Die Variablen umziehen

Kopieren Sie die Klartextwerte aus dem Abschnitt **Environment Variables** der App in eine `.env`-Datei. Deno Deploy zeigt ein Secret nach dem Anlegen
nicht noch einmal an: Holen Sie diese Werte dort, wo sie ursprünglich herkamen, oder erstellen Sie neue. Lassen Sie `DATABASE_URL` und die `PG*`-Werte weg, sie kommen bei Figala aus der
eigenen Datenbank des Projekts. Dann:

```bash
figala env push .env
```

Jeder Wert wird als Secret gespeichert; mit einem Agenten ist es `set_env`. `Deno.env.get` liest die Werte wie zuvor. Code, der `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` oder `DENO_TIMELINE` liest, braucht einen eigenen Wert von Ihnen. Löschen Sie die `.env`-Datei, wenn Sie fertig sind.

## 3. Deno KV ersetzen

Überspringen Sie diesen Schritt, wenn die App `Deno.openKv` nicht aufruft. Die Einträge kommen in eine einzige Postgres-Tabelle, und ein kleines Modul stellt dem Code die
Aufrufe bereit, die er bereits verwendet: `get`, `set` mit `expireIn`, `delete` und `list` nach Präfix.

`migrate.ts`, der Pre-Deploy-Befehl, legt die Tabelle an:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
await sql`
  create table if not exists kv (
    key text collate "C" primary key,
    value jsonb not null,
    expires_at timestamptz
  )`;
await sql.end();
```

`kv.ts` ersetzt die Zeile `const kv = await Deno.openKv()`; importieren Sie `kv` daraus:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
type Key = (string | number | boolean)[];
const live = sql`(expires_at is null or expires_at > now())`;

export const kv = {
  async get<T>(key: Key) {
    const [row] = await sql`select value from kv where key = ${JSON.stringify(key)} and ${live}`;
    return { key, value: (row?.value ?? null) as T | null };
  },
  async set(key: Key, value: unknown, options?: { expireIn?: number }) {
    const expires = options?.expireIn ? new Date(Date.now() + options.expireIn) : null;
    await sql`
      insert into kv values (${JSON.stringify(key)}, ${sql.json(value as never)}, ${expires})
      on conflict (key) do update set value = excluded.value, expires_at = excluded.expires_at`;
  },
  async delete(key: Key) {
    await sql`delete from kv where key = ${JSON.stringify(key)}`;
  },
  async *list<T>({ prefix }: { prefix: Key }) {
    const start = JSON.stringify(prefix).slice(0, -1) + (prefix.length ? "," : "");
    for (const row of await sql`select key, value from kv where starts_with(key, ${start}) and ${live} order by key`) {
      yield { key: JSON.parse(row.key) as Key, value: row.value as T };
    }
  },
};
```

Beide importieren `postgres`, fügen Sie es also in `deno.json` hinzu: `"imports": { "postgres": "npm:postgres@^3" }`.

Was das Modul nicht abdeckt: Eine `atomic()`-Transaktion wird zu einer SQL-Transaktion (`sql.begin`), ein Zähler wird zu einer einzigen `update`-Anweisung, und
`watch` und Queues brauchen einen eigenen Entwurf. `list` sortiert Schlüssel als Text, die Zahl 10 kommt also vor der 9.

Abgelaufene Zeilen sind für den Code nicht sichtbar, und der nächtliche Job des Beispiels löscht sie. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Die Einträge kopieren

Stellen Sie die App einmal bereit, damit die Tabelle existiert. Führen Sie dann dieses Skript auf Ihrem Computer aus. `kv-to-postgres.ts`:

```ts
// Copies every entry of a Deno KV database into the kv table.
import postgres from "npm:postgres@3";

const kv = await Deno.openKv(Deno.env.get("KV_URL"));
const sql = postgres(Deno.env.get("DATABASE_URL")!);

// JSON has no bigint, no counter and no bytes: numbers become strings, bytes become base64.
const plain = (x: unknown) =>
  JSON.stringify(x, (_, v) =>
    typeof v === "bigint" ? v.toString()
    : v instanceof Deno.KvU64 ? v.value.toString()
    : v instanceof Uint8Array ? v.toBase64()
    : v);

let copied = 0;
for await (const { key, value } of kv.list({ prefix: [] })) {
  await sql`
    insert into kv (key, value) values (${plain(key)}, ${plain(value)}::text::jsonb)
    on conflict (key) do update set value = excluded.value`;
  copied++;
}
const [{ rows }] = await sql`select count(*)::int as rows from kv`;
console.log(`${copied} entries copied, ${rows} rows in Postgres`);
await sql.end();
kv.close();
```

```bash
export KV_URL="https://api.deno.com/v2/databases/<Database ID>/connect"
read -rs DENO_KV_ACCESS_TOKEN && export DENO_KV_ACCESS_TOKEN
figala run -- deno run -A --unstable-kv kv-to-postgres.ts
```

Das Zugriffstoken wird bei Deno Deploy in den Einstellungen der Organisation erstellt; `read` hält es aus Ihrem Shell-Verlauf heraus. `figala run`
gibt dem Skript die `DATABASE_URL` der App über einen Tunnel; nichts muss zum Internet hin geöffnet werden. Das Skript gibt aus, wie viele Einträge es kopiert hat, und Sie können es
erneut ausführen: Ein bereits vorhandener Eintrag wird überschrieben. Deno KV teilt nicht mit, wann ein Eintrag abläuft, die kopierten Einträge bleiben also, bis Sie sie setzen oder löschen.

Wir haben das Skript mit einer lokalen Deno-KV-Datenbank mit 305 Einträgen ausgeführt (Strings, Zahlen, Datumswerte, Zähler, Bytes); die obige Adresse ist die, die
Deno für seine gehosteten Datenbanken dokumentiert.

## 4. Die Postgres-Datenbank kopieren

Kopieren Sie auf der Seite der Datenbank in Deno Deploy den Verbindungsstring (`DATABASE_URL`) der Produktionsdatenbank. Dann auf Ihrem Computer:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` führt das `psql` Ihres Computers über einen Tunnel gegen die Figala-Datenbank aus; nichts muss zum Internet hin geöffnet
werden. Vergleichen Sie danach die Zeilenzahl Ihrer wichtigsten Tabellen: `figala db query "select count(*) from users"`.

Die Kopie ist eine Momentaufnahme: Zeilen, die danach in die alte Datenbank geschrieben werden, werden nicht übernommen. Kopieren Sie einmal zum Testen und noch einmal direkt vor der Umstellung, in eine
frische Datenbank.

## 5. Deno.cron in einen Cron-Service umwandeln

`Deno.cron()` braucht einen laufenden Prozess. Im kostenlosen Tarif schläft die App, wenn niemand sie besucht, ein Zeitplan innerhalb der App würde also nicht auslösen. Verschieben Sie den
Rumpf des Handlers in eine eigene Datei und geben Sie ihr einen Service, wie `cleanup` im Beispiel. Der Zeitplan ist in UTC mit denselben fünf Feldern. `backoffSchedule` hat keine
Entsprechung: Ein fehlgeschlagener Lauf wird erst zu seinem nächsten Zeitpunkt wiederholt, bauen Sie Wiederholungen also in das Skript ein, wenn es darauf ankommt. Ein Lauf darf bis zu einer Stunde dauern.

Der kostenlose Tarif enthält einen Cronjob. Mehrere Jobs teilen sich entweder ein Skript oder brauchen den Tarif Pro.

## 6. Prüfen, dann die Domain umstellen

Die App läuft zunächst unter `<project>.figala.app`. Wenn dort alles funktioniert:

```bash
figala domains add www.example.com --migration
```

`--migration` bereitet das Zertifikat vor, bevor der Traffic umzieht ([eine Live-Domain umziehen](../domains.md#moving-a-live-domain-without-downtime)). Ersetzen Sie bei Ihrem DNS-Anbieter die
Einträge von Deno Deploy durch die, die Figala ausgibt, und löschen Sie den alten `_acme-challenge`-Eintrag. Links auf eine `*.deno.net`-Adresse brauchen die neue Adresse.

Behalten Sie die alte App noch einige Tage. Um zurückzukehren, lassen Sie den Eintrag wieder auf die alte Adresse zeigen.

## Was anders ist

- **Die Deno-Laufzeit selbst.** Das Deno-Team hat ab Oktober 2026 ein Jahr lang monatliche Releases mit Fehlerbehebungen und Sicherheitsupdates zugesagt; danach
  stellt es die Entwicklung ein, und die Laufzeit bleibt Open Source. Wenn Sie sie später verlassen möchten, läuft eine Hono-App auf Node mit `@hono/node-server`, auf
  demselben Service.
- **Eine Region**, Nürnberg in Deutschland. Die Daten werden dort gespeichert; Deno KV hält seine primäre Kopie in Northern Virginia.
- **Ein fester Preis pro Projekt.** Pro kostet 12 € im Monat ohne MwSt. für bis zu 3 Services in 1 GB Arbeitsspeicher, einschließlich der Datenbank
  ([Preise](https://figala.dev/pricing.md)).
- **Der kostenlose Tarif** betreibt einen Web-Service, einen Cronjob und eine Postgres-Datenbank ohne Karte, auch kommerziell; die App schläft nach 15
  Minuten ohne Anfragen ein.
- **E-Mail** ist Teil der Plattform: [App-E-Mail](../email.md) über SMTP.

## Mit einem KI-Agenten

Fügen Sie dies in Claude Code, Codex, Cursor oder einen anderen Agenten ein, im Repository der App:

<!-- prompt -->

> Ziehe diese App von Deno Deploy zu Figala um. Lies zuerst https://figala.dev/agents.md und https://figala.dev/docs/migrate/deno-deploy.md. Schreibe
> figala.toml, ersetze Deno KV und Deno.cron, falls die App sie verwendet, stelle die App bereit und sag mir Bescheid, bevor du Daten kopierst oder DNS änderst.

<!-- /prompt -->

## Quellen

Gelesen am 24. Dezember 2026:

- [Deno geht zu Cloudflare](https://deno.com/blog/cloudflare) (9. Oktober 2026) und der Hinweis in der [Dokumentation von Deno Deploy](https://docs.deno.com/deploy/)
- [Builds und App-Konfiguration](https://docs.deno.com/deploy/reference/builds/)
- [Umgebungsvariablen und Kontexte](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), mit den Regionen und dem Zugriff von außen
- [Datenbanken](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domains](https://docs.deno.com/deploy/reference/domains/)
