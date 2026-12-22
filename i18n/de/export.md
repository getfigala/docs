---
description: Ein Figala-Projekt exportieren und zu einem anderen Anbieter oder auf Ihre eigene Infrastruktur wechseln oder mit Löschung der Daten aussteigen (EU Data Act): Inhalt und Formate des Exports, die Befehle zur Wiederherstellung, die Schritte beim Wechsel, die bekannten Einschränkungen und die offenen Schnittstellen.
nav: Export und Wechsel
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Export und Wechsel

Alles, was Sie auf Figala betreiben, können Sie kostenlos, jederzeit und ohne Vorankündigung mitnehmen. Diese Seite ist der Ausstiegsplan
nach dem EU Data Act (Verordnung (EU) 2023/2854, Artikel 25 und 26): das Vorgehen, die Werkzeuge, die Formate, die bekannten
Einschränkungen und wie Sie die Dauer abschätzen. Die vertragliche Seite steht in den [Bedingungen für Wechsel und Export](/legal/switching).

## Einen Export starten

Ein Export enthält das gesamte Projekt: jede Datenbank, jedes Volume, jede Variable, die Einstellungen und den zuletzt hochgeladenen Quellcode.

| Wo | Wie |
|---|---|
| Dashboard | in den Einstellungen des Projekts, Export |
| CLI | `figala export --download ./export` (wartet und speichert dann alle Teile in den Ordner) |
| API | `POST /v1/projects/{id}/export`, dann `GET /v1/exports/{id}`, bis `status` den Wert `ready` hat |
| MCP | `export_project` |

Nur Inhaber und Admins können einen Export starten, weil er alle Secrets enthält. Die Teile werden aus frischen Snapshots
zusammengestellt und bleiben 7 Tage lang herunterladbar. `GET /v1/exports/{id}` liefert für jeden fertigen Teil einen signierten Link, der eine Stunde gültig ist;
jede Anfrage liefert neue Links und wird im Audit-Log protokolliert.

## Was enthalten ist

| Pfad im Export | Inhalt | Format und Standard | Wiederherstellung |
|---|---|---|---|
| `figala.toml` | Services, Datenbanken, Volumes, Dateispeicher, Einstellungen der App-E-Mail | TOML 1.0; das Schema steht unter [figala.toml](/docs/figala-toml) | wird von `figala deploy` gelesen, oder übertragen Sie es in die Konfiguration Ihrer neuen Plattform |
| `variables.json` | die Variablen aller Geltungsbereiche, mit den Secrets | JSON (RFC 8259) | in den Secret-Speicher der neuen Plattform importieren |
| `env/<service>.env` | die aufgelösten Laufzeitvariablen jedes Service | dotenv (`KEY=value`, eine pro Zeile) | `--env-file` in Docker, oder per source in die Shell einlesen |
| `databases/<name>.dump` | Postgres-Datenbank | Postgres-Dump im Custom-Format | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | MariaDB-Datenbank | SQL-Dump, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | Valkey-Datenbank | RDB-Datei (Valkey und Redis) | vor dem Start als `dump.rdb` in das Datenverzeichnis legen |
| `volumes/<name>.tar.gz` | ein Volume | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (als root bleiben Eigentümer und Berechtigungen erhalten) |
| `file-storage/<bucket>.json` | die Liste der Objekte in jedem Bucket | JSON | die Objekte mit dem S3-Schlüssel des Buckets kopieren (siehe unten) |
| `source/` | der zuletzt hochgeladene Quellcode jedes Service | die Dateien wie hochgeladen | auf der neuen Plattform bauen; Code von GitHub bleibt in Ihrem Repository |
| `manifest.json`, `README.md` | die Teile mit ihren Größen, die obigen Schritte | JSON, Markdown | |

Die Objekte des Dateispeichers werden nicht in den Export kopiert: sie bleiben im Bucket, bis das Konto gelöscht wird, und
Sie kopieren sie direkt mit einem beliebigen S3-Werkzeug. Den Schlüssel des Buckets erhalten Sie mit `GET /v1/buckets/{id}/credentials`, dann zum Beispiel:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Was Sie außerdem mitnehmen können

