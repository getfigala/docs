---
description: Despliega una aplicación FastAPI con PostgreSQL en servidores de la UE: el figala.toml probado con uvicorn, migraciones antes de cada versión, conexiones asíncronas, límites y qué hacer cuando falla.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# Desplegar FastAPI en Figala

Figala ejecuta tu aplicación FastAPI como servidor en la UE, con una base de datos PostgreSQL gestionada, dominios propios y correo. Esta
guía se comprobó con FastAPI 0.168, uvicorn 0.58 y asyncpg 0.32 en Python 3.13 el 2026-12-24.

El plan gratuito ejecuta una aplicación con su propio PostgreSQL sin tarjeta; la aplicación se suspende tras 15 minutos sin peticiones y se reactiva con
la siguiente. Pro cuesta 12 € al mes por proyecto, sin IVA: sin suspensión, un dominio propio y restauración a cualquier segundo de los últimos 14 días
([precios](https://figala.dev/pricing.md)).

## Desplegar

- **Desde tu carpeta:** `npx figala deploy`. La CLI empaqueta la carpeta sin `.env*`, `.git` ni los paquetes instalados, hace el build y
  espera hasta que la aplicación está en producción. Si no tienes cuenta, la despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  se despliega y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy fastapi --repo my-app`.

Figala hace el build con Railpack: un `requirements.txt`, un `pyproject.toml` con `uv.lock`, `poetry.lock` o `pdm.lock`, o un
`Pipfile` la convierte en una aplicación Python. La versión de Python se toma de `.python-version` o `runtime.txt`; si no, es la 3.13.

## Configuración

Este `figala.toml` en la raíz del repositorio es el que ejecutamos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "uvicorn main:app --host 0.0.0.0 --port $PORT --forwarded-allow-ips '*'"
predeploy = "python migrate.py"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `main:app` es el archivo y la variable de tu aplicación; para un paquete es, por ejemplo, `app.main:app`.
- `--forwarded-allow-ips '*'` hace que uvicorn lea el esquema original, de modo que las redirecciones y `request.url` indican `https`. Solo
  el proxy de Figala y los propios servicios del proyecto pueden acceder a la aplicación, así que aquí es seguro confiar en ellos.
- `predeploy` se ejecuta una vez por despliegue con la nueva imagen, antes de que cambie el tráfico; si falla, la versión anterior sigue
  sirviendo. Con Alembic es `alembic upgrade head`.

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación está lista; hasta entonces no se dirige tráfico a la nueva versión.
## FastAPI en Figala

- **La base de datos** se crea con el primer despliegue, y `DATABASE_URL` es una dirección `postgresql://` normal. asyncpg la
  acepta tal cual:

  ```python
  import os
  from contextlib import asynccontextmanager

  import asyncpg
  from fastapi import FastAPI


  @asynccontextmanager
  async def lifespan(app: FastAPI):
      app.state.pool = await asyncpg.create_pool(os.environ["DATABASE_URL"], min_size=1, max_size=5)
      yield
      await app.state.pool.close()


  app = FastAPI(lifespan=lifespan)


  @app.get("/health")
  async def health():
      await app.state.pool.fetchval("select 1")
      return {"ok": True}
  ```

- **SQLAlchemy** necesita el driver en la dirección: sustituye `postgresql://` por `postgresql+asyncpg://` (asíncrono) o
  `postgresql+psycopg://` en tu configuración.
- **Más workers:** `--workers 2` inicia dos procesos; cada uno tiene su propio pool de conexiones y su propia memoria. En el plan gratuito
  (512 MB), lo adecuado es empezar con un worker.
- **Trabajo en segundo plano:** un segundo servicio con su propio `start` en el mismo `figala.toml`, o un servicio `cron`. El plan gratuito tiene espacio
  para un servicio web y una tarea cron; un worker permanente necesita Pro.
- **Búsqueda vectorial:** `extensions = ["pgvector"]` en `[databases.db]`.
- **Los WebSockets y los server-sent events** funcionan; envía un heartbeat al menos cada 30 segundos.

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del tipo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto. Más información: [Variables y secretos](../variables.md).
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público.

## Cuánto tarda

Nuestra aplicación de prueba pasó de `figala deploy` a una dirección en producción en 5 minutos y 47 segundos el 2026-12-24, con un almacén de builds vacío: el primer
build descarga y descomprime la imagen de build y Python. El segundo despliegue de la misma aplicación, con los paquetes instalados reutilizados, tardó 2 minutos y 3 segundos.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más habituales: la aplicación escucha en `127.0.0.1` en lugar de `0.0.0.0`, el nombre del módulo en `start` es incorrecto, o un paquete necesita una
  biblioteca del sistema que no está en la imagen (en ese caso, usa un `Dockerfile`).
- Registros: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
- Los números a los que debe ajustarse toda aplicación (tamaño de las peticiones, memoria de build, el sandbox): [Límites](../limits.md).
