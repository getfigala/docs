---
description: Einen Go-Webservice mit PostgreSQL auf Servern in der EU bereitstellen: kein Dockerfile nötig, die getestete figala.toml, Migrationen mit derselben Binärdatei, Limits und was bei Fehlern zu tun ist.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Eine Go-App auf Figala bereitstellen

Figala baut Ihr Go-Modul zu einer einzigen statischen Binärdatei und führt sie auf Servern in der EU aus, mit einer verwalteten PostgreSQL-Datenbank,
eigenen Domains und E-Mail. Diese Anleitung wurde am 2026-12-24 mit Go 1.27, `net/http` und pgx 5.13 geprüft. Apps mit Gin, Echo, Chi und
Fiber starten auf dieselbe Weise.

Im kostenlosen Tarif läuft eine App mit eigenem PostgreSQL ohne Kreditkarte; die App geht nach 15 Minuten ohne Anfragen in den Ruhezustand und wacht bei
der nächsten Anfrage auf. Pro kostet 12 € pro Monat und Projekt ohne MwSt.: kein Ruhezustand, eine eigene Domain, Wiederherstellung zu jeder Sekunde der letzten 14 Tage
([Preise](https://figala.dev/pricing.md)).

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy`. Die CLI packt den Ordner ohne `.env*`, `.git` und installierte Pakete, baut ihn und
  wartet, bis die App live ist. Ohne Konto stellt sie die App trotzdem bereit und gibt einen Link aus, mit dem Sie die App übernehmen können.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy go --repo my-app`.

Figala baut mit Railpack: Eine `go.mod` im Stammverzeichnis macht das Projekt zu einer Go-App, und ihre `go`-Zeile bestimmt die Version. Die Binärdatei
heißt `out` und liegt im Arbeitsverzeichnis. Bei mehreren Befehlen unter `cmd/` geben Sie an, welcher gebaut werden soll:
`figala env set RAILPACK_GO_BIN=server --build`.

## Konfiguration

Diese `figala.toml` im Stammverzeichnis des Repositorys ist die, die wir ausgeführt haben:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "./out"
predeploy = "./out migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` läuft einmal pro Deployment mit dem neuen Image, bevor der Traffic umgeschaltet wird; schlägt der Befehl fehl, bedient die alte Version
  weiterhin die Anfragen. Die Go-Toolchain ist im fertigen Image nicht enthalten, daher ist die Migration ein Modus Ihrer eigenen Binärdatei und nicht `go run`.

Der Health-Check (`health`) muss mit 2xx antworten, wenn die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.
## Go auf Figala

- **Der Port und die Datenbank** kommen aus der Umgebung:

  ```go
  package main

  import (
  	"context"
  	"log"
  	"net/http"
  	"os"

  	"github.com/jackc/pgx/v5/pgxpool"
  )

  func main() {
  	ctx := context.Background()
  	pool, err := pgxpool.New(ctx, os.Getenv("DATABASE_URL"))
  	if err != nil {
  		log.Fatal(err)
  	}
  	if len(os.Args) > 1 && os.Args[1] == "migrate" {
  		if _, err := pool.Exec(ctx, "create table if not exists visits (id serial primary key)"); err != nil {
  			log.Fatal(err)
  		}
  		return
  	}
  	http.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
  		if err := pool.Ping(r.Context()); err != nil {
  			http.Error(w, "database error", http.StatusServiceUnavailable)
  		}
  	})
  	log.Fatal(http.ListenAndServe(":"+os.Getenv("PORT"), nil))
  }
  ```

- **Migrationswerkzeuge** wie goose oder golang-migrate funktionieren in diesem Modus als Bibliothek, wobei die SQL-Dateien eingebettet sind
  (`//go:embed`).
- **Dateien neben der Binärdatei** (Templates, statische Dateien) werden aus dem Arbeitsverzeichnis gelesen; mit `embed` stellt sich die Frage nicht.
- **Hintergrundarbeit:** ein zweiter Service mit `start = "./out worker"` in derselben `figala.toml` (ab dem Tarif Pro) oder ein `cron`-Service.
- **WebSockets und Server-Sent Events** funktionieren; senden Sie mindestens alle 30 Sekunden einen Heartbeat.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen in der Form `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts. Mehr dazu: [Variablen und Secrets](../variables.md).
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), sofern ihr Name kein öffentliches Präfix hat.

## Wie lange es dauert

Unsere Test-App brauchte am 2026-12-24 von `figala deploy` bis zu einer live erreichbaren Adresse 4 Minuten 9 Sekunden; es war der erste Go-Build des Projekts.
Spätere Builds verwenden die installierten Pakete wieder.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: Die App lauscht auf einem festen Port statt auf `PORT`, `go.sum` ist nicht committet, oder das Main-Paket liegt nicht im Stammverzeichnis
  oder unter `cmd/`.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
- Die Werte, die jede App einhalten muss (Anfragegröße, Build-Arbeitsspeicher, die Sandbox): [Limits](../limits.md).
