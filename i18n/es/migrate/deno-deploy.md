---
description: Mueve una aplicación de Deno Deploy a Figala antes de su cierre en abril de 2027: Deno.serve tal cual, Deno KV a Postgres con un script de copia probado, Deno.cron como servicio cron, las variables, una base de datos Prisma Postgres y el dominio.
nav: Desde Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Migrar desde Deno Deploy

Deno Deploy cierra en abril de 2027: el 9 de octubre de 2026 el equipo de Deno anunció que se une a Cloudflare y que Deno Deploy
seguirá funcionando seis meses más. Los clientes de pago reciben su ayuda para pasar a Cloudflare Workers. Si prefieres conservar un proceso
de servidor y `Deno.serve`, este es el camino a Figala: la aplicación se ejecuta en un contenedor con el mismo runtime de Deno.

La aplicación antigua sigue atendiendo a tus usuarios hasta el último paso, así que puedes parar en cualquier momento. Esta página está escrita por Figala; lo que dice
sobre Deno Deploy se leyó en la propia documentación de Deno el 24 de diciembre de 2026 ([fuentes](#sources)). Ese mismo día desplegamos la aplicación de ejemplo de esta página con su base de datos
y ejecutamos el comando de su tarea nocturna en el contenedor.

## 1. Escribe figala.toml

El código que responde a las peticiones se queda como está. Una llamada a `Deno.serve(handler)` escucha en el puerto 8000, así que indica ese puerto a Figala. Los ajustes
salen de la clave `deploy` de tu `deno.json` o de la configuración de la aplicación en el panel:

| En Deno Deploy | En `figala.toml` |
|---|---|
| Punto de entrada | `start`, con los permisos escritos de forma explícita |
| Argumentos | al final de `start` |
| Comando de instalación, comando de build | `build`; omítelo si el detectado es correcto |
| Comando previo al despliegue | `predeploy` |
| Directorio de la aplicación | `root` |
| `Deno.cron()` | un servicio con `type = "cron"` |
| Prisma Postgres | `[databases.db]` con `engine = "postgres"` |
| Deno KV | una tabla en la misma base de datos Postgres ([paso 3](#3-replace-deno-kv)) |
| Secretos, variables de entorno | `figala env set KEY=value` |
| Timelines (producción, rama, vista previa) | el entorno de producción y [vistas previas](../previews.md) en las pull requests (plan Pro y superiores) |

Un ejemplo completo, una aplicación con una base de datos, una migración y una tarea nocturna:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "deno run --allow-net --allow-env main.ts"
predeploy = "deno run --allow-net --allow-env migrate.ts"
port = 8000
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "0 3 * * *"
command = "deno run --allow-net --allow-env cleanup.ts"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Después, `npx figala deploy`. En Deno Deploy el runtime tiene un conjunto fijo de flags; aquí el comando es tuyo, así que concede lo que la aplicación necesita
(`--allow-read` para archivos, por ejemplo) y nada más.

## 2. Mueve las variables

Copia los valores sin cifrar de la sección **Environment Variables** de la aplicación a un archivo `.env`. Deno Deploy no vuelve a mostrar un secreto
después de crearlo: toma esos valores de su origen o crea otros nuevos. Omite `DATABASE_URL` y los valores `PG*`, que en Figala provienen de la
base de datos del propio proyecto. Después:

```bash
figala env push .env
```

Cada valor se guarda como secreto; con un agente es `set_env`. `Deno.env.get` los lee como antes. El código que lee `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` o `DENO_TIMELINE` necesita un valor propio. Elimina el archivo `.env` cuando termines.

## 3. Sustituye Deno KV

Omite este paso si la aplicación no llama a `Deno.openKv`. Las entradas van a una sola tabla de Postgres, y un pequeño módulo ofrece al código las
llamadas que ya usa: `get`, `set` con `expireIn`, `delete` y `list` por prefijo.

`migrate.ts`, el comando previo al despliegue, crea la tabla:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
await sql`
  create table if not exists kv (
    key text collate "C" primary key,
    value jsonb not null,
    expires_at timestamptz
  )`;
await sql.end();
```

`kv.ts` sustituye la línea `const kv = await Deno.openKv()`; importa `kv` desde él:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
type Key = (string | number | boolean)[];
const live = sql`(expires_at is null or expires_at > now())`;

export const kv = {
  async get<T>(key: Key) {
    const [row] = await sql`select value from kv where key = ${JSON.stringify(key)} and ${live}`;
    return { key, value: (row?.value ?? null) as T | null };
  },
  async set(key: Key, value: unknown, options?: { expireIn?: number }) {
    const expires = options?.expireIn ? new Date(Date.now() + options.expireIn) : null;
    await sql`
      insert into kv values (${JSON.stringify(key)}, ${sql.json(value as never)}, ${expires})
      on conflict (key) do update set value = excluded.value, expires_at = excluded.expires_at`;
  },
  async delete(key: Key) {
    await sql`delete from kv where key = ${JSON.stringify(key)}`;
  },
  async *list<T>({ prefix }: { prefix: Key }) {
    const start = JSON.stringify(prefix).slice(0, -1) + (prefix.length ? "," : "");
    for (const row of await sql`select key, value from kv where starts_with(key, ${start}) and ${live} order by key`) {
      yield { key: JSON.parse(row.key) as Key, value: row.value as T };
    }
  },
};
```

Ambos importan `postgres`, así que añádelo a `deno.json`: `"imports": { "postgres": "npm:postgres@^3" }`.

Lo que no cubre: una transacción `atomic()` pasa a ser una transacción SQL (`sql.begin`), un contador pasa a ser una sola sentencia `update`, y
`watch` y las colas necesitan un diseño propio. `list` ordena las claves como texto, así que el número 10 va antes que el 9.

Las filas caducadas quedan ocultas para el código, y la tarea nocturna del ejemplo las elimina. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Copia las entradas

Despliega la aplicación una vez, para que la tabla exista. Después ejecuta este script en tu ordenador. `kv-to-postgres.ts`:

```ts
// Copies every entry of a Deno KV database into the kv table.
import postgres from "npm:postgres@3";

const kv = await Deno.openKv(Deno.env.get("KV_URL"));
const sql = postgres(Deno.env.get("DATABASE_URL")!);

// JSON has no bigint, no counter and no bytes: numbers become strings, bytes become base64.
const plain = (x: unknown) =>
  JSON.stringify(x, (_, v) =>
    typeof v === "bigint" ? v.toString()
    : v instanceof Deno.KvU64 ? v.value.toString()
    : v instanceof Uint8Array ? v.toBase64()
    : v);

let copied = 0;
for await (const { key, value } of kv.list({ prefix: [] })) {
  await sql`
    insert into kv (key, value) values (${plain(key)}, ${plain(value)}::text::jsonb)
    on conflict (key) do update set value = excluded.value`;
  copied++;
}
const [{ rows }] = await sql`select count(*)::int as rows from kv`;
console.log(`${copied} entries copied, ${rows} rows in Postgres`);
await sql.end();
kv.close();
```

```bash
export KV_URL="https://api.deno.com/v2/databases/<Database ID>/connect"
read -rs DENO_KV_ACCESS_TOKEN && export DENO_KV_ACCESS_TOKEN
figala run -- deno run -A --unstable-kv kv-to-postgres.ts
```

El token de acceso se crea en los ajustes de la organización en Deno Deploy; `read` evita que quede en el historial de tu shell. `figala run`
proporciona al script la `DATABASE_URL` de la aplicación a través de un túnel; no hay que abrir nada a internet. El script muestra cuántas entradas ha copiado, y puedes ejecutarlo
de nuevo: una entrada que ya existe se sobrescribe. Deno KV no indica cuándo caduca una entrada, así que las copiadas permanecen hasta que las definas de nuevo o las elimines.

Ejecutamos el script con una base de datos Deno KV local de 305 entradas (cadenas, números, fechas, contadores, bytes); la dirección de arriba es la que
Deno documenta para sus bases de datos alojadas.

## 4. Copia la base de datos Postgres

En la página de la base de datos en Deno Deploy, copia la cadena de conexión (`DATABASE_URL`) de la base de datos de producción. Después, en tu ordenador:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` ejecuta el `psql` de tu ordenador contra la base de datos de Figala a través de un túnel; no hay que abrir nada a
internet. Compara después el número de filas de tus tablas más importantes: `figala db query "select count(*) from users"`.

La copia es una instantánea: las filas escritas en la base de datos antigua después de hacerla no se trasladan. Copia una vez para probar y otra justo antes del cambio, en una
base de datos nueva.

## 5. Convierte Deno.cron en un servicio cron

`Deno.cron()` necesita un proceso en ejecución. En el plan gratuito la aplicación se suspende cuando nadie la visita, así que una programación dentro de la aplicación no se activaría. Mueve el
cuerpo del handler a su propio archivo y asígnale un servicio, como `cleanup` en el ejemplo. La programación está en UTC, con los mismos cinco campos. `backoffSchedule` no tiene
equivalente: una ejecución fallida no se repite hasta su próxima hora programada, así que reintenta dentro del script si es importante. Una ejecución puede durar hasta una hora.

El plan gratuito tiene una tarea cron. Si hay más tareas, o comparten un script o necesitan el plan Pro.

## 6. Comprueba y después cambia el dominio

La aplicación se ejecuta primero en `<project>.figala.app`. Cuando todo funcione allí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara el certificado antes de que se mueva el tráfico ([mover un dominio en producción](../domains.md#moving-a-live-domain-without-downtime)). En tu proveedor de DNS, sustituye los
registros de Deno Deploy por los que muestra Figala y elimina el registro `_acme-challenge` antiguo. Los enlaces a una dirección `*.deno.net` necesitan la nueva.

Conserva la aplicación antigua unos días. Para volver atrás, apunta de nuevo el registro a la dirección antigua.

## Qué es diferente

- **El propio runtime de Deno.** El equipo de Deno prometió un año de versiones mensuales con correcciones de errores y actualizaciones de seguridad desde octubre de 2026; después
  deja de desarrollarlo, y sigue siendo de código abierto. Si más adelante quieres dejarlo, una aplicación Hono se ejecuta en Node con `@hono/node-server`, en
  el mismo servicio.
- **Una sola región**, Núremberg, en Alemania. Los datos se almacenan allí; Deno KV mantiene su copia principal en el norte de Virginia.
- **Un precio fijo por proyecto.** Pro cuesta 12 € al mes sin IVA para un máximo de 3 servicios en 1 GB de memoria, con la base de datos incluida
  ([precios](https://figala.dev/pricing.md)).
- **El plan gratuito** ejecuta un servicio web, una tarea cron y una base de datos Postgres sin tarjeta, también para uso comercial; la aplicación se suspende tras 15
  minutos sin peticiones.
- **El correo** forma parte de la plataforma: [correo de la aplicación](../email.md) por SMTP.

## Con un agente de IA

Pega esto en Claude Code, Codex, Cursor u otro agente, en el repositorio de la aplicación:

<!-- prompt -->

> Mueve esta aplicación de Deno Deploy a Figala. Lee primero https://figala.dev/agents.md y https://figala.dev/docs/migrate/deno-deploy.md. Escribe
> figala.toml, sustituye Deno KV y Deno.cron si la aplicación los usa, despliega y avísame antes de copiar datos o cambiar el DNS.

<!-- /prompt -->

## Fuentes

Leídas el 24 de diciembre de 2026:

- [Deno se une a Cloudflare](https://deno.com/blog/cloudflare) (9 de octubre de 2026), y el aviso en la [documentación de Deno Deploy](https://docs.deno.com/deploy/)
- [Builds y configuración de la aplicación](https://docs.deno.com/deploy/reference/builds/)
- [Variables de entorno y contextos](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), con las regiones y el acceso desde fuera
- [Bases de datos](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Dominios](https://docs.deno.com/deploy/reference/domains/)
