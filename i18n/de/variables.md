---
description: Umgebungsvariablen auf Figala: standardmäßig Secrets, öffentliche Präfixe, Werte zur Build-Zeit, Geltungsbereiche, Referenzen auf Datenbanken und andere Services, generierte Secrets und die automatischen Variablen.
nav: Variablen und Secrets
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Variablen und Secrets

Konfiguration, die kein Code ist, gehört in Variablen: Schlüssel, Passwörter, Adressen, Feature-Flags. Eine neue Variable ist ein
**Secret**, sofern ihr Name kein öffentliches Präfix hat: Der Wert eines Secrets ist verschlüsselt, wird im Build-Log maskiert und wird
nicht zurückgegeben, wenn Sie die Variablen auflisten. [Wie Secrets gehandhabt werden](secrets.md) beschreibt, wer ein Secret dennoch lesen kann und was zu tun ist, wenn eines
nach außen gelangt.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Mit MCP: `set_env` und `get_env`. Eine Änderung wird mit dem nächsten Deployment wirksam; `figala redeploy` stellt die Live-Version
ohne Build erneut bereit.

## Öffentliche Präfixe und Build-Zeit

Namen, die mit `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` oder `GATSBY_`
beginnen, sind nicht geheim und werden auch an den Build übergeben, weil das Framework sie in den Code einfügt, den der Browser erhält.
Wenn Sie eine solche Variable ändern, ist ein neuer Build erforderlich (`figala deploy` oder ein Push). Jede andere Variable kann dem Build mit
`--build` zur Verfügung gestellt werden.

## Geltungsbereiche

Eine Variable gehört zu einem Service (Standard), einer Umgebung, einem Projekt oder der Organisation (`--scope`). Der engere
Geltungsbereich hat Vorrang: Der Wert eines Service überschreibt den der Umgebung, und dieser überschreibt den des Projekts.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Referenzen

Ein Wert kann mit `${{name.KEY}}` auf eine andere Ressource derselben Umgebung verweisen. Die Referenz wird bei jedem Deployment aufgelöst
und hat daher immer den aktuellen Wert; eine Referenz auf ein Secret ist selbst ein Secret.

| Referenz | Wert |
|---|---|
| `${{db.DATABASE_URL}}` | die Datenbank `db` ([Datenbanken](databases.md#the-variables-the-app-gets) führt alle Schlüssel auf) |
| `${{api.PRIVATE_URL}}` | `http://api`: der Service `api` innerhalb des Projektnetzwerks |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: die öffentliche Adresse von `web` |
| `${{files.S3_BUCKET}}` | der Bucket `files` und seine `S3_*`-Schlüssel ([Dateispeicher](storage.md)) |
| `${{mail.SMTP_URL}}` | App-E-Mail mit den eigenen SMTP-Zugangsdaten des Service ([App-E-Mail](email.md)) |

Eine unbekannte Referenz stoppt das Deployment, bevor der Build beginnt (`build.variables_unresolved`, mit dem Namen der
Referenz); die vorherige Version läuft weiter.

## In figala.toml

Nicht geheime Werte und Referenzen können in der Datei stehen, Secrets niemals.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` erzeugt beim ersten Deployment ein zufälliges Secret (64 Hexadezimalzeichen) und behält es danach bei: Die
Vorlagen verwenden es für Sitzungs- und Verschlüsselungsschlüssel.

## Automatische Variablen

Jeder Service erhält diese Variablen; die Namen sind reserviert, ebenso wie jeder Name, der mit `FIGALA_` beginnt.

| Variable | Wert |
|---|---|
| `PORT` | der Port, auf dem die App lauschen muss, auf `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production` oder der Name der Preview (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | die ID des laufenden Deployments |
| `FIGALA_PUBLIC_URL` | die öffentliche Adresse des Service, sofern er eine hat |

## Lokale Entwicklung

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` schreibt keine Secrets auf die Festplatte und erreicht die Datenbank über einen lokalen Tunnel.
