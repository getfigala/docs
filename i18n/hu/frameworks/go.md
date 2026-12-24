---
description: Go webszolgáltatás telepítése PostgreSQL-lel EU-s szervereken: nem kell Dockerfile, a tesztelt figala.toml, migrációk ugyanazzal a binárissal, korlátok, és mi a teendő, ha nem sikerül.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Go app telepítése a Figalán

A Figala egyetlen statikus binárist buildel a Go modulodból, és EU-s szervereken futtatja, menedzselt PostgreSQL-adatbázissal,
saját domainekkel és e-maillel. Ezt az útmutatót 2026-12-24-én ellenőriztük Go 1.27, `net/http` és pgx 5.13 használatával. A Gin, Echo, Chi és
Fiber appok ugyanígy indulnak.

Az ingyenes csomag bankkártya nélkül futtat egy appot saját PostgreSQL-lel; az app 15 perc kérés nélküli idő után elalszik, és a
következő kérésre felébred. A Pro projektenként havi 12 € áfa nélkül: nincs elalvás, saját domain, visszaállítás az elmúlt 14 nap bármely másodpercére
([árak](https://figala.dev/pricing.md)).

## Telepítés

- **A mappádból:** `npx figala deploy`. A CLI a `.env*`, a `.git` és a telepített csomagok nélkül csomagolja be a mappát, buildeli, és
  megvárja, amíg az app élő lesz. Fiók nélkül is telepít, és kiír egy linket, amellyel átveheted az appot.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); a branchre érkező minden push
  telepítést indít, a Pro csomaggal pedig minden pull request kap egy előnézetet saját címmel.
- **Az AI-ügynököddel:** kérd meg, hogy tegye ki az appot a Figalára, és add meg neki ezt: `https://figala.dev/agents.md`.
- **A sablonból:** `figala templates deploy go --repo my-app`.

A Figala a Railpackkel buildel: a gyökérben lévő `go.mod` teszi Go appá, a benne lévő `go` sor pedig kiválasztja a verziót. A bináris
neve `out`, és a munkakönyvtárban van. Ha több parancs van a `cmd/` alatt, add meg, melyiket kell buildelni:
`figala env set RAILPACK_GO_BIN=server --build`.

## Konfiguráció

A repository gyökerében ezt a `figala.toml` fájlt futtattuk:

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

- A `predeploy` telepítésenként egyszer fut le az új image-ben, mielőtt a forgalom átvált; ha hibázik, továbbra is a régi verzió
  szolgál ki. A Go toolchain nincs benne a kész image-ben, ezért a migráció a saját binárisod egyik módja a `go run` helyett.

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig nem vált át forgalom az új verzióra.
## Go a Figalán

- **A port és az adatbázis** a környezetből érkezik:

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

- **A migrációs eszközök**, például a goose vagy a golang-migrate, ebben a módban programkönyvtárként működnek, beágyazott SQL-fájlokkal
  (`//go:embed`).
- **A bináris melletti fájlok** (sablonok, statikus fájlok) a munkakönyvtárból töltődnek be; az `embed` használatával ez a kérdés fel sem merül.
- **Háttérmunka:** egy második szolgáltatás `start = "./out worker"` beállítással ugyanabban a `figala.toml` fájlban (a Pro csomagtól), vagy egy `cron`
  szolgáltatás.
- **A WebSocket és a server-sent events** működik; küldj életjelet (heartbeat) legalább 30 másodpercenként.

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP); a `${{db.DATABASE_URL}}` típusú hivatkozások a
  projekt erőforrásaira mutatnak. Bővebben: [Változók és titkok](../variables.md).
- Az új változó titok (maszkolva van, és soha többé nem jelenik meg), kivéve, ha a nevének nyilvános előtagja van.

## Mennyi ideig tart

A tesztappunk 2026-12-24-én 4 perc 9 másodperc alatt jutott el a `figala deploy` parancstól az élő címig; ez volt a projekt első Go buildje.
A későbbi buildek újra felhasználják a telepített csomagokat.

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és egy javítást; az ügynök az `explain_failure` eszközt hívja meg.
- A leggyakoribb okok: az app a `PORT` helyett rögzített porton figyel, a `go.sum` nincs commitolva, vagy a main csomag sem a gyökérben,
  sem a `cmd/` alatt nincs.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
- Azok a számok, amelyekbe minden appnak bele kell férnie (kérésméret, buildmemória, a sandbox): [Korlátok](../limits.md).
