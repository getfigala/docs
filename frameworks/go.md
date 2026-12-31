---
description: Deploy a Go web service with PostgreSQL on servers in the EU: no Dockerfile needed, the tested figala.toml, migrations with the same binary, limits and what to do when it fails.
updated: 2026-12-26
---

# Deploy a Go app on Figala

Figala builds your Go module into one static binary and runs it on servers in the EU, with a managed PostgreSQL database,
custom domains and email. This guide was checked with Go 1.27, `net/http` and pgx 5.13 on 2026-12-24. Gin, Echo, Chi and
Fiber apps start the same way.

The free plan runs one app with its own PostgreSQL without a card; the app sleeps after 15 minutes without requests and wakes on
the next one. Pro is €12<!--ar--> a month per project: no sleep, a custom domain, restore to any minute of the last 14 days
([pricing](https://figala.dev/pricing.md)).

## Deploy

- **From your folder:** `npx figala@latest deploy`. The CLI packs the folder without `.env*`, `.git` and installed packages, builds it and
  waits until the app is live. Without an account it deploys anyway and prints a link to claim the app.
- **From GitHub:** in the dashboard open **Deploy a repository** and pick it, or run `figala git connect owner/name` (an
  agent: `connect_git`, then `deploy`). It builds right away, and after that every push to the branch deploys. With the Pro
  plan every pull request gets a preview with its own address.
- **With your AI agent:** ask it to put the app online on Figala and give it `https://figala.dev/agents.md`.
- **From the template:** `figala templates deploy go --repo my-app`.

Figala builds with Railpack: a `go.mod` in the root makes it a Go app, and its `go` line picks the version. The binary is
called `out` in the working directory. With several commands under `cmd/`, name the one to build:
`figala env set RAILPACK_GO_BIN=server --build`.

## Configuration

This `figala.toml` in the repository root is the one we ran:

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

- `predeploy` runs once per deployment with the new image, before traffic switches; if it fails, the old version keeps
  serving. The Go toolchain is not in the finished image, so the migration is a mode of your own binary, not `go run`.

The health check (`health`) must answer 2xx when the app is ready; until then no traffic is switched to the new version.
## Go on Figala

- **The port and the database** come from the environment:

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

- **Migration tools** such as goose or golang-migrate work as a library in that mode, with the SQL files embedded
  (`//go:embed`).
- **Files next to the binary** (templates, static files) are read from the working directory; `embed` avoids the question.
- **Background work:** a second service with `start = "./out worker"` in the same `figala.toml` (from the Pro plan), or a `cron`
  service.
- **WebSockets and server-sent events** work; send a heartbeat at least every 30 seconds.

## Environment variables

- Set them with `figala env set KEY=value` or `set_env` (MCP); `${{db.DATABASE_URL}}`-style references point at the
  project's resources. More: [Variables and secrets](../variables.md).
- A new variable is a secret (masked, never shown again) unless its name has a public prefix.

## How long it takes

Our test app went from `figala deploy` to a live address in 4 minutes 9 seconds on 2026-12-24, the first Go build of the project.
Later builds reuse the installed packages.

## When it fails

- `figala deploy --json` returns the cause and a fix; an agent calls `explain_failure`.
- The most common causes: the app listens on a fixed port instead of `PORT`, `go.sum` is not committed, or the main package is not in the root
  or under `cmd/`.
- Logs: `figala logs --since 1h` (the app) and `figala logs --build` (the last build).
- The numbers every app has to fit (request size, build memory, the sandbox): [Limits](../limits.md).
