---
description: Despliega un servicio web en Go con PostgreSQL en servidores de la UE: sin necesidad de Dockerfile, con el figala.toml probado, migraciones con el mismo binario, límites y qué hacer cuando falla.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Desplegar una aplicación Go en Figala

Figala compila tu módulo de Go en un único binario estático y lo ejecuta en servidores de la UE, con una base de datos PostgreSQL gestionada,
dominios propios y correo. Esta guía se comprobó con Go 1.27, `net/http` y pgx 5.13 el 2026-12-24. Las aplicaciones con Gin, Echo, Chi y
Fiber se inician de la misma forma.

El plan gratuito ejecuta una aplicación con su propio PostgreSQL sin tarjeta; la aplicación entra en reposo tras 15 minutos sin solicitudes y se activa con
la siguiente. Pro cuesta 12 € al mes por proyecto, sin IVA: sin reposo, un dominio propio y restauración a cualquier segundo de los últimos 14 días
([precios](https://figala.dev/pricing.md)).

## Desplegar

- **Desde tu carpeta:** `npx figala deploy`. La CLI empaqueta la carpeta sin `.env*`, `.git` ni los paquetes instalados, hace el build y
  espera hasta que la aplicación está en producción. Sin una cuenta, la despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  inicia un despliegue y, con el plan Pro, cada pull request recibe una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy go --repo my-app`.

Figala hace el build con Railpack: un `go.mod` en la raíz la convierte en una aplicación Go, y su línea `go` elige la versión. El binario se
llama `out` y está en el directorio de trabajo. Si tienes varios comandos en `cmd/`, indica cuál hay que compilar:
`figala env set RAILPACK_GO_BIN=server --build`.

## Configuración

Este `figala.toml` en la raíz del repositorio es el que ejecutamos:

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

- `predeploy` se ejecuta una vez por despliegue con la nueva imagen, antes de que se cambie el tráfico; si falla, la versión anterior sigue
  sirviendo tráfico. Las herramientas de Go no están en la imagen final, así que la migración es un modo de tu propio binario, no `go run`.

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación está lista; hasta entonces no se dirige tráfico a la nueva versión.
## Go en Figala

- **El puerto y la base de datos** vienen del entorno:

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

- **Las herramientas de migración** como goose o golang-migrate funcionan como biblioteca en ese modo, con los archivos SQL incrustados
  (`//go:embed`).
- **Los archivos junto al binario** (plantillas, archivos estáticos) se leen desde el directorio de trabajo; `embed` evita la cuestión.
- **Trabajo en segundo plano:** un segundo servicio con `start = "./out worker"` en el mismo `figala.toml` (a partir del plan Pro), o un servicio
  `cron`.
- **Los WebSockets y los eventos enviados por el servidor** funcionan; envía un heartbeat al menos cada 30 segundos.

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del tipo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto. Más información: [Variables y secretos](../variables.md).
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público.

## Cuánto tarda

Nuestra aplicación de prueba pasó de `figala deploy` a una dirección en producción en 4 minutos y 9 segundos el 2026-12-24, en el primer build de Go del proyecto.
Los builds posteriores reutilizan los paquetes instalados.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más habituales: la aplicación escucha en un puerto fijo en lugar de `PORT`, `go.sum` no está incluido en un commit, o el paquete main no está en la raíz
  ni en `cmd/`.
- Logs: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
- Los números a los que debe ajustarse toda aplicación (tamaño de las solicitudes, memoria del build, el sandbox): [Límites](../limits.md).
