---
description: Run your own Umami web analytics on servers in the EU: what it needs, what it costs next to Umami Cloud and PikaPods, the configuration that deploys it on Figala, and what the free plan does with it.
updated: 2026-12-26
nav: Host Umami
---

# Host Umami on a European server

**Short answer.** Umami is web analytics without cookies, under the MIT licence. Your own copy needs one container with about
512 MB of memory and a PostgreSQL database. On Figala the template starts both on servers in Germany in about two minutes. The
free plan is enough to try it and for a site with few visitors; for a site you rely on, take Pro, 12 €<!--ar--> a month, where Umami
never sleeps and has its own domain. Umami Cloud is the choice if you do not want to update Umami yourself, and PikaPods is
cheaper if you look after the backups.

This page is written by Figala. The facts about Umami come from its documentation and its source code, the prices from the
providers' own pages, read on 24 December 2026 and listed under [Sources](sources.md#host-umami).

## What Umami needs

| Need | Why |
|---|---|
| A container with about 512 MB of memory | the tracker script, the collecting address and the dashboard are one program |
| PostgreSQL 12.14 or later | Umami 3 supports only PostgreSQL |
| A fixed `APP_SECRET` | it signs the logins, and the anonymous session numbers are made with it; Umami does not start without it |
| `TWO_FACTOR_ENCRYPTION_KEY` | only for sign-in with a second factor |
| A public HTTPS address | every page of your site loads the script from it and sends the visits to it |

It needs no volume and no email service.

## What it costs

A month, net, for one Umami and its database<!--de:; Figala's price includes {afa}, with the net amount beside it-->:

| Where | Price | What to know |
|---|---|---|
| **Figala** Free | 0 € | sleeps without visitors ([what that means](#what-the-free-plan-does-with-it)); 500 MB database, a daily backup kept 3 days |
| **Figala** Pro | 12 €<!--ar--> | never sleeps, your own domain; Postgres goes back to any second of the last 14 days |
| **Umami Cloud** Hobby | $0 | 1 website, 100,000 events a month, data kept 6 months |
| **Umami Cloud** Pro | $20 | 20 websites, 1 million events a month, data kept 2 years |
| **PikaPods** | from $2.75 | updates included; nightly backups go to an S3 storage that you bring |
| **Sliplane** Starter server | 9 € | your own Postgres container on the same server, without managed backups |

Umami Cloud and PikaPods both offer an EU and a US region. Umami of your own has no limit on the number of websites or on how long
it keeps the data; the size of the database is the limit.

## Deploy it on Figala

The template is at [figala.dev/templates/umami](https://figala.dev/templates/umami). With the CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Or tell your agent:

<!-- prompt -->

> Deploy the Umami template on Figala with a Postgres database, and give me the address.

<!-- /prompt -->

This is what the template contains, if you prefer to keep it in your own repository:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

The two secrets are generated once and stay the same at every deployment. When we measured the template, Umami was live after
98 seconds, with the tables created.

Then:

1. Open the address. **Until you open it to everybody, only your Figala organization can see it:** a new Umami has the
   well-known login `admin` / `umami`, and it asks for a new password at the first sign-in.
2. Make the address public on the page of the project, or with `figala protection off`. The visitors of your site can load the
   script only after this.
3. In Umami, add your website, and copy its tracking code into the `<head>` of your pages:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` matters: your page never waits for the statistics.

## What the free plan does with it

On the free plan an app falls asleep after 15 minutes without a visitor, and its database with it. For analytics this means:

- **The first visit after a quiet period wakes Umami.** The request for the script waits until Umami answers, for up to 60 seconds.
  Your page does not wait for it, but a visitor who leaves before that is not counted.
- **Search engines and bots do not wake it.** Umami does not count them either.
- **A site that always has visitors keeps Umami awake.** All free apps of one account share 750 awake hours a month, a little
  more than one app needs for a whole month.
- **After 7 days without any visitor the project is paused.** You start it again on the panel; the data stays.
- 10 GB of traffic a month.

If a missing visit is a problem, use Pro.

## Privacy

Umami sets no cookies in the browser. On Figala it runs in Nuremberg, Germany, and the daily backups are in EU file storage.
Every request passes through the network of Cloudflare, an American company, as every app on Figala does;
[Trust](https://figala.dev/trust) lists the companies involved. Umami's own documentation says that whether you comply with the
GDPR depends on how you configure and use it, and that the need for a cookie notice depends on the rest of your site.

Umami reads the visitor's address and country from the headers that Cloudflare adds, so there is nothing to set up for the
country statistics.

## Move an existing Umami

From a server of your own, if it runs Umami 2 or 3 on PostgreSQL:

1. Set the old secret on the new Umami, `figala env set APP_SECRET`, so the sign-ins stay valid and
   visitors already seen are not counted as new ones. If the old one never had an `APP_SECRET`, its value is the old `DATABASE_URL`.
2. Copy the database. `--clean --if-exists` replaces the empty tables that the new Umami has created:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Restart Umami with `figala restart`. At the start it brings the tables of an older version up to date.
4. Change the address of the script on your site. With your own domain on Pro, you can keep the old address and only move the
   DNS record.

Umami 1 and MySQL need a step before this; Umami's documentation describes both. From Umami Cloud you can download every website
as CSV files, but Umami's documentation describes an import only into Umami Cloud, so on your own Umami the count starts again.

## When Figala is not the right place

- **You want somebody else to update Umami.** Umami Cloud and PikaPods do it for you. On Figala you change the version yourself.
- **You look for the lowest price and have your own backup storage.** PikaPods is cheaper.
- **No American company may be involved.** On Figala the traffic goes through Cloudflare.

## Questions

### Why do some visitors not appear?

Ad blockers block `script.js` and `/api/send` on many addresses. Umami can use other names: set `TRACKER_SCRIPT_NAME` and
`COLLECT_API_ENDPOINT`, deploy, and change the tracking code. An address under your own domain also helps.

### How do I update Umami?

Change the version in `image` and deploy. Umami updates its tables at the start. Read the notes of the new version first; if
something goes wrong, restore the database to the minute before the update and go back to the previous version.

### Can an AI assistant read my statistics?

Umami has an official, read-only MCP server for clients such as Claude, ChatGPT and Cursor.

### Does the database grow without an end?

Yes, Umami keeps everything until you delete it. `figala db shell` opens the database if you want to delete old events.
