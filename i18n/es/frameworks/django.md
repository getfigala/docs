---
description: Despliega una aplicación Django con PostgreSQL en servidores de la UE: el figala.toml probado con gunicorn, WhiteNoise y migraciones, una clave secreta generada, CSRF detrás del proxy, el usuario administrador, los límites y qué hacer cuando falla.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Desplegar Django en Figala

Figala ejecuta tu aplicación Django con gunicorn en servidores de la UE, con una base de datos PostgreSQL gestionada, dominios propios y
correo. Esta guía se comprobó con Django 6.1, gunicorn 27 y psycopg 3.3 en Python 3.13 el 2026-11-19.

El plan gratuito ejecuta una aplicación con su propio PostgreSQL sin tarjeta; la aplicación se suspende tras 15 minutos sin solicitudes y se reactiva con
la siguiente. Pro cuesta 12 € al mes por proyecto sin IVA: sin suspensión, un dominio propio y restauración a cualquier segundo de los últimos 14 días
([precios](https://figala.dev/pricing.md)).

## Desplegar

- **Desde tu carpeta:** `npx figala deploy`. La CLI empaqueta la carpeta sin `.env*`, `.git` ni los paquetes instalados, hace el build y
  espera hasta que la aplicación está en producción. Sin una cuenta, la despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  se despliega y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy django --repo my-app`.

Figala hace el build con Railpack: un `requirements.txt`, un `pyproject.toml` con `uv.lock`, `poetry.lock` o `pdm.lock`, o un
`Pipfile` hace que se trate como una aplicación Python. La versión de Python se toma de `.python-version` o `runtime.txt`; si no, es la 3.13.

## Configuración

Este `figala.toml` en la raíz del repositorio es el que usa la plantilla (su `predeploy` además reintenta dos veces, porque una base de datos
creada hace un minuto todavía puede reiniciarse):

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
build = "python manage.py collectstatic --noinput"
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "python manage.py migrate --noinput"
health = "/health/"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
DJANGO_SECRET_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

- `config.wsgi` es el paquete que contiene tu `wsgi.py`.
- `predeploy` se ejecuta una vez por despliegue con la nueva imagen, antes de que cambie el tráfico; si una migración falla, la versión anterior
  sigue atendiendo solicitudes.
- La clave secreta generada se crea en el primer despliegue y después no cambia.

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación esté lista; hasta entonces no se dirige tráfico a la nueva versión.
## Django en Figala

- **Los ajustes que importan** detrás del proxy de Figala:

  ```python
  import os

  SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "")
  DEBUG = os.environ.get("DJANGO_DEBUG") == "1"
  ALLOWED_HOSTS = ["*"]  # Figala routes only your project's addresses to the app; list your domains if you like
  PUBLIC_URL = os.environ.get("FIGALA_PUBLIC_URL", "")
  CSRF_TRUSTED_ORIGINS = [PUBLIC_URL] if PUBLIC_URL else []
  SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
  SESSION_COOKIE_SECURE = CSRF_COOKIE_SECURE = not DEBUG
  ```

  Con un dominio propio, añádelo a `CSRF_TRUSTED_ORIGINS`; de lo contrario, el formulario de inicio de sesión del panel de administración responde 403.
- **La base de datos:** `DATABASE_URL` es una dirección `postgresql://` normal; `dj-database-url` o unas pocas líneas con `urllib.parse` la convierten
  en la entrada de `DATABASES`.
- **Archivos estáticos:** WhiteNoise los sirve desde la aplicación (`whitenoise.middleware.WhiteNoiseMiddleware` justo después de
  `SecurityMiddleware`); `collectstatic` se ejecuta en el build.
- **El usuario administrador:** `figala run -- python manage.py createsuperuser` ejecuta el comando en tu máquina con las variables del
  servicio y accede a la base de datos a través de un túnel.
- **Los archivos multimedia subidos** no permanecen en el disco de la aplicación después de un despliegue: usa el [almacenamiento de archivos](../storage.md) con
  `django-storages`, o un volumen.
- **Celery** (a partir del plan Pro): un segundo servicio con `start = "celery -A config worker"` en el mismo `figala.toml`; el broker es un
  contenedor de Valkey junto a él, como en la [guía de Flask](flask.md#flask-on-figala).

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del tipo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto. Más información: [Variables y secretos](../variables.md).
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público.

## Cuánto tarda

La plantilla pasó a estar en producción desde una carpeta en menos de 5 minutos con un build en frío (de 229 a 287 segundos, 2026-11-19); los builds posteriores reutilizan la
caché.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más habituales: el nombre del paquete en `start` es incorrecto, `collectstatic` falla porque un ajuste necesita una variable que el build no
  tiene (dale un valor predeterminado), o la ruta de comprobación de estado no tiene barra final y responde con una redirección.
- Registros: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
- Los valores a los que debe ajustarse toda aplicación (tamaño de las solicitudes, memoria del build, el sandbox): [Límites](../limits.md).
