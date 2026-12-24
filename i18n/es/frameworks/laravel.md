---
description: Despliega una aplicación Laravel con PostgreSQL en servidores de la UE: el figala.toml probado con FrankenPHP, una clave de aplicación generada, migraciones antes de cada versión, HTTPS detrás del proxy, colas, archivos, correo, límites y qué hacer cuando falla.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Desplegar Laravel en Figala

Figala ejecuta tu aplicación Laravel con FrankenPHP en servidores de la UE, con una base de datos PostgreSQL gestionada, dominios propios y
correo. Esta guía se comprobó con una aplicación nueva de Laravel 13 en PHP 8.3 y Node 24 el 2026-12-24.

El plan gratuito ejecuta una aplicación con su propio PostgreSQL sin tarjeta; la aplicación se suspende tras 15 minutos sin peticiones y se reactiva con
la siguiente. Pro cuesta 12 € al mes por proyecto sin IVA: sin suspensión, un dominio propio y restauración a cualquier segundo de los últimos 14 días
([precios](https://figala.dev/pricing.md)).

## Desplegar

- **Desde tu carpeta:** `npx figala deploy`. La CLI empaqueta la carpeta sin `.env*`, `.git` ni los paquetes instalados, hace el build y
  espera hasta que la aplicación está en producción. Sin una cuenta, la despliega igualmente y muestra un enlace para reclamar la aplicación.
- **Desde GitHub:** conecta el repositorio (`figala git connect owner/name`, o `connect_git`); cada push a la rama
  se despliega y, con el plan Pro, cada pull request obtiene una vista previa con su propia dirección.
- **Con tu agente de IA:** pídele que ponga la aplicación en línea en Figala y dale `https://figala.dev/agents.md`.
- **Desde la plantilla:** `figala templates deploy laravel --repo my-app`.

Figala hace el build con Railpack: un `composer.json` con un archivo `artisan` la identifica como aplicación Laravel. El build ejecuta `composer install` y, cuando
hay un `package.json`, `npm install` y `npm run build` para Vite. La raíz web es `public`. La versión de PHP se toma de `composer.json`:
`^8.3` da PHP 8.3, `^8.4` da 8.4.

## Configuración

Este `figala.toml` en la raíz del repositorio es el que ejecutamos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
# A new database may still restart in its first minutes: the migration retries twice.
predeploy = "php artisan migrate --force || { sleep 20; php artisan migrate --force; } || { sleep 40; php artisan migrate --force; }"
health = "/up"

[services.web.env]
APP_ENV = "production"
APP_DEBUG = "false"
APP_SECRET = { generate = "secret" }
APP_URL = "${{web.PUBLIC_URL}}"
LOG_CHANNEL = "stderr"
DB_CONNECTION = "pgsql"
DB_URL = "${{db.DATABASE_URL}}"
RAILPACK_SKIP_MIGRATIONS = "true"

[databases.db]
engine = "postgres"
```

Lo acompañan tres pequeños cambios en la aplicación:

1. **La extensión de PostgreSQL**, en la parte `require` de `composer.json`: `"ext-pdo_pgsql": "*"`. Railpack instala las extensiones de PHP que
   `composer.json` nombra.
2. **La clave de la aplicación** a partir del secreto generado, en `config/app.php`. Se crea en el primer despliegue y después no cambia. Si
   ya tienes una `APP_KEY`, defínela con `figala env set APP_KEY=...` en su lugar, y tendrá prioridad:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS detrás del proxy**, en `bootstrap/app.php`; sin esto, Laravel escribe enlaces `http://`:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Solo el proxy de Figala y los propios servicios del proyecto pueden llegar a la aplicación, así que aquí es seguro confiar en ellos.

Qué hacen las líneas de `figala.toml`:

- `predeploy` se ejecuta una vez por despliegue con la imagen nueva, antes de que cambie el tráfico; si una migración falla, la versión antigua sigue
  sirviendo.
- `RAILPACK_SKIP_MIGRATIONS` desactiva la segunda migración que el script de inicio de Railpack ejecutaría en cada arranque. El script sigue enlazando el
  disco público, vacía la caché y guarda en caché la configuración, las rutas y las vistas con las variables de la aplicación en ejecución.
- `APP_URL` es la dirección `figala.app` de la aplicación. Después de conectar tu dominio propio, ponle ese valor: `APP_URL = "https://www.example.com"`.
- `/up` es la ruta de estado propia de Laravel.

La comprobación de estado (`health`) debe responder 2xx cuando la aplicación está lista; hasta entonces no se dirige tráfico a la versión nueva.

## Laravel en Figala

- **Las sesiones, la caché y la cola** usan la base de datos en una aplicación Laravel nueva, así que funcionan sin nada más.
- **Comandos de Artisan:** `figala run -- php artisan tinker` se ejecuta en tu máquina con las variables del servicio y llega a la base de datos a través de
  un túnel.
- **El worker de la cola** (a partir del plan Pro) es un segundo servicio en el mismo `figala.toml`, con `type = "worker"`, los mismos valores de `[env]` y
  `start = "php artisan queue:work --max-time=3600"`.
- **El planificador** es un servicio cron: `type = "cron"`, `schedule = "*/5 * * * *"` y `command = "php artisan schedule:run"`. Los horarios están en UTC.
- **Los archivos subidos** no permanecen en el disco de la aplicación después de un despliegue: usa el [almacenamiento de archivos](../storage.md) con el disco `s3` de Laravel
  (`league/flysystem-aws-s3-v3`), o un volumen.
- **Correo:** activa el [correo de la aplicación](../email.md) y define `MAIL_MAILER = "smtp"` y `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Variables de entorno

- Defínelas con `figala env set KEY=value` o `set_env` (MCP); las referencias del tipo `${{db.DATABASE_URL}}` apuntan a los
  recursos del proyecto. Más información: [Variables y secretos](../variables.md).
- Una variable nueva es un secreto (enmascarado, no se vuelve a mostrar nunca) salvo que su nombre tenga un prefijo público. Las variables `VITE_` son públicas y se pasan
  al build.

## Cuánto tarda

Nuestra aplicación de prueba pasó de `figala deploy` a una dirección en producción en 7 minutos y 39 segundos el 2026-12-24, como primer build de un proyecto nuevo: PHP con
sus extensiones, Node, los paquetes de Composer y npm y el build de Vite parten todos de un almacén de builds vacío. La misma aplicación,
desplegada de nuevo sin cambios, tardó 1 minuto.

## Cuando falla

- `figala deploy --json` devuelve la causa y una solución; un agente llama a `explain_failure`.
- Las causas más comunes: `could not find driver` significa que falta `ext-pdo_pgsql` en `composer.json`; `No application encryption key`
  significa que no está definida ni `APP_KEY` ni `APP_SECRET`; un `composer.lock` creado con una versión de PHP más reciente que la de `composer.json` detiene
  `composer install`.
- Registros: `figala logs --since 1h` (la aplicación) y `figala logs --build` (el último build).
- Los números a los que debe ajustarse toda aplicación (tamaño de las peticiones, memoria del build, el sandbox): [Límites](../limits.md).
