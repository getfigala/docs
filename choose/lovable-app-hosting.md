---
description: Host an app made with Lovable yourself: what Lovable lets you take with you, what changes with the older React and Vite apps and the newer TanStack Start apps, and what happens to Supabase.
updated: 2026-12-26
nav: Host a Lovable app
---

# Host an app made with Lovable yourself

**Short answer.** The code and the data of a Lovable app are yours, and Lovable documents how to run them elsewhere. Sync the project
to GitHub first. An older React and Vite app is a folder of static files, any static host serves it; a newer TanStack Start app
needs a host that runs Node. The question that takes the work is the backend: keep Supabase, or move the tables to a plain Postgres
and put a small server in front. An agent can do either from one sentence.

This page is written by Figala. The facts about Lovable come from its documentation, read on 23 December 2026 and listed
under [Sources](sources.md#host-a-lovable-app).

## Which kind of app you have

| | Older apps | Newer apps |
|---|---|---|
| Framework | React with Vite | TanStack Start |
| The build gives | static files in `dist/` | a server and static files |
| It can run on | any static host or CDN | a host that runs a Node server or a container |
| How to tell | `package.json` has `vite` and no `@tanstack/react-start` | `package.json` has `@tanstack/react-start` |

## Two ways to move

**Only the app.** Supabase, or Lovable's built-in backend, stays where it is. You move the hosting, the domain and the deployments.
It is quick: the build needs the same `VITE_` variables as before.

**The app and the data.** The tables go to a Postgres that you control, and the app reads them through its own server. It is more work,
because in many Lovable apps the browser talks to Supabase directly. The parts to replace are:

| In the Lovable app | Without Supabase |
|---|---|
| `supabase.from("todos").select()` in the browser | a route of your server that runs the query |
| Row-level security as the only protection | a check of the signed-in user in that route |
| Supabase Auth | a login library in your app, for example Better Auth |
| Supabase Storage | file storage with an S3 client |
| Edge functions | routes of the server |
| `supabase/migrations` | the same SQL, without the `auth.` and `storage.` parts |

If your app uses Auth, Storage, Realtime and edge functions together, staying with Supabase is less work, and it is a good
product. Move the data if the tables are what you need, or if everything has to be with one provider in the EU.

## What it costs

| | Price a month |
|---|---|
| **Figala** Free | 0 €: the app and a Postgres with daily backups at `<name>.figala.app`; it sleeps when nobody visits it |
| **Figala** Pro | 12 €<!--ar-->: your own domain, always awake, Postgres with restore to any minute of 14 days, email from the app |
| **A static host** for an older app | often free; the backend is separate |

## Let an agent move it

Clone the repository that Lovable syncs to, open it in Claude Code, Cursor or Codex, and give it one of these:

<!-- prompt -->

> Read https://figala.dev/agents.md and put this app online on Figala. Keep Supabase as it is.

<!-- /prompt -->

<!-- prompt -->

> Read https://figala.dev/agents.md and put this app online on Figala. Move the tables from Supabase to a Figala Postgres
> database, and tell me what else used Supabase.

<!-- /prompt -->

We measured the second one four times with Claude Code, on a small to-do app (React, Vite, one table in `supabase/migrations`).
Every run ended with the app online and the table in the Figala Postgres. It took between 8 and 14 minutes, and the only step for a
person was the sign-in link. The agent wrote a small Node server for the files and the queries, and rewrote the migration.
An app with sign-in and file uploads takes longer, and you have to test it.

## By hand

1. In Lovable, connect the project to GitHub and clone the repository.
2. Run it on your computer: `npm ci`, `npm run build`. If this fails, it fails on every host.
3. Deploy the folder: `npx figala@latest deploy`. We tried both kinds on 23 December 2026 without any configuration: the Vite app was
   built and served as a static site, the new TanStack Start app ran on its own Node server.
4. Set the variables that the build needs, `figala env set VITE_SUPABASE_URL=…`, and deploy again: a `VITE_` variable is
   written into the files at build time.
5. To bring the data, copy the Postgres database as [Migrate from another platform](../migrate.md) describes.
6. In Supabase, add the new address to the allowed redirect addresses, otherwise the sign-in goes back to the old one.
7. When everything works, move [the domain](../domains.md).

## Can I still edit it in Lovable?

Yes, if you moved only the app: Lovable keeps syncing to GitHub, and Figala deploys every push of the connected repository.
If you replaced Supabase, continue with a coding agent. Lovable would write new code for its own backend.

## Questions

### Is the `VITE_SUPABASE_ANON_KEY` a secret?

No, it is meant to be in the browser. What protects the data is row-level security on every table. The `service_role` key is
a secret and must never be in a `VITE_` variable.

### Does it work for Bolt and v0 too?

The same steps work for a project with a `package.json`. The migration report of Figala looks for the Supabase client in Lovable
and Bolt projects and for Vercel's own packages in others.

### Do my users have to sign up again?

If you keep Supabase Auth, no. If you replace it, plan the change: password hashes can be moved only if the new library accepts the
same format.
