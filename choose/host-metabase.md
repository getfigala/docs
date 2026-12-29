---
description: Run your own Metabase on servers in the EU: what it needs, what it costs next to Metabase Cloud, PikaPods and Elestio, how it reads the database of your app without being able to change it, updates, and moving an old one.
updated: 2026-12-29
nav: Host Metabase
---

# Host Metabase on a European server

**Short answer.** The open source Metabase is free, with no limit on users. Your own copy needs a container with 2 GB of memory and
a PostgreSQL database for its own data. On Figala Business, 29 €<!--ar--> a month, your app, its database and Metabase fit in one
plan, and Metabase reads the app's database with a login that cannot write, without opening the database to the internet. Take
Metabase Cloud if nobody on your team will install updates: they matter here. PikaPods costs less if your database accepts
connections from the internet.

This page is written by Figala. The facts about Metabase come from its documentation and its security advisories, the prices from the
providers' own pages, read on 29 December 2026 and listed under [Sources](sources.md#host-metabase).

## What Metabase needs

| Need | Why |
|---|---|
| A container with 2 GB of memory | Metabase runs on Java. With a Java heap of 1 GB it used 1.6 GB in our measurement; in a container of 1 GB it did not start reliably |
| PostgreSQL 14 or later, for itself | it keeps the questions, the dashboards and the users. Without it Metabase uses a file inside the container; its documentation says not to use that in production |
| A fixed `MB_ENCRYPTION_SECRET_KEY` | it encrypts the passwords of the databases you connect. Without the key you have to type them again |
| A read-only login to the data you want to see | Metabase's documentation recommends a user of its own for it |
| An SMTP server | invitations, alerts and dashboards by email |

## What it costs

A month, net<!--de:; Figala's price includes {afa}, with the net amount beside it-->:

| Where | Price | What to know |
|---|---|---|
| **Figala** Business | 29 €<!--ar--> | three projects on one shared 4.5 GB: your app with its database, and Metabase with its own |
| **Figala** Pro and 1 GB more memory | 18 €<!--ar--> | Metabase alone |
| **Metabase Cloud** Starter | $100 | 5 users, then $6 for each more; Metabase installs the updates |
| **Metabase Cloud** Pro | $575 | 10 users, then $12 for each more; row and column permissions, single sign-on |
| **PikaPods** | from $4.60 | at the smallest size; updates included |
| **Elestio** | from $16 | a virtual machine of its own with 2 vCPU, 4 GB of memory and 60 GB of storage |

Metabase does not fit in Figala's free plan: an app has 512 MB of memory there. Metabase Cloud can run in Frankfurt; its free trial is 14 days.

With PikaPods, Elestio or Metabase Cloud, Metabase runs somewhere other than your app, so the app's database must accept connections from
outside.

## Deploy it on Figala

