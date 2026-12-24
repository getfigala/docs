---
description: Implementați (deploy) un serviciu web Go cu PostgreSQL pe servere din UE: fără Dockerfile, cu fișierul figala.toml testat, migrări cu același binar, limite și ce este de făcut când implementarea eșuează.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Implementarea (deployment) unei aplicații Go pe Figala

Figala construiește modulul dumneavoastră Go într-un singur binar static și îl rulează pe servere din UE, cu o bază de date PostgreSQL administrată,
domenii proprii și e-mail. Acest ghid a fost verificat cu Go 1.27, `net/http` și pgx 5.13 la 2026-12-24. Aplicațiile Gin, Echo, Chi și
Fiber pornesc în același mod.

Planul gratuit rulează o aplicație cu propriul PostgreSQL, fără card; aplicația intră în repaus după 15 minute fără cereri și repornește la
următoarea cerere. Pro costă €12 pe lună per proiect, fără TVA: fără repaus, un domeniu propriu, restaurare la orice secundă din ultimele 14 zile
([prețuri](https://figala.dev/pricing.md)).

## Implementare (deployment)

- **Din folderul dumneavoastră:** `npx figala deploy`. CLI împachetează folderul fără `.env*`, `.git` și pachetele instalate, îi face build-ul și
  așteaptă până când aplicația este online. Fără un cont, o implementează oricum și afișează un link pentru revendicarea aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu adresă proprie.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy go --repo my-app`.

Figala face build-ul cu Railpack: un `go.mod` în rădăcină face din proiect o aplicație Go, iar linia `go` din acesta stabilește versiunea. Binarul se
numește `out` și se află în directorul de lucru. Dacă aveți mai multe comenzi în `cmd/`, indicați-o pe cea pentru care se face build-ul:
`figala env set RAILPACK_GO_BIN=server --build`.

## Configurare

Acest `figala.toml` din rădăcina repository-ului este cel pe care l-am rulat:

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

- `predeploy` rulează o singură dată per implementare, cu imaginea nouă, înainte de comutarea traficului; dacă eșuează, versiunea veche continuă
  să servească traficul. Toolchain-ul Go nu se află în imaginea finală, așa că migrarea este un mod al propriului binar, nu `go run`.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat către versiunea nouă.
## Go pe Figala

- **Portul și baza de date** provin din mediu:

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

- **Instrumentele de migrare** precum goose sau golang-migrate funcționează ca bibliotecă în acest mod, cu fișierele SQL încorporate
  (`//go:embed`).
- **Fișierele de lângă binar** (șabloane, fișiere statice) sunt citite din directorul de lucru; cu `embed`, această problemă nu mai apare.
- **Procesare în fundal:** un al doilea serviciu cu `start = "./out worker"` în același `figala.toml` (începând cu planul Pro) sau un serviciu
  `cron`.
- **Conexiunile WebSocket și server-sent events** funcționează; trimiteți un heartbeat cel puțin o dată la 30 de secunde.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului. Mai multe: [Variabile și secrete](../variables.md).
- O variabilă nouă este un secret (mascat, care nu mai este afișat niciodată), cu excepția cazului în care numele ei are un prefix public.

## Cât durează

Aplicația noastră de test a ajuns de la `figala deploy` la o adresă online în 4 minute și 9 secunde la 2026-12-24, la primul build Go al proiectului.
Build-urile ulterioare reutilizează pachetele instalate.

## Când implementarea eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe un port fix în loc de `PORT`, `go.sum` nu este inclus în commit sau pachetul main nu se află în rădăcină
  ori în `cmd/`.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
- Valorile în care trebuie să se încadreze orice aplicație (dimensiunea cererii, memoria pentru build, sandbox-ul): [Limite](../limits.md).
