---
description: Zeabur alternatives after the shutdown on 31 December 2026: managed platforms and self-hosted panels compared by regions in Asia and Europe, templates, Docker Compose, databases, free plan and entry price.
updated: 2026-12-31
nav: Zeabur alternatives
---

# Zeabur alternatives after the shutdown

**Short answer.** Zeabur's shutdown date is 31 December 2026, 16:00 UTC. After it, the data on its shared clusters and rented servers is deleted. The closest replacement is its own free edition, Zeabur OSS, if you have a server and
want to keep the same workflow. If you do not want to run a server, take Railway for one-click templates, Docker Compose import and a region in
Singapore, Render for fixed prices, or Figala for a fixed price with the database and email in it and servers in Germany. With your own server, Coolify
and Dokploy bring hundreds of templates.

This page is written by Figala. The facts about the others come from their own pages, read on 31 December 2026 and listed
under [Sources](sources.md#zeabur-alternatives). "Not found" means that we found no statement, it does not mean "no".

## What still works at Zeabur

| Where your project ran | After 31 December 2026, 16:00 UTC |
|---|---|
| Shared clusters | deleted with the data; it cannot be recovered |
| A server rented from Zeabur | deleted |
| Your own server, connected to Zeabur | keeps running; the dashboard, automatic deployments, the registry and `*.zeabur.app` addresses stop; services may not start again after a restart |
| Zeabur's database backups | gone |
| A domain bought at Zeabur | no longer renewed; it lapses on its own expiry date. Ask contact@zeabur.com about a transfer |

If you have your repository and a database dump, you have what every platform on this page needs. Late refund requests go by email to
contact@zeabur.com. For accounts used until the end of December, Zeabur expects to pay by 10 January 2027.

## Platforms that run the servers for you

| Platform | Regions in Asia and in the EU | Templates | Docker Compose | Databases | Starts at |
|---|---|---|---|---|---|
| **Railway** | Singapore; Amsterdam | a marketplace | drop the file on the canvas; not every option | Postgres, MySQL, Redis, MongoDB | $0 with $5 of usage, then $5 or $20 |
| **Render** | Singapore; Frankfurt | a button and Blueprint files | not found | Postgres, Redis-compatible | free, then $7 for an app |
| **Northflank** | four in Asia, one of them Delhi; Europe West, Frankfurt, Netherlands | stack templates | not found | Postgres, MySQL, MongoDB, Redis | free sandbox with a card, then usage |
| **Sevalla** | Singapore, Tokyo, Seoul, Mumbai, Hyderabad; Frankfurt, Amsterdam, Madrid, Stockholm | yes | not found | Postgres, MySQL, MariaDB, Redis, Valkey | $5 for 0.3 GB, $10 for 1 GB |
| **DigitalOcean** App Platform | Singapore, Bangalore; Amsterdam, Frankfurt | a button | not found | Postgres, MySQL, MongoDB, Valkey | $5 for an app |
| **Fly.io** | Singapore, Tokyo; Frankfurt | not found | on machines with several containers | Postgres; Redis from Upstash | about $2.50 for 256 MB in Frankfurt |
| **Koyeb** | Singapore, Tokyo; Frankfurt, Paris | one-click apps | not found | Postgres | $29 and usage; no free plan for new customers |
| **Figala** | none in Asia; Nuremberg | 39 | a converter writes the configuration | Postgres, MariaDB, Valkey | free, then 12 €<!--ar--> a project |

## Panels for your own server

You pay the server and look after it: updates, backups and the day the disk is full.

| Panel | Templates | Docker Compose | Price |
|---|---|---|---|
| **Zeabur OSS** | the Zeabur workflow | not checked | free |
| **Coolify** | more than 300 | yes | free on your server; the hosted panel is $5 for two servers |
| **Dokploy** | more than 700 | yes | free on your server; with a server from $19.99 |

## Which one for what

- **Most visitors in East or South-East Asia:** Railway, Render, Sevalla, Northflank or Fly.io have a region there. From Asia to Nuremberg every request
  travels halfway around the world, so Figala is the wrong choice for a site that has to feel fast there. Its interface is English, and it takes [cards](../payment.md), UnionPay among them, without Alipay or WeChat Pay.
- **Visitors in Europe, or everywhere:** all of the above, and Figala.
- **n8n and other ready-made tools:** Coolify lists more than 300 templates, Dokploy more than 700, and Railway has a marketplace. Figala has [n8n with Postgres](host-n8n-with-postgres.md) and 38 more.
  A tool with schedules must not sleep, so a free plan does not fit it.
- **MySQL or MongoDB:** Railway, DigitalOcean or Northflank; Sevalla for MySQL. Figala has MariaDB, which takes most MySQL dumps, and no MongoDB.
- **An AI agent that deploys for you:** Railway, Render, Fly.io, DigitalOcean, Northflank, Koyeb, Sevalla and Figala have an official
  [MCP server](hosting-with-mcp-server.md).
- **No account yet:** on Figala the first deployment works [without one](deploy-without-an-account.md).

## Moving a project

1. **Variables.** Zeabur's references such as `${PASSWORD}` were not filled in when you copied the raw text. Write the real values.
2. **`zbpack.json`.** The build and start commands in it are what the new platform asks for.
3. **Database.** Load the dump before the first visitor comes, then compare the number of rows.
4. **Domain.** Point it to the new address last, when the new app answers.

[Migrate from Zeabur](../migrate/zeabur.md) has the commands for each step on Figala. The dump and the order of the steps are the same everywhere.

## Questions

### Can I still get my data out of Zeabur?

From a shared cluster or a rented server only until 31 December 2026, 16:00 UTC. Zeabur says that the data cannot be recovered after that. A server of your
own still has its volumes.

### Is there a free alternative to Zeabur?

Railway, Render and Figala have a free plan without a card. [Free hosting for a full-stack app with a database](free-full-stack-hosting.md) shows what
sleeps and which free database is deleted after 30 days.

### Does Zeabur recommend another platform?

It points to Zeabur OSS first. Its guide also names a managed platform such as Railway, or your own server with Coolify, k3s or Docker Compose.

## Keep reading

- [Migrate from Zeabur, step by step](../migrate/zeabur.md)
- [Hosting prices, read again every month](hosting-prices.md)
