---
description: Move a val from Val Town to Figala before 10 January 2027: get the code, serve the HTTP handler with Deno or Node, replace std/sqlite, std/blob and std/email, turn cron vals into cron services.
updated: 2026-12-24
nav: From Val Town
---

# Migrate from Val Town

Val Town stops running vals on 10 January 2027; the code has been read-only since 10 December 2026
([announcement](https://blog.val.town/winding-down), 10 November 2026). A val moves to Figala as a small Deno or Node
app. The handler stays as it is; only the line that serves it is new.

## 1. Get the code

Clone each val with Val Town's `vt` CLI (`deno install -grAf jsr:@valtown/vt`, then `vt clone <val>`),
or use its GitHub sync. Imports from `https://esm.town/v/…` load from Val Town and stop working with it: copy those files
into the project.

## 2. Serve the HTTP handler

A val's HTTP file exports a function from `Request` to `Response` (a Hono app exports
`app.fetch`). Add `main.ts` next to it, and a `deno.json` with a start task:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

`npm:` and `jsr:` imports work as on Val Town. Deploy the folder with `figala deploy` (or the dashboard's upload); the
build recognises the `deno.json`. Val Town itself recommends Node for the long run: the Deno team maintains the runtime until October 2027 and then
stops its own development, while Deno stays open source ([announcement](https://deno.com/blog/cloudflare)). The same handler runs on Node with
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Replace Val Town's standard library

| On Val Town | On Figala |
|---|---|
| `std/sqlite` (libSQL) | a [Postgres database](../databases.md), with the schema rewritten for Postgres (a SQLite dump does not load into Postgres as it is); or the `@libsql/client` package with a SQLite file on a [volume](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [file storage](../storage.md) with any S3 client |
| `std/email` (sending) | [app email](../email.md) over SMTP; receiving email at an address (`@valtown.email`) has no equivalent on Figala |
| Cron vals | a `cron` service in [`figala.toml`](../figala-toml.md): the schedule is UTC, as on Val Town; call the handler from the command and keep `lastRunAt` yourself if the val used it |
| Environment variables | [variables](../variables.md) (`figala env set KEY=value`); `Deno.env.get` reads them |

## 4. Move the address

A `*.val.run` address cannot be pointed elsewhere any more (Val Town's redirects could be set until
10 December 2026). Webhooks and links that use it need the new address; a custom domain moves as
[Custom domains](../domains.md) describes. On the free plan the app sleeps after 15 minutes without requests and wakes on
the next one.

## Let us move it, and two months of credit

For the first 20 organizations we do the move ourselves, free: one app with its database and domain
([how to ask for it](../migrate.md#we-move-it-for-you)). With your last Val Town invoice you also get two months of Figala fees as credit, once per
organization: [how to send it](../migrate.md#migration-credit).

## With an AI agent

Paste this to Claude Code, Codex, Cursor or another agent, in the folder of the cloned val:

<!-- prompt -->

> Move this val from Val Town to Figala. Read https://figala.dev/agents.md and https://figala.dev/docs/migrate/val-town.md first. Keep the
> handler, add the file that serves it and figala.toml, deploy, and tell me which addresses have to change.

<!-- /prompt -->

## Sources

Read on 24 December 2026:

- [Val Town is winding down](https://blog.val.town/winding-down) (10 November 2026), with the dates
- [SQLite in Val Town's standard library](https://docs.val.town/reference/std/sqlite/usage)
- [Deno is joining Cloudflare](https://deno.com/blog/cloudflare) (9 October 2026), for the runtime's future
