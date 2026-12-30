---
description: Heroku in 2027: what the company says today, the dates that can stop a deploy or a database, whether to stay or leave, which platform takes a Procfile, and the order of a move.
updated: 2026-12-30
nav: Leaving Heroku in 2027
---

# Leaving Heroku in 2027: the dates, and where to go

**Short answer.** Heroku has announced no shutdown, and says that nothing changes for customers who pay by card. What ends in 2027 are
versions: Valkey 7 on 19 February, Postgres 15 on 28 February, and from 1 May no new deploys on the Heroku-22 stack. If your app is on
one of them, you have work even if you stay. If you leave, Scalingo and Dokku read the `Procfile` as it is; on Render, Railway, Fly.io,
DigitalOcean and Figala its lines become settings or a short configuration file.

This page is written by Figala, one of the platforms you can move to. What it says about the others was read on their own pages on
28 December 2026 ([sources](sources.md#leaving-heroku-in-2027)). <!--netto-->Prices are net, a month.<!--/netto--><!--de: Prices are a month. The other providers' prices are net; Figala's includes {afa}, with the net amount beside it.-->

## What Heroku says today

- **6 February 2026.** Heroku announced a move to a "sustaining engineering model", with an emphasis on "maintaining quality and
  operational excellence rather than introducing new features". Most articles about Heroku still quote this version.
- **4 December 2026.** Heroku rewrote the same post. The phrase is gone. It now says: "We will continue to maintain, update and improve
  Heroku for existing and new customers", and lists what it shipped since February, among them a new Postgres offering and Cloud Native
  Buildpacks.
- **Paying by card:** "no changes to pricing, billing, service, or day-to-day usage". New customers can still sign up.
- **Enterprise:** existing contracts are honored and can be renewed. New ones are "only available in limited cases".
- **An end date:** we found none. We also found no sentence that promises there will not be one.

## The dates in 2027

| Date | What happens | How to see if it is yours |
|---|---|---|
| 19 January | forced upgrades of Valkey 7 start | `heroku redis:info -a <app>` |
| 28 January | forced upgrades of Postgres 15 start | `heroku pg:info -a <app>` |
| 1 February | on Heroku-22 the first build in every 7 days fails on purpose; the second try works | `heroku stack -a <app>` |
| **19 February** | Valkey 7 ends: Heroku starts to restrict access and to delete the instances | |
| **28 February** | Postgres 15 ends: Heroku starts to restrict access and to delete the databases | |
| 1 April | on Heroku-22 the first build in every 24 hours fails on purpose | |
| **1 May** | no new deploys on Heroku-22; running apps keep running, without security updates | |
| third quarter | Postgres 16 ends; Heroku gives no day yet | `heroku pg:info -a <app>` |

### All your apps in one list

With two apps you can look. With thirty you want a list. This script prints the stack, the Postgres version and the Key-Value Store
version of every app you can see. It only reads, and it needs `jq` and a signed-in Heroku CLI.

```bash
#!/usr/bin/env bash
# heroku-2027.sh: stack, Postgres and Key-Value Store version of every app. Reads only.
versions() { # $1 = label in the output, the rest = the command
  local label=$1 out; shift
  out=$("$@" 2>/dev/null </dev/null) || { echo "could not read"; return; }
  out=$(sed -n "s/^$label: *//p" <<<"$out" | paste -sd, -)
  echo "${out:--}"
}

printf '%-32s %-12s %-16s %s\n' APP STACK POSTGRES KEY-VALUE
heroku apps --all --json | jq -r '.[] | [.name, .stack.name] | @tsv' |
while IFS=$'\t' read -r app stack; do
  pg=$(versions 'PG Version' heroku pg:info -a "$app")
  kv=$(versions 'Version' heroku redis:info -a "$app")
  printf '%-32s %-12s %-16s %s\n' "$app" "$stack" "$pg" "$kv"
done
```

Run it with `bash heroku-2027.sh`. The output looks like this:

```text
APP                              STACK        POSTGRES         KEY-VALUE
queue-worker                     heroku-22    -                7.2.8,9.1.0
shop-production                  heroku-22    15.13            7.2.8
shop-staging                     heroku-24    17.6,15.13       -
team-locked                      heroku-24    could not read   could not read
```

- **Work to do:** `heroku-22`, a Postgres that starts with `15`, a Key-Value Store that starts with `7`.
- **Two versions in one cell** are two databases on the same app. A forgotten second one is easy to miss.
- **`could not read`** means that the command failed, for example because you have no access to that app.
- **`cnb`** as the stack means Cloud Native Buildpacks: the base image comes from the builder in `project.toml`, so look there.
- **Databases on the Advanced tier** are not in the list: `heroku data:pg:info -a <app>` shows them.

We ran it with Heroku CLI 11.15.0 against a test copy of the API with five invented apps. We have not run it on a live account.

### If you upgrade and stay

Each of them can be solved on Heroku: a newer stack, a newer Postgres, a newer Valkey. Heroku counts about 10 minutes of downtime for
the usual Postgres upgrade. If you plan to leave within a few months anyway, move the database once, to the new platform.

## Stay or leave

**Stay** if the app works, you pay by card, and the bill is fine. Upgrade what is in the table and look again in half a year. The
reason to leave has to be yours, not a headline.

**Leave** if one of these is true:

- You need restore to a point in time. On Heroku it starts with the Standard plans, from $50 a month for the database alone.
- You pay for several small apps, each with its own dynos and add-ons.
- You need a new Enterprise contract.
- You want the company behind the platform to be European. Heroku has a region in Europe; the company is Salesforce, in the United States.

## Where the same app runs

"The same app" is a web process, a worker, a release command, a nightly job and a Postgres.

| Platform | The `Procfile` | The `release:` line | Restore to a point in time | Choose it for |
|---|---|---|---|---|
| **Scalingo** | read as it is, and most Heroku buildpacks work | not executed; becomes a `postdeploy` hook | 7 days, in every paid Postgres plan | the shortest way; a French company |
| **Dokku** | read as it is, built with Heroku's buildpacks | executed | no, scheduled dumps | your own server, many small apps for one price |
| **Render** | you copy the commands into the settings | pre-deploy command | 3 days, 7 days on Pro | a managed Postgres with restore from $6 |
| **Railway** | one process is read; the others are services you add | pre-deploy command | optional, billed as storage | paying for use, not for size |
| **Fly.io** | becomes processes in `fly.toml` | `release_command` | 10 days, from the $38 plan | many regions |
| **DigitalOcean App Platform** | becomes an app spec | a `PRE_DEPLOY` job | 7 days, from $15 | a company with machines and networks next to the app |
| **Figala** | becomes [`figala.toml`](../migrate/heroku.md#1-turn-the-procfile-into-figalatoml), by hand or by your agent | `predeploy` | 14 days, in Pro | one fixed price with database, email and domain; EU servers |

What the whole app costs on each, item by item: [What it costs to host a small SaaS](small-saas-hosting-cost.md); the single prices,
read again every month: [Hosting prices](hosting-prices.md). In the first one Heroku is about
$64 with a database that has point-in-time restore and about $23 with daily backups; Figala Pro is 12 €<!--ar-->.

## The order of a move

1. **Write down what you have.** `heroku ps`, `heroku addons`, `heroku config -s`. The jobs of Heroku Scheduler are only in its own
   dashboard, so copy them by hand.
2. **Start the app on the new platform** with an empty database, on the address the platform gives. Everything that breaks, breaks
   here, while your users are still on Heroku.
3. **Try the database copy once.** `heroku pg:backups` is meant for databases up to 20 GB, and its download link works for 60 minutes.
   Above that use `pg_dump`. Measure the time: it is the length of your maintenance window.
4. **Lower the TTL of the DNS record** the day before.
5. **Stop the writes, then copy.** `heroku maintenance:on` stops web requests only: workers and Scheduler jobs still run and write.
   Scale the workers to zero (`heroku ps:scale worker=0`) and remove the jobs first.
6. **Compare the row counts, then switch the DNS record.** The old target ends in `herokudns.com`.
7. **Keep Heroku for a few days, then delete it in this order:** download a last backup, remove the add-ons, delete the app. Heroku
   deletes the backups of a removed database after "a short grace period". Dynos are billed in maintenance mode too.

## What usually breaks

| On Heroku | On the new platform |
|---|---|
| Code that turns off the certificate check, because Heroku's documentation asks for it: `rejectUnauthorized: false` for Postgres in Node.js, `VERIFY_NONE` for Key-Value Store | remove it, unless the new platform's documentation asks for the same |
| Files written next to the app disappear at every restart | they still do on most platforms; uploads belong in file storage or on a volume |
| `HEROKU_APP_NAME`, `HEROKU_BUILD_COMMIT`, `DYNO` | not set; give the app its own variables |
| Scheduler: every 10 minutes, hourly or daily, in UTC; a run can be missed | a cron expression; check the time zone |
| System packages from an extra buildpack (`apt`, `ffmpeg`, Chrome) | a `Dockerfile`, or the platform's own setting for packages |
| Email through an add-on | the add-on's account can stay with its key, or use the platform's own email |
| Review apps from `app.json` | previews, with another configuration file |
| A connection limit you never reached | look at the limit of the new, often smaller database, and set the size of the pool |

## When Figala is the wrong choice

- **You need more than one region**, or a region outside Europe. Figala has one, Nuremberg in Germany.
- **Your database is large.** Pro has 5 GB. Business shares 30 GB of disk between three projects.
- **The database may never stop.** Figala's Postgres has no standby machine; if a server is lost, we restore the database on another one.
- **You need certificates such as ISO 27001 or SOC 2.** Figala has none today.
- **You want nothing to change.** Scalingo is closer to Heroku than we are.

If it fits: [Migrate from Heroku](../migrate/heroku.md) has every step with its command. For the first 20 organizations
[we do the move](../migrate.md#we-move-it-for-you), free.

## Questions

### Is Heroku shutting down?

No date has been announced, and Heroku's post of 4 December 2026 says that it will maintain, update and improve the product. What
ends in the first half of 2027 are versions: Valkey 7, Postgres 15 and the Heroku-22 stack.

### What did "sustaining engineering" mean?

Heroku's own words in February were stability, security, reliability and support instead of new features. In December it took the
phrase out of the post and listed new features. Read both, and count what is shipped.

### Will my app stop on 30 April 2027?

No. An app on Heroku-22 keeps running. You cannot deploy a change to it until you move it to a newer stack, and it gets no more
security updates.

### Can I move without downtime?

The app and the domain, yes. With the database there is a pause, from the last write on Heroku to the first on the new platform: it is
as long as the copy you timed in step 3, plus the check. Without a pause you need replication between the two databases, which is a
project of its own.

### Can I keep `git push`?

On Scalingo and Dokku, to the platform itself, as on Heroku. On the others, Figala among them, you connect the GitHub repository, and
a push to it deploys.
