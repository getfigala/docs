---
description: Move an app from Deno Deploy to Figala before it shuts down in April 2027: Deno.serve as it is, Deno KV to Postgres with a tested copy script, Deno.cron as a cron service, variables, a Prisma Postgres database and the domain.
updated: 2026-12-26
nav: From Deno Deploy
---

# Migrate from Deno Deploy

Deno Deploy shuts down in April 2027: on 9 October 2026 the Deno team announced that it is joining Cloudflare, and that Deno Deploy
runs for six more months. Paying customers get help from them with a move to Cloudflare Workers. If you would rather keep a server
process and `Deno.serve`, this is the way to Figala: the app runs in a container with the same Deno runtime.

The old app keeps serving your users until the last step, so you can stop at any point. This page is written by Figala; what it says
about Deno Deploy was read in Deno's own documentation on 24 December 2026 ([sources](#sources)). On the same day we deployed the example app of this page with its database,
and ran the command of its nightly job in the container.

## 1. Write figala.toml

The code that answers requests stays as it is. A `Deno.serve(handler)` call listens on port 8000, so tell Figala that port. The settings
come from the `deploy` key of your `deno.json`, or from the app configuration in the dashboard:

| On Deno Deploy | In `figala.toml` |
|---|---|
| Entrypoint | `start`, with the permissions written out |
| Arguments | at the end of `start` |
| Install command, Build command | `build`; leave it out where the detected one is right |
| Pre-deploy command | `predeploy` |
| App directory | `root` |
| `Deno.cron()` | a service with `type = "cron"` |
| Prisma Postgres | `[databases.db]` with `engine = "postgres"` |
| Deno KV | a table in the same Postgres database ([step 3](#3-replace-deno-kv)) |
| Secrets, environment variables | `figala env set KEY=value` |
| Timelines (production, branch, preview) | the production environment, and [previews](../previews.md) on pull requests (Pro plan and up) |

A complete example, an app with a database, a migration and a nightly job:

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

Then `npx figala@latest deploy`. On Deno Deploy the runtime has a fixed set of flags; here the command is yours, so grant what the app needs
(`--allow-read` for files, for example) and nothing else.

## 2. Move the variables

Copy the plain values from the app's **Environment Variables** section into a `.env` file. Deno Deploy does not show a secret again
after it was created: take those from where they came from, or create new ones. Leave out `DATABASE_URL` and the `PG*` values, which come from the
project's own database on Figala. Then:

```bash
figala env push .env
```

Every value is stored as a secret; with an agent it is `set_env`. `Deno.env.get` reads them as before. Code that reads `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` or `DENO_TIMELINE` needs a value of your own. Delete the `.env` file when you are done.

## 3. Replace Deno KV

Skip this step if the app does not call `Deno.openKv`. The entries go into one Postgres table, and a small module gives the code the
calls it already uses: `get`, `set` with `expireIn`, `delete` and `list` by prefix.

`migrate.ts`, the pre-deploy command, creates the table:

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

`kv.ts` replaces the `const kv = await Deno.openKv()` line; import `kv` from it:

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

Both import `postgres`, so add it to `deno.json`: `"imports": { "postgres": "npm:postgres@^3" }`.

What it does not cover: an `atomic()` transaction becomes an SQL transaction (`sql.begin`), a counter becomes one `update` statement, and
`watch` and queues need a design of their own. `list` sorts keys as text, so the number 10 comes before 9.

Expired rows are hidden from the code, and the nightly job of the example deletes them. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Copy the entries

Deploy the app once, so that the table exists. Then run this script on your computer. `kv-to-postgres.ts`:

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

The access token is created in the organization's settings on Deno Deploy; `read` keeps it out of your shell history. `figala run`
gives the script the app's `DATABASE_URL` through a tunnel; nothing has to be opened to the internet. The script prints how many entries it copied, and you can run it
again: an entry that is already there is overwritten. Deno KV does not tell when an entry expires, so the copied ones stay until you set or delete them.

We ran the script on a local Deno KV database with 305 entries (strings, numbers, dates, counters, bytes); the address above is the one
Deno documents for its hosted databases.

## 4. Copy the Postgres database

On the database's page in Deno Deploy copy the connection string (`DATABASE_URL`) of the production database. Then on your computer:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` runs the `psql` of your computer against the Figala database through a tunnel; nothing has to be opened to the
internet. Compare the number of rows of your most important tables afterwards: `figala db query "select count(*) from users"`.

The copy is a snapshot: rows written to the old database after it do not come over. Copy once to test, and again right before the switch, into a
fresh database.

## 5. Turn Deno.cron into a cron service

`Deno.cron()` needs a running process. On the free plan the app sleeps when nobody visits it, so a schedule inside the app would not fire. Move the
body of the handler into its own file, and give it a service, as `cleanup` in the example. The schedule is UTC with the same five fields. `backoffSchedule` has no
equivalent: a failed run is not repeated until its next time, so retry inside the script if it matters. A run may take up to an hour.

The free plan has one cron job. More jobs either share a script, or need the Pro plan.

## 6. Check, then switch the domain

The app runs at `<project>.figala.app` first. When everything works there:

```bash
figala domains add www.example.com --migration
```

`--migration` prepares the certificate before the traffic moves ([moving a live domain](../domains.md#moving-a-live-domain-without-downtime)). At your DNS provider replace the
records of Deno Deploy with the ones Figala prints, and delete the old `_acme-challenge` record. Links to a `*.deno.net` address need the new one.

Keep the old app for a few days. To go back, point the record at the old address again.

## What is different

- **The Deno runtime itself.** The Deno team promised a year of monthly releases with bug fixes and security updates from October 2026; after
  that they stop developing it, and it stays open source. If you want to leave it later, a Hono app runs on Node with `@hono/node-server`, on
  the same service.
- **One region**, Nuremberg in Germany. The data is stored there; Deno KV keeps its primary copy in Northern Virginia.
- **A fixed price per project.** Pro is €12<!--ar--> a month for up to 3 services in 1 GB of memory, with the database in it
  ([pricing](https://figala.dev/pricing.md)).
- **The free plan** runs one web service, one cron job and a Postgres database without a card, also commercially; the app sleeps after 15
  minutes without requests.
- **Email** is part of the platform: [app email](../email.md) over SMTP.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Deno Deploy invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the repository of the app:

<!-- prompt -->

> Move this app from Deno Deploy to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/deno-deploy.md first. Write
> figala.toml, replace Deno KV and Deno.cron if the app uses them, deploy, and tell me before you copy data or change DNS.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [Deno is joining Cloudflare](https://deno.com/blog/cloudflare) (9 October 2026), and the notice in the [Deno Deploy documentation](https://docs.deno.com/deploy/)
- [Builds and app configuration](https://docs.deno.com/deploy/reference/builds/)
- [Environment variables and contexts](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), with the regions and the access from outside
- [Databases](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domains](https://docs.deno.com/deploy/reference/domains/)
