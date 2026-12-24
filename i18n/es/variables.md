---
description: Variables de entorno en Figala: secretos por defecto, prefijos públicos, valores en tiempo de build, ámbitos, referencias a bases de datos y otros servicios, secretos generados y las variables automáticas.
nav: Variables y secretos
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Variables y secretos

La configuración que no es código va en variables: claves, contraseñas, direcciones, feature flags. Una variable nueva es un
**secreto** salvo que su nombre tenga un prefijo público: el valor de un secreto se cifra, se enmascara en el log del build y no
se devuelve cuando listas las variables. [Cómo se gestionan los secretos](secrets.md) explica quién puede leerlos aun así y qué hacer
cuando uno se filtra.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Con MCP: `set_env` y `get_env`. Un cambio se aplica en el siguiente despliegue; `figala redeploy` vuelve a desplegar la versión
en producción sin hacer un build.

## Prefijos públicos y tiempo de build

Los nombres que empiezan por `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` o `GATSBY_`
no son secretos y también se pasan al build, porque el framework los incluye en el código que recibe el navegador.
Cambiar uno requiere un nuevo build (`figala deploy` o un push). Cualquier otra variable puede ponerse a disposición del build con
`--build`.

## Ámbitos

Una variable pertenece a un servicio (el valor por defecto), a un entorno, a un proyecto o a la organización (`--scope`). Prevalece
el ámbito más específico: el valor de un servicio sustituye al del entorno, que a su vez sustituye al del proyecto.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Referencias

Un valor puede apuntar a otro recurso del mismo entorno con `${{name.KEY}}`. Se resuelve en cada despliegue,
así que siempre tiene el valor actual; una referencia a un secreto es, a su vez, un secreto.

| Referencia | Valor |
|---|---|
| `${{db.DATABASE_URL}}` | la base de datos `db` ([Bases de datos](databases.md#the-variables-the-app-gets) enumera todas las claves) |
| `${{api.PRIVATE_URL}}` | `http://api`: el servicio `api` dentro de la red del proyecto |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: la dirección pública de `web` |
| `${{files.S3_BUCKET}}` | el bucket `files` y sus claves `S3_*` ([Almacenamiento de archivos](storage.md)) |
| `${{mail.SMTP_URL}}` | el correo de la aplicación con la credencial SMTP propia del servicio ([Correo de la aplicación](email.md)) |

Una referencia desconocida detiene el despliegue antes de que empiece el build (`build.variables_unresolved`, con el nombre de la
referencia); la versión anterior sigue en ejecución.

## En figala.toml

Los valores no secretos y las referencias pueden estar en el archivo; los secretos, nunca.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` crea un secreto aleatorio (64 caracteres hexadecimales) en el primer despliegue y lo conserva después: las
plantillas lo usan para las claves de sesión y de cifrado.

## Variables automáticas

Todos los servicios reciben estas variables; sus nombres están reservados, al igual que cualquier nombre que empiece por `FIGALA_`.

| Variable | Valor |
|---|---|
| `PORT` | el puerto en el que debe escuchar la aplicación, en `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production`, o el nombre de la vista previa (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | el id del despliegue en ejecución |
| `FIGALA_PUBLIC_URL` | la dirección pública del servicio, si la tiene |

## Desarrollo local

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` no escribe los secretos en el disco y accede a la base de datos a través de un túnel local.
