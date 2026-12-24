---
description: Postgres, MariaDB y Valkey en Figala: creación de una base de datos, las variables que recibe la aplicación, copias de seguridad, restauración a un momento concreto, túneles, consultas de solo lectura y acceso público.
updated: 2026-12-24
source: databases.md
source_hash: 8aaa4fd5d23410f5
translation: machine
---
# Bases de datos

Cada entorno de un proyecto puede tener una base de datos: **Postgres** (17 o 18, la versión predeterminada es la 18), **MariaDB** (12) o
**Valkey** (9). Postgres está en todos los planes; MariaDB y Valkey están en Pro, Studio y Agency ([precios](https://figala.dev/pricing.md)).
La base de datos se ejecuta junto a la aplicación, en el mismo proyecto, y su tamaño viene dado por el plan.

## Crear una

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

O en `figala.toml`, donde se crea en el siguiente despliegue:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Con MCP: `add_database` y después `database_status` con `wait_seconds: 50` hasta que esté `ready`.

## Las variables que recibe la aplicación

Cuando se crea una base de datos, el entorno recibe una variable que apunta a ella, si todavía no la tiene:
`DATABASE_URL` (Postgres, MariaDB) o `REDIS_URL` (Valkey). Es una referencia, `${{db.DATABASE_URL}}`, así que el valor es
siempre el actual. Las demás claves se pueden referenciar de la misma forma:

| Motor | Claves |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Todas son [secretos](secrets.md): al listar las variables no se muestran sus valores, y ninguna herramienta de MCP los devuelve. La
dirección está dentro de la red del proyecto; la conexión usa TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migraciones

Pon el comando de migración en `predeploy`. Se ejecuta una vez antes de que la nueva versión reciba tráfico; si falla, la versión
anterior sigue en ejecución.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Copias de seguridad y restauración

| Motor | Copia de seguridad | Restauración |
|---|---|---|
| Postgres | continua (el registro de escritura anticipada cada 60 segundos) y una copia base diaria, en almacenamiento de archivos de la UE; en el plan gratuito, una copia de seguridad diaria que se conserva 3 días | a cualquier segundo dentro del periodo del plan (Pro 14 días, Business 30); en el plan gratuito, a la última copia de seguridad diaria |
| MariaDB | un volcado diario | al último volcado (como máximo se pierde un día de datos) |
| Valkey | una instantánea cada hora | a la última instantánea (como máximo una hora) |

Una restauración nunca sobrescribe la base de datos en ejecución. Crea una nueva junto a ella; la compruebas y después la pones en lugar de la actual:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

De las bases de datos de las vistas previas no se hacen copias de seguridad.

## Conectarte desde tu ordenador

No necesitas acceso público para llegar a la base de datos: la CLI abre un túnel (un WebSocket a la plataforma) hacia un puerto
local.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Consultas

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

Una consulta es de solo lectura salvo que pases `--write` (admin, pide confirmación antes). Devuelve 200 filas de forma predeterminada, 5000 como máximo
(`--limit`), y se detiene a los 15 segundos. Con MCP es `query_database`, siempre de solo lectura. Solo para Postgres.

## Solo para Postgres

- **Extensiones** (`extensions` en `figala.toml`, o `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  selecciona la imagen de PostGIS, por lo que se elige al crear la base de datos.
- **Pooler de conexiones:** `figala db pool on` pone PgBouncer (modo de transacción) delante; `DATABASE_URL` apunta entonces a
  él, y `DATABASE_URL_DIRECT` sigue apuntando a la base de datos. Ejecuta `figala redeploy` después.
- **Acceso público:** `figala db public on --allow 203.0.113.0/24` abre `<db>--<project>.db.figala.app` a las
  direcciones que indiques. Conéctate con la verificación completa del certificado: `figala db ca` guarda la CA de la base de datos
  (`sslmode=verify-full`).