| Daten | Wie |
|---|---|
| Container-Image der laufenden Version | auf Anfrage, kostenlos: schreiben Sie an support@figala.dev und nennen Sie das Projekt und den Service. Sie erhalten ein OCI-Image-Archiv (OCI Image Format Specification), ladbar mit `docker load`, `podman load` oder `skopeo copy oci-archive:...` |
| App-, Build- und Deployment-Logs | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (innerhalb der Aufbewahrungsdauer des Tarifs) |
| Deployment-Verlauf, Nutzung, Domains, Mitglieder und Rollen, Benachrichtigungseinstellungen, Audit-Log | über die API, als JSON ([API](/docs/api)) |
| Zustellprotokoll und Sperrliste der App-E-Mail | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Rechnungen | PDF, auf der Seite Abrechnung |

Nicht exportierbar, weil sie nur die interne Funktionsweise der Plattform betreffen: die internen Logs und Metriken der
plattformeigenen Komponenten, die Konfiguration unserer Infrastruktur, unsere Regeln zur Missbrauchserkennung und unsere Software. Die privaten
Schlüssel, mit denen Ihre App-E-Mail signiert wird, bleiben bei uns; der neue Anbieter erstellt eigene.

## Wechsel oder Ausstieg

Nutzen Sie die Wechseloption des Kündigungsformulars (Abrechnung, Verträge hier kündigen), oder
`POST /v1/orgs/{org}/cancellations` mit `switching`, oder schreiben Sie an legal@figala.dev. Das funktioniert für das gesamte Abonnement oder
für ein einzelnes Projekt.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Was passiert |
|---|---|
| `provider` | Wechsel zu einem anderen Anbieter: die Kündigungsfrist (der Rest des bezahlten Abrechnungszeitraums, höchstens zwei Monate, auch bei jährlicher Abrechnung), danach der von Ihnen gewählte Übergangszeitraum (0-30 Tage) zum üblichen Entgelt |
| `on_premises` | Umzug auf Ihre eigene Infrastruktur: wie bei `provider` |
| `erase` | Ausstieg ohne Wechsel: der Vertrag endet mit Ablauf der Kündigungsfrist, und die Daten werden unmittelbar danach gelöscht (auf Anfrage lassen sie sich 7 Tage lang wiederherstellen); mit `keep_data: true` bleiben sie stattdessen 76 Tage lang herunterladbar |

Während des Wechsels:

- **Der Wechsel ist abgeschlossen:** `POST /v1/orgs/{org}/cancellations/{id}/completed`, oder die Schaltfläche auf der Seite Abrechnung. Der
  Vertrag endet dann so bald wie möglich: mit Ablauf der Kündigungsfrist, oder etwa eine Stunde später, wenn diese bereits abgelaufen ist.
- **Nicht abgeschlossen:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. Der Vertrag läuft zum üblichen Entgelt weiter, bis
  Sie eine neue Wechselmitteilung senden; nichts wird angehalten und nichts gelöscht. Schreiben Sie an support@figala.dev, woran es gehakt hat.
- **Mehr Zeit:** `POST /v1/orgs/{org}/cancellations/{id}/transition` mit `ends_at`. Der Übergangszeitraum kann einmal um bis zu 12
  Monate verlängert und bis auf das Ende der Kündigungsfrist verkürzt werden, jeweils bis eine Stunde vor seinem Ende.
- Ohne Mitteilung gilt der Wechsel am Ende des Übergangszeitraums als abgeschlossen; sieben Tage vorher fragen wir Sie per E-Mail nach.

Nach dem Ende werden bereits bezahlte Entgelte für die Zeit nach dem Ende mit einer Gutschrift erstattet. Ein gewechseltes Projekt kehrt
nicht in den kostenlosen Tarif zurück, außer Sie setzen `stay_free: true`; es wird angehalten, und seine Daten können 76 Tage lang exportiert werden. Danach werden die
Daten gelöscht; auf Anfrage lassen sie sich noch 7 weitere Tage wiederherstellen, danach werden sie endgültig gelöscht, einschließlich der Backups, und wir
bestätigen dies per E-Mail. Rechnungen werden aufbewahrt, wie es gesetzlich vorgeschrieben ist.

## Das Vorgehen

1. **Ziel vorbereiten.** Legen Sie die Services, Datenbanken und Buckets auf der neuen Plattform an; `figala.toml` listet auf, was Sie brauchen.
2. **Probeexport.** Führen Sie frühzeitig einen Export durch: `manifest.json` zeigt die Größe jedes Teils, und am Export sehen Sie, wie lange er gedauert hat.
   Das ist Ihre Zeitschätzung für den endgültigen Durchlauf.
