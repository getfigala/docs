---
description: Despliega una aplicación Flask con PostgreSQL en servidores de la UE: el figala.toml probado con gunicorn, un comando de migración antes de cada versión, cabeceras de proxy, límites y qué hacer cuando falla.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Desplegar Flask en Figala

Figala ejecuta tu aplicación Flask con gunicorn en servidores de la UE, con una base de datos PostgreSQL gestionada, dominios propios y
correo. Esta guía se comprobó con Flask 3.1, gunicorn 27 y psycopg 3.3 en Python 3.13 el 2026-12-24.

El plan gratuito ejecuta una aplicación con su propio PostgreSQL sin tarjeta; la aplicación se suspende tras 15 minutos sin peticiones y se activa con
la siguiente. Pro cuesta 12 € al mes por proyecto sin IVA: sin suspensión, un dominio propio, restauración a cualquier segundo de los últimos 14 días
([precios](https://figala.dev/pricing.md)).

## Desplegar

- **Desde tu carpeta:** `npx figala deploy`. La CLI empaqueta la carpeta sin `.env*`, `.git` ni los paquetes instalados, hace el build y
  espera hasta que la aplicación está en producción. Sin una cuenta, la despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  se despliega y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy flask --repo my-app`.

Figala hace el build con Railpack: un `requirements.txt`, un `pyproject.toml` con `uv.lock`, `poetry.lock` o `pdm.lock`, o un
`Pipfile` la convierte en una aplicación Python. La versión de Python se toma de `.python-version` o `runtime.txt`; si no, es la 3.13.

## Configuración

Este `figala.toml` en la raíz del repositorio es el que ejecutamos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "flask --app app migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `app:app` es el archivo y la variable de tu aplicación; con una factoría es `"app:create_app()"`.
- gunicorn tiene que estar en tu `requirements.txt`: `flask run` es el servidor de desarrollo.
- `predeploy` se ejecuta una vez por despliegue con la imagen nueva, antes de que cambie el tráfico; si falla, la versión anterior sigue
  sirviendo. Aquí es un comando de la propia aplicación (`@app.cli.command("migrate")`); con Flask-Migrate es `flask db upgrade`.

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación está lista; hasta entonces no se dirige tráfico a la versión nueva.
## Flask en Figala

- **La base de datos** se crea con el primer despliegue, y `DATABASE_URL` es una dirección `postgresql://` normal, que psycopg 3
  acepta tal cual. Con SQLAlchemy y psycopg 3, sustituye `postgresql://` por `postgresql+psycopg://`.
- **HTTPS detrás del proxy:** Figala termina HTTPS en el edge y reenvía el esquema original. Para `url_for(..., _external=True)`
  y las redirecciones seguras, envuelve la aplicación una vez:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **La clave de sesión:** `SECRET_KEY = { generate = "secret" }` en `[services.web.env]` crea una en el primer despliegue y
  la conserva después.
- **Memoria:** cada worker de gunicorn es un proceso propio. Dos workers de una aplicación pequeña caben en los 512 MB del plan gratuito; añade hilos
  (`--threads 4`) antes de añadir workers.
- **Trabajo en segundo plano** (desde el plan Pro): un segundo servicio con su propio `start`, por ejemplo `celery -A app worker`, en el mismo
  `figala.toml`. El broker es un contenedor de Valkey junto a él, accesible en `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **Los archivos subidos** no permanecen en el disco de la aplicación después de un despliegue: usa el [almacenamiento de archivos](../storage.md) o un volumen.

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del tipo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto. Más información: [Variables y secretos](../variables.md).
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público.

## Cuánto tarda

Nuestra aplicación de prueba pasó de `figala deploy` a una dirección en producción en 2 minutos y 27 segundos el 2026-12-24, en un proyecto que ya había hecho el build de una aplicación Python
antes. El primer build de un proyecto tarda de 4 a 6 minutos, porque descarga y descomprime la imagen de build.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más habituales: falta gunicorn en `requirements.txt`, la aplicación escucha en `127.0.0.1` en lugar de `0.0.0.0`, o el nombre del módulo
  en `start` es incorrecto.
- Logs: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
- Los números a los que debe ajustarse toda aplicación (tamaño de las peticiones, memoria de build, el sandbox): [Límites](../limits.md).
