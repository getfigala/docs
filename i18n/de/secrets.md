---
description: Wie Figala Secrets speichert. Verschlüsselung von Variablen, wer einen Wert lesen kann, wo er maskiert wird und wo nicht, Builds, Previews, Agenten, Austausch nach einem Leak, Export und Löschung.
nav: Umgang mit Secrets
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Umgang mit Secrets

Ein Secret ist ein Wert, den Ihre App braucht und den sonst niemand sehen soll: ein API-Schlüssel, ein Passwort, ein Signaturschlüssel. Auf Figala ist es eine
[Variable](variables.md), und jede neue Variable ist ein Secret, sofern ihr Name kein öffentliches Präfix hat. Diese Seite beschreibt, wo der
Wert gespeichert wird, wer ihn lesen kann und was zu tun ist, wenn einer nach außen gelangt.

## Wo ein Wert gespeichert wird

| Ort | Wie |
|---|---|
| Die Datenbank der Plattform | Verschlüsselt mit AES-256-GCM. Jeder Wert hat einen eigenen Datenschlüssel, und dieser Schlüssel ist mit einem Hauptschlüssel verschlüsselt (Envelope-Verschlüsselung). Der verschlüsselte Wert ist an seine Zeile gebunden: In eine andere kopiert, lässt er sich nicht entschlüsseln |
| Backups dieser Datenbank | Dieselben verschlüsselten Werte. Der Hauptschlüssel befindet sich weder in der Datenbank noch in ihren Backups |
| Der Cluster | Während die App läuft, liegen ihre Variablen in einem Kubernetes-Secret im eigenen Namespace des Projekts, und der Cluster speichert Secrets verschlüsselt |
| Ihre App | Umgebungsvariablen des Prozesses, im Klartext, wie jede App sie erwartet |
| Frühere Deployments | Jedes Deployment behält eine verschlüsselte Kopie der Werte, mit denen es lief, damit ein Rollback die App so startet, wie sie war |

