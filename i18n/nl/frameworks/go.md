---
description: Deploy een Go-webservice met PostgreSQL op servers in de EU: geen Dockerfile nodig, de geteste figala.toml, migraties met dezelfde binary, limieten en wat je doet als het mislukt.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Een Go-app deployen op Figala

Figala bouwt je Go-module tot één statische binary en draait die op servers in de EU, met een beheerde PostgreSQL-database,
eigen domeinen en e-mail. Deze handleiding is gecontroleerd met Go 1.27, `net/http` en pgx 5.13 op 2026-12-24. Apps met Gin, Echo, Chi en
Fiber starten op dezelfde manier.

Met het gratis abonnement draai je één app met een eigen PostgreSQL zonder kaart; de app gaat in slaapstand na 15 minuten zonder requests en wordt wakker bij
het volgende request. Pro kost € 12 per maand per project exclusief btw: geen slaapstand, een eigen domein, herstel naar elke seconde van de laatste 14 dagen
([prijzen](https://figala.dev/pricing.md)).

## Deployen

- **Vanuit je map:** `npx figala deploy`. De CLI pakt de map in zonder `.env*`, `.git` en geïnstalleerde packages, bouwt die en
  wacht tot de app live is. Zonder account deployt de CLI toch en toont een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag de agent om het project online te zetten op Figala en geef hem `https://figala.dev/agents.md`.
- **Vanuit de template:** `figala templates deploy go --repo my-app`.

Figala bouwt met Railpack: een `go.mod` in de root maakt er een Go-app van, en de regel `go` daarin bepaalt de versie. De binary
heet `out` en staat in de werkmap. Heb je meerdere commando's onder `cmd/`, geef dan aan welk commando gebouwd moet worden:
`figala env set RAILPACK_GO_BIN=server --build`.

## Configuratie

Deze `figala.toml` in de root van de repository is het bestand dat wij hebben gedraaid:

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

- `predeploy` draait één keer per deployment met de nieuwe image, voordat het verkeer wordt omgeschakeld; als dit mislukt, blijft de oude versie
  het verkeer afhandelen. De Go-toolchain zit niet in de uiteindelijke image, dus de migratie is een modus van je eigen binary, niet `go run`.

De health check (`health`) moet met 2xx antwoorden wanneer de app klaar is; tot die tijd wordt er geen verkeer naar de nieuwe versie omgeschakeld.
## Go op Figala

- **De poort en de database** komen uit de omgeving:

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

- **Migratietools** zoals goose of golang-migrate werken in die modus als library, met de SQL-bestanden ingebed
  (`//go:embed`).
- **Bestanden naast de binary** (templates, statische bestanden) worden gelezen uit de werkmap; met `embed` speelt deze vraag niet.
- **Achtergrondwerk:** een tweede service met `start = "./out worker"` in dezelfde `figala.toml` (vanaf het Pro-abonnement), of een `cron`-service.
- **WebSockets en server-sent events** werken; stuur minstens elke 30 seconden een heartbeat.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen in de stijl van `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project. Meer: [Variabelen en secrets](../variables.md).
- Een nieuwe variabele is een secret (gemaskeerd, wordt nooit meer getoond), tenzij de naam een publiek prefix heeft.

## Hoelang het duurt

Onze testapp ging op 2026-12-24 in 4 minuten en 9 seconden van `figala deploy` naar een live adres, bij de eerste Go-build van het project.
Latere builds hergebruiken de geïnstalleerde packages.

## Als het mislukt

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: de app luistert op een vaste poort in plaats van op `PORT`, `go.sum` is niet gecommit, of het main-package staat niet in de root
  of onder `cmd/`.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
- De getallen waar elke app binnen moet blijven (requestgrootte, buildgeheugen, de sandbox): [Limieten](../limits.md).
