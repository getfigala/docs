---
description: Wdróż usługę webową w Go z PostgreSQL na serwerach w UE: bez Dockerfile, ze sprawdzonym plikiem figala.toml, migracjami z tego samego pliku binarnego, limitami i wskazówkami, co zrobić, gdy wdrożenie się nie powiedzie.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Wdrażanie aplikacji Go na Figala

Figala buduje Twój moduł Go do jednego statycznego pliku binarnego i uruchamia go na serwerach w UE, z zarządzaną bazą danych PostgreSQL,
własnymi domenami i pocztą e-mail. Ten przewodnik sprawdzono z Go 1.27, `net/http` i pgx 5.13 w dniu 2026-12-24. Aplikacje Gin, Echo, Chi i
Fiber uruchamia się w ten sam sposób.

Plan darmowy pozwala uruchomić jedną aplikację z własną bazą PostgreSQL bez podawania karty; aplikacja zasypia po 15 minutach bez żądań i budzi się przy
następnym. Pro kosztuje €12 miesięcznie za projekt bez VAT: bez usypiania, z własną domeną i przywracaniem do dowolnej sekundy z ostatnich 14 dni
([cennik](https://figala.dev/pricing.md)).

## Wdrożenie

- **Z Twojego folderu:** `npx figala deploy`. CLI pakuje folder bez `.env*`, `.git` i zainstalowanych pakietów, buduje go i
  czeka, aż aplikacja zacznie działać na żywo. Bez konta i tak ją wdraża i wyświetla link do przejęcia aplikacji.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request otrzymuje podgląd z własnym adresem.
- **Z Twoim agentem AI:** poproś go o umieszczenie aplikacji online na Figala i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy go --repo my-app`.

Figala buduje za pomocą Railpack: plik `go.mod` w katalogu głównym oznacza, że to aplikacja Go, a jego wiersz `go` wybiera wersję. Plik binarny
nazywa się `out` i znajduje się w katalogu roboczym. Jeśli masz kilka poleceń w `cmd/`, wskaż to, które ma zostać zbudowane:
`figala env set RAILPACK_GO_BIN=server --build`.

## Konfiguracja

Ten plik `figala.toml` w katalogu głównym repozytorium to dokładnie ten, który uruchomiliśmy:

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

- `predeploy` uruchamia się raz na wdrożenie z nowym obrazem, przed przełączeniem ruchu; jeśli się nie powiedzie, stara wersja nadal
  obsługuje ruch. W gotowym obrazie nie ma narzędzi Go, dlatego migracja jest trybem Twojego własnego pliku binarnego, a nie `go run`.

Kontrola stanu (`health`) musi zwrócić odpowiedź 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.
## Go na Figala

- **Port i baza danych** pochodzą ze środowiska:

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

- **Narzędzia do migracji**, takie jak goose lub golang-migrate, działają w tym trybie jako biblioteka, z osadzonymi plikami SQL
  (`//go:embed`).
- **Pliki obok pliku binarnego** (szablony, pliki statyczne) są odczytywane z katalogu roboczego; `embed` pozwala uniknąć tego problemu.
- **Praca w tle:** druga usługa z `start = "./out worker"` w tym samym pliku `figala.toml` (od planu Pro) lub usługa
  `cron`.
- **WebSocket i zdarzenia wysyłane przez serwer (SSE)** działają; wysyłaj heartbeat co najmniej co 30 sekund.

## Zmienne środowiskowe

- Ustawisz je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu. Więcej: [Zmienne i sekrety](../variables.md).
- Nowa zmienna jest sekretem (zamaskowanym, nigdy więcej niepokazywanym), chyba że jej nazwa ma publiczny prefiks.

## Ile to trwa

Nasza aplikacja testowa przeszła od `figala deploy` do działającego adresu w 4 minuty 9 sekund w dniu 2026-12-24; był to pierwszy build Go w projekcie.
Późniejsze buildy ponownie wykorzystują zainstalowane pakiety.

## Gdy wdrożenie się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: aplikacja nasłuchuje na stałym porcie zamiast na `PORT`, plik `go.sum` nie został zacommitowany lub pakiet main nie znajduje się w katalogu głównym
  ani w `cmd/`.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
- Wartości, w których musi się zmieścić każda aplikacja (rozmiar żądania, pamięć buildu, sandbox): [Limity](../limits.md).