3. **Zuerst die E-Mail einrichten.** Die App-E-Mail funktioniert nicht mehr, sobald die Einträge Ihrer Domain nicht mehr auf uns zeigen: Richten Sie den neuen Absender ein, bevor
   Sie die Domain umziehen.
4. **Schreibzugriffe stoppen, abschließender Export.** Ein Export ist ein Snapshot: Was Ihre App danach schreibt, ist nicht darin enthalten. Versetzen Sie die App
   in den Wartungsmodus oder skalieren Sie sie auf null (`figala scale 0 --service <service>`), und exportieren Sie dann erneut.
5. **Wiederherstellen** mit den Befehlen aus der Tabelle oben; kopieren Sie außerdem den Dateispeicher.
6. **Domains umziehen.** Senken Sie die TTL des DNS-Eintrags einen Tag vorher; Resolver können die alte Adresse verwenden, bis die alte TTL abläuft.
7. **Geben Sie uns Bescheid**, dass der Wechsel abgeschlossen ist.

## Die Dauer abschätzen

Die Dauer ergibt sich im Wesentlichen aus der Datenmenge geteilt durch die Geschwindigkeit des langsamsten Glieds: unser Export, Ihr Download und die
Wiederherstellung auf dem Ziel. Die `manifest.json` des Exports nennt die Größe jedes Teils, und ein Probeexport liefert die Dauer auf
unserer Seite (`started_at` und `finished_at` von `GET /v1/exports/{id}`). Die Dauer der Postgres-Wiederherstellung hängt von den Indizes ab; `pg_restore --jobs=<n>` stellt Tabellen parallel wieder her. Bei einem großen
Dateispeicher ist es am schnellsten, die Objekte mit `rclone copy --transfers=<n>` direkt aus dem Bucket zu kopieren.

## Ein Projekt löschen und wiederherstellen

Das Löschen eines Projekts (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) hält seine Apps sofort an und entfernt
seine öffentlichen Adressen, seine eigenen Domains, seine Absenderdomains und seine SMTP-Zugangsdaten. Seine Volumes, Datenbanken, Dateispeicher,
Variablen, Images und Backups werden 7 Tage lang aufbewahrt, und das Projekt kann wiederhergestellt werden:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

Das wiederhergestellte Projekt hat die Daten, die es zum Zeitpunkt der Löschung hatte, und seine Apps starten wieder. Fügen Sie seine eigenen Domains erneut hinzu
(`figala domains add <host>`; sie bleiben 30 Tage lang für Ihre Organisation reserviert), ebenso seine Absenderdomains und
SMTP-Zugangsdaten. Ein kostenpflichtiges Projekt bleibt kostenpflichtig, wenn sein bezahlter Zeitraum noch nicht abgelaufen ist; andernfalls kehrt es in den kostenlosen Tarif zurück, sofern es
in dessen Limits passt, oder bleibt angehalten, bis Sie wieder einen Tarif bestellen.

Nach 7 Tagen wird das Projekt endgültig gelöscht, einschließlich seiner Backups. Um es sofort zu löschen, ohne die 7 Tage:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`), oder für ein bereits
gelöschtes Projekt `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). Sein Namespace, seine Volumes und
Datenbanken verschwinden innerhalb von Minuten, sein Dateispeicher und seine Backups innerhalb einer Stunde, seine Images innerhalb eines Tages. Das lässt sich nicht rückgängig machen.

Auch ein gelöschter Service lässt sich 7 Tage lang wiederherstellen, mit seinem Volume und seiner Adresse: `figala services deleted`, dann
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Offene Schnittstellen und Standards

| Schnittstelle | Spezifikation |
|---|---|
| REST-API | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | das PostgreSQL-Frontend/Backend-Protokoll, Standard-Clients und `pg_dump` |
| MariaDB | das MariaDB-Client/Server-Protokoll, Standard-Clients |
| Dateispeicher | die Amazon-S3-API (der von Cloudflare R2 unterstützte Teil) |
| App-E-Mail | SMTP (RFC 5321) mit TLS |
| Container-Images | OCI Image Format Specification und OCI Distribution Specification |
| Datendateien | JSON (RFC 8259), TOML 1.0, tar und gzip (RFC 1952), dotenv |

Alle sind offen und kostenlos nutzbar, für Sie und für den Anbieter, zu dem Sie wechseln.