The template is at [figala.dev/templates/metabase](https://figala.dev/templates/metabase). With the CLI:

```bash
npm i -g figala
figala login
figala templates deploy metabase --project metabase
```

Or tell your agent:

<!-- prompt -->

> Create a project named metabase on Figala, deploy the Metabase template into it, and let it read the database of my project shop.

<!-- /prompt -->

This is what the template contains, without the email settings:

```toml
[services.metabase]
type = "image"
image = "docker.io/metabase/metabase:v0.66.3.5"
primary = true
port = 3000
health = "/api/health"
size = "2gb"

[services.metabase.env]
JAVA_OPTS = "-Xmx1g"
MB_JDBC_DATA_WAREHOUSE_MAX_CONNECTION_POOL_SIZE = "5"
MB_DB_TYPE = "postgres"
MB_DB_HOST = "${{db.PGHOST}}"
MB_DB_PORT = "${{db.PGPORT}}"
MB_DB_DBNAME = "${{db.PGDATABASE}}"
MB_DB_USER = "${{db.PGUSER}}"
MB_DB_PASS = "${{db.PGPASSWORD}}"
MB_ENCRYPTION_SECRET_KEY = { generate = "secret" }
MB_SESSION_SECRET_KEY = { generate = "secret" }
MB_SITE_URL = "${{metabase.PUBLIC_URL}}"

[databases.db]
engine = "postgres"
```

The keys are generated once and stay the same at every deployment. When we measured it on 29 December 2026, Metabase was live 192
seconds after the command, with its database and tables created. Open the address and make your admin account.

## Let it read the database of your app

If your app runs on Figala too, in the project `shop`:

```bash
figala db share --with metabase --project shop
```

About a minute later `metabase` has [a login of its own](../databases.md#share-with-another-project) to that database. It reads every table and cannot write.
Metabase asks for the login in a form: in the dashboard, open the database of `shop`, then **Connect**, **Share with another project** and
**Show the login**. In Metabase, choose **Add a database**, PostgreSQL, and fill in:

| Metabase asks for | Give it |
|---|---|
| Host, Port, Database name, Username, Password | the values under **Show the login** |
| Use a secure connection (SSL) | on, with the SSL mode `require` |

The host answers only inside the project `metabase`, so the database stays closed to the internet.

**Keep the connection pool at 5.** The login takes 5 connections, and Metabase opens up to 15 by default. With the default, 7 of 12
queries that we started at the same moment failed. With the pool at 5, as in the template, the other queries waited for a free
connection: all 12 finished within 5 seconds, on a table of 300,000 rows.

**A heavy question slows your app down,** because both use the same database. Give large tables a filter on the date, and keep dashboards
that refresh every minute few.

A database outside Figala works too, if it accepts connections from the internet. Figala has no fixed outgoing address to put on an allow list.

## Keep it private

Metabase shows your customers' data, so the template starts closed: only members of your Figala organization can open the address, after
they sign in. Members are unlimited on Pro and Business, and the role **Viewer** is enough to open it. Metabase asks for its own login
after that.

To let in people who are not members, or an AI client, open the address with `figala protection off --project metabase`. From then on the only
door is Metabase's own login, so install its updates soon.

## Updates

**Install them soon.** Between 28 May and 28 October 2026 Metabase published eight security advisories that it rates critical. On Figala you
install the update yourself:

```bash
# the live settings in a file; change the version in `image`, then deploy
figala config show --project metabase > figala.toml
figala deploy --project metabase
```

Our update from 0.65.6 to 0.66.3 took 114 seconds. The old version answered until the new one was ready, and nobody had to sign in again.

If the new version does something wrong, go back to the minute before the update. An older Metabase may refuse to start on a database that a newer one has
changed, so [restore the database](../databases.md#backups-and-restore) first, then put the old version back in `image` and deploy.

## Ask an AI assistant about your data

Metabase has its own MCP server on every plan, the free open source one included, and it is on by default. It needs an address that
the assistant can reach, so open the address first. For Claude Code:

```bash
claude mcp add --transport http metabase https://<your address>/api/metabase-mcp
```

The assistant signs in as you and sees what you see in Metabase. An admin can turn the server off under **Admin**, **AI**, **MCP**.

## Move an existing Metabase

From a server of your own, if Metabase already keeps its data in PostgreSQL:

1. If the old one has an `MB_ENCRYPTION_SECRET_KEY`, set the same on the new one. Start the command, paste the key, then press
   Enter and Ctrl+D; this way the key stays out of the history of your shell:

   ```bash
   figala env set MB_ENCRYPTION_SECRET_KEY --stdin --secret --project metabase
   ```

   If it has none, leave the new one as the template made it.
2. Stop the old Metabase, and copy its database. The new Metabase has already created tables, so the copy replaces them in one step; if
   something fails, nothing changes. In our tests, with a small Metabase, this took between one and four minutes:

   ```bash
   pg_dump --no-owner --no-acl -f metabase.sql "<the old connection string>"
   figala db shell --project metabase -- --single-transaction -v ON_ERROR_STOP=1 \
     -c "drop schema public cascade" -c "create schema public" -f metabase.sql
   ```

3. Only if the old one had no key: encrypt the copied data with the new key. Without this Metabase does not start.

   ```bash
   figala job run --project metabase -- /app/run_metabase.sh enable-encryption
   ```

4. `figala redeploy --project metabase`. At the start Metabase brings the tables of the older version up to date. Your questions, your
   dashboards and the databases you connected are there; everybody signs in once more, with the password they had.

If the old one keeps its data in the built-in H2 file (`metabase.db.mv.db`), move it to PostgreSQL first, with the same version of Metabase and
its `load-from-h2` command.

## When Figala is not the right place

- **Nobody will install updates.** Metabase Cloud and PikaPods do it for you.
- **You need row and column permissions, single sign-on or support from Metabase.** Those are in its paid plans.
- **Your questions run for minutes.** On Figala an answer has to start within 125 seconds; Metabase's own limit is 20 minutes. A summary table that a
  nightly job fills solves most of these.
- **No American company may be involved.** Every request passes through the network of Cloudflare, as on every app on Figala;
  [Trust](https://figala.dev/trust) lists the companies.

## Questions

### Does Metabase send data about me?

It sends anonymous usage data by default. Turn it off in the setup, or set `MB_ANON_TRACKING_ENABLED` to `false`.

### Can I use it for a client, or sell reports made with it?

The open source edition is under the AGPL. Read Metabase's licence page before you put its charts into a product of your own.

### Do I need Metabase for one question?

No. `figala db query --project shop "select count(*) from orders"` answers it, read only, and so does an agent with the MCP tool `query_database`.