Der Hauptschlüssel liegt bei Figala. Es gibt keinen vom Kunden verwalteten Schlüssel: Daten, die Figala nicht lesen können darf, verschlüsseln Sie
im Browser oder auf Ihrer eigenen Seite, mit einem Schlüssel, den Sie nie hier speichern.
[Wer Figala betreibt](https://figala.dev/trust) erklärt, was das bedeutet.

## Wer einen Wert lesen kann

| Wer | Was sichtbar ist |
|---|---|
| Auflisten von Variablen: das Dashboard, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | Die Namen. Der Wert eines Secrets ist für alle `null`, auch für Owner |
| `figala run`, `figala db connect` | Die Werte, für einen einzelnen lokalen Befehl oder eine einzelne Verbindung. Dafür ist ein Owner oder Admin nötig oder ein Token mit dem Scope `admin`, und jede Verwendung steht im Audit-Log |
| `figala export` | Die Werte, in `variables.json` und `env/`. Nur Owner und Admins können den Export starten, und jeder Download steht im Audit-Log |
| Ihr Agent über MCP | Nie einen Wert. Kein Tool gibt einen zurück, daher kann er nicht in einer Unterhaltung landen |
| Ihre App | Ihre eigenen Variablen. Ein anderes Projekt kann nicht auf sie zugreifen |
| Die Mitarbeitenden von Figala | Der interne Admin-Bereich hat keine Ansicht für Werte |

Änderungen stehen im Audit-Log mit den Namen der Variablen, ohne die Werte.

## Wo Werte maskiert werden und wo nicht

Bekannte Werte von Secrets werden an diesen Stellen durch `[redacted]` ersetzt:

- im Build-Log,
- im Log einer Migration und eines einmaligen Jobs (`figala job`),
- in dem Auszug, der an die KI-Erklärung eines fehlgeschlagenen Deployments geht. Dort werden auch gängige Schlüsselformate, Passwörter in URLs und
  E-Mail-Adressen entfernt, selbst wenn sie nie als Variable gesetzt wurden.

**Das Laufzeit-Log wird nicht maskiert.** Was Ihre App während der Ausführung ausgibt, wird unverändert gespeichert. Geben Sie keine Tokens, keine vollständigen
Request-Header und nicht die Umgebungsvariablen aus.

Werte mit weniger als 4 Zeichen werden nirgends maskiert: Ihre Maskierung würde das Log unlesbar machen.

## Secrets in einem Build

- Ein Build erhält nur die Variablen, die für die Build-Zeit markiert sind (`--build`), und diejenigen mit einem öffentlichen Präfix.
- Der Wert erreicht den Build als eingehängte Secret-Datei und wird daher nicht in einen Layer des Images geschrieben. Ein eigener Build-Schritt
  kann ihn trotzdem in eine Datei kopieren: Tun Sie das nicht.
- `NEXT_PUBLIC_`, `VITE_` und die anderen [öffentlichen Präfixe](variables.md#public-prefixes-and-build-time) sind für Werte gedacht, die der
  Browser erhält. Alles mit einem solchen Namen ist öffentlich.

## Previews

Eine Preview erhält die Variablen der Organisation, des Projekts und ihrer eigenen Umgebung, nie die der Produktion. Eine Preview
eines Pull Requests aus einem Fork erhält keine Secrets der Organisation oder des Projekts, und sie wird erst gebaut, wenn ein Owner oder
Admin sie genehmigt ([Previews](previews.md)).

## Ein Secret sicher setzen

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Einen Wert, den niemand kennen muss, lassen Sie von Figala erzeugen. In `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Committen Sie keine Secrets: `figala deploy` nimmt `.env`-Dateien vom Upload aus.

## Wenn ein Secret nach außen gelangt

1. **Erstellen Sie den neuen Schlüssel** bei dem Dienst, der ihn ausgestellt hat.
2. **Setzen Sie ihn:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Stellen Sie erneut bereit:** `figala redeploy`. Laufende Instanzen behalten bis dahin den alten Wert.
4. **Widerrufen Sie den alten Schlüssel** bei dem Dienst, der ihn ausgestellt hat. Dieser Schritt beendet den Missbrauch. Ein Rollback auf ein älteres Deployment bringt
   den Wert zurück, mit dem dieses Deployment lief, daher darf ein alter Schlüssel nicht mehr funktionieren.
5. **Prüfen Sie das Audit-Log** im Dashboard auf `variables.reveal` und `variables.update`.

Was sich auf Figala ersetzen lässt:

| Zugangsdaten | Wie |
|---|---|
| API-Token (`fgl_…`) | Widerrufen Sie es im Dashboard und erstellen Sie ein neues. Tokens laufen nach höchstens 365 Tagen ab, und nur ein Hash von ihnen wird gespeichert |
| SMTP-Zugangsdaten | `figala mail smtp revoke <id>`, dann `figala mail smtp create` |
| Schlüssel eines Buckets | `POST /v1/buckets/{id}/keys` oder die Seite des Buckets im Dashboard |
| Ein erzeugtes Secret | `figala env set SESSION_SECRET --stdin` mit einem neuen Wert |
| Passwort einer Datenbank | Noch nicht verfügbar. Der Zugriff aus dem Internet ist standardmäßig deaktiviert, und `figala db public off` schließt ihn sofort; innerhalb des Clusters kann kein anderes Projekt die Datenbank erreichen |

## Export und Löschung

Ein Export enthält jedes Secret, denn das Projekt gehört Ihnen; seine Teile sind im Ruhezustand verschlüsselt und werden über Links heruntergeladen,
die eine Stunde lang funktionieren ([Export und Wechsel](export.md)).

Wenn ein Projekt gelöscht wird, bleiben seine Variablen 7 Tage lang verschlüsselt erhalten, damit es wiederhergestellt werden kann, und werden danach
endgültig gelöscht.

## Ein Problem melden

Wenn ein Secret an einer Stelle auftaucht, an der es laut dieser Seite nicht auftauchen kann, teilen Sie uns das mit: [Sicherheit](security.md).
