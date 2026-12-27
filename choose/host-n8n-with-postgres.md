---
description: Run your own n8n with PostgreSQL, HTTPS, webhooks, email and backups: what it needs, what it costs on several platforms, and the configuration that deploys it on Figala.
updated: 2026-12-26
nav: Host n8n with Postgres
---

# Host n8n with PostgreSQL

**Short answer.** A self-hosted n8n needs one container that never sleeps, about 1 GB of memory, a PostgreSQL database, a public
HTTPS address for the webhooks, and a fixed encryption key. On Figala the n8n template sets all of this up in about two minutes on
Pro, 12 €<!--ar--> a month, and Postgres can go back to any minute of the last 14 days. A server of your own or a platform that runs any
container is cheaper if you look after the backups. n8n Cloud is the choice if you do not want to update n8n yourself.

This page is written by Figala. The facts about n8n come from its documentation, the prices from the providers' own pages,
read on 23 December 2026 and listed under [Sources](sources.md#host-n8n-with-postgres).

## Why PostgreSQL

n8n uses SQLite by default: one file next to the program. It supports PostgreSQL 16, 17 and 18 as well. With PostgreSQL

- the workflows, the credentials and the history of the runs are in a database with real backups,
- the container can be replaced or updated without losing them,
- you can go over to queue mode with several workers later.

## What n8n needs

| Need | Why |
|---|---|
| A container that is always on | a workflow with a schedule or a webhook does not start on a sleeping app |
| About 1 GB of memory | the editor and the runs share one process |
| PostgreSQL | see above |
| A fixed `N8N_ENCRYPTION_KEY` | n8n encrypts the saved credentials with it; with a new key they cannot be read |
| The public address in `N8N_WEBHOOK_URL` | otherwise n8n shows webhook addresses that nobody can reach |
| SMTP | invitations and password resets |
| A small volume for `/home/node/.n8n` | settings and files written by workflows |

## What it costs

A month, net, for one n8n and its PostgreSQL<!--de:; Figala's price includes {afa}, with the net amount beside it-->:

| Where | Price | Who updates and backs up |
|---|---|---|
| **Figala** Pro | 12 €<!--ar--> | Figala runs Postgres and its backups; you change the n8n version |
| **Hostim.dev** | about 3.50 € | daily database backups, 7 days; you change the n8n version |
| **Sliplane** Starter server | 9 € | your own Postgres container on the same server, without managed backups; with managed Postgres 28 € |
| **Pethost** Starter | 9.99 € | nightly snapshots; the machine has room for more apps |
| **n8n Cloud** Starter | 20 €, billed yearly | n8n does everything; 2,500 runs a month |

Self-hosted n8n has no limit on the number of runs. On Figala it uses the whole memory of Pro, so plan it as a project of its own.

## Deploy it on Figala

The template is at [figala.dev/templates](https://figala.dev/templates). With the CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Or tell your agent:

<!-- prompt -->

> Deploy the n8n template on Figala with a Postgres database, and give me the address.

<!-- /prompt -->

It needs a paid plan, because it never sleeps and has a volume; the command gives you the checkout link. This is what
the template contains, if you prefer to keep it in your own repository:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.50.20"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

The encryption key is generated once and stays the same at every deployment. When we measured the template, n8n answered on its
health address 130 seconds after the start, with the tables created.

**The first visitor becomes the owner of n8n.** So the address stays closed to everybody but you until you have created the
owner account and opened it.

## Move an existing n8n

1. Set the old encryption key on the new n8n: `figala env set N8N_ENCRYPTION_KEY`, with the value from the old `.env` or from the
   `config` file in its `.n8n` folder. Without it the saved credentials cannot be read.
2. If the old one uses PostgreSQL, copy the database as [Migrate from another platform](../migrate.md) describes; the
   workflows, the users and the credentials come with it.
3. If it uses SQLite, download the workflows in the old editor, import them in the new one, and enter the credentials again.
4. Open every workflow that starts with a webhook, and change the address at the service that calls it.

If you have a Compose file, [the converter](../docker-compose.md) writes the configuration from it.

## When Figala is not the right place

- **You need queue mode with several workers.** That is a main n8n, workers and Valkey, more than Pro's memory: count with
  Business, 29 €<!--ar-->.
- **You offer n8n to your customers.** The licence of n8n allows your own internal use, on any host.
- **Your workflows use hours of processor time every day.** A server of your own is cheaper.

## Questions

### Can n8n run on a free plan?

Not usefully. On Figala's free plan the app sleeps after 15 minutes without a visitor, and a schedule inside n8n does not wake
it.

### How do I update n8n?

Change the version in `image` and deploy. n8n stops for a moment, because two copies cannot use the same volume. Before a big
step read n8n's notes on breaking changes; if something goes wrong, restore the database to the minute before the update and
go back to the previous version.

### Can n8n reach my database at another provider?

Yes, outgoing connections are open, except on the SMTP ports 25, 465 and 587.
