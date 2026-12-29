---
description: Seventeen hosting platforms with an official MCP server, compared by what an agent can do with it: deploy a local folder, read logs, roll back, create Postgres and restore it to a point in time.
updated: 2026-12-29
nav: Hosting with an MCP server
---

# App hosting with an MCP server that deploys, reads logs and rolls back

**Short answer.** Nearly every app platform now has an official MCP server, so an agent such as Claude Code, Cursor or
Codex can deploy on most of them. They differ in what happens when something goes wrong. For going back to an earlier
version we found a documented tool at Vercel, Pethost and Figala. For restoring a Postgres database to a point in time we
found one at Railway, Fly.io, Sliplane and Figala. If your project is a folder without a Git repository, look at Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev or Figala.

This page is written by Figala. The facts about the others come from their own documentation, repositories and published
packages, read on 23 December 2026 and listed under [Sources](sources.md#hosting-with-an-mcp-server).

## The comparison

**Yes** means a tool or a statement of the provider exists for it. **Partly** means it works with a restriction, explained
below the tables. **Not documented** means we found no statement either way: it may still work.

### Deploy, logs and going back

| Platform | Deploys a local folder | Runtime and build logs | Goes back to an earlier version |
|---|---|---|---|
| **Figala** | yes, the local server | both | yes, `rollback` |
| **Vercel** | partly: file contents, up to 300 files and 4 MiB | both | yes, `request_rollback` |
| **Netlify** | yes | request logs | not documented |
| **Render** | not documented | both | not documented |
| **Railway** | yes, the local server | both | not documented |
| **Fly.io** | not documented | both | partly: deploy an earlier commit or image |
| **Heroku** | yes, the local server | runtime | not documented |
| **Cloudflare** | not documented | both | yes for Pages, through a general tool |
| **DigitalOcean** | not documented | both | not documented |
| **Northflank** | not documented | yes, `diagnose` | not documented |
| **Koyeb** | yes | both | not documented |
| **Zeabur** | not documented | both | not documented |
| **Sliplane** | not documented | runtime | partly: deploy an earlier image tag |
| **Clever Cloud** | no | runtime | partly: deploy an earlier commit |
| **Pethost** | yes | both | yes, `DeployProject` with an earlier deploy |
| **Nodion** | partly: a push to its Git remote | yes | not documented |
| **Hostim.dev** | yes | both | not documented |

### Database and domain

| Platform | Creates Postgres | Restores Postgres to a point in time | Adds a custom domain |
|---|---|---|---|
| **Figala** | yes | yes, into a new database | yes |
| **Vercel** | not documented | not documented | yes |
| **Netlify** | partly: instructions only | not documented | not documented |
| **Render** | yes | not documented | not documented |
| **Railway** | yes | yes, on the Pro plan, if it was turned on before | yes, the local server |
| **Fly.io** | yes | yes, into a new cluster | no, certificates are read-only |
| **Heroku** | partly: a general add-on tool | not documented | not documented |
| **Cloudflare** | not documented (D1 is SQLite) | not documented for Postgres | yes |
| **DigitalOcean** | yes | not documented | yes |
| **Northflank** | yes | not documented | not documented |
| **Koyeb** | not documented | not documented | not documented |
| **Zeabur** | partly: from a template | not documented | yes |
| **Sliplane** | yes | yes, into a new database | yes |
| **Clever Cloud** | yes, through a general tool | not documented | yes, through a general tool |
| **Pethost** | yes | not documented; it restores snapshots | yes |
| **Nodion** | yes | not documented | not documented |
| **Hostim.dev** | yes | no | yes |

### Addresses

| Platform | Server address or command |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp`, or `figala mcp` on your computer |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp`, or `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com`, or `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp`, or `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | installed from its repository |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

For Scalingo we found no official MCP server in its documentation or in its GitHub organisation.

A tool list is not the whole platform. Render, for example, has rollbacks and point-in-time recovery in its dashboard;
the tables only say what the documented MCP tools do. Railway has two servers with different tools. Cloudflare, Clever Cloud
and Northflank also have a general tool that can reach more of their API than the named ones.

## What to check before you let an agent deploy

1. **Does it see your files?** A remote server cannot read your computer. Either the project is in a Git repository, or you
   need a local server or a CLI.
2. **Can it read why a deploy failed?** Without the build log and the runtime log the agent guesses.
3. **Can it undo?** Look for a rollback of the app and a restore of the database. They are two different things: going back
   to the previous version does not bring back deleted rows.
4. **Who confirms a destructive step?** The agent should ask you before a rollback, a restore or a deletion.
5. **Who can spend?** With usage-based billing, an agent that adds services or deploys in a loop changes your invoice.
6. **Do secrets reach the model?** Everything a tool returns goes into the model's context.

## How it works on Figala

The tools are the same on both servers; the [MCP reference](../mcp.md) lists all of them with their parameters.

| Step | Tool |
|---|---|
| Deploy a folder, a repository or a template | `deploy` |
| Wait for the result, read the cause of a failure | `deployment_status`, `explain_failure` |
| Read the runtime log or a build log | `logs` |
| Go back to an earlier deployment | `rollback` (you confirm it) |
| Create a database, query it read-only | `add_database`, `query_database` |
| Restore to a point in time, into a new database next to the old one | `restore_database` |
| Add a domain, set up email from the app | `add_domain`, `mail_setup` |

- **Money:** no Figala tool can pay, change the plan or delete a project. The agent gives you a link instead. A
  plan has a fixed price, so a loop of deploys does not change the invoice.
- **Secrets:** no result contains the value of a secret, a password or a token.
- **Before you have an account:** the local server deploys the folder first and gives you a link to take the app over.
  [Deploy before sign-in](../claim.md).

To try it, install the CLI and add the server to Claude Code:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Other clients are on [Connect your agent](../agents.md). Then ask:

<!-- prompt -->

> Deploy this app to Figala with a Postgres database, and tell me when it is live.

<!-- /prompt -->

## When another platform fits better

- **Your app is a Next.js front end that needs an edge network or many regions:** Vercel. Figala runs in one region,
  Nuremberg.
- **You already run on Railway, Render or Fly.io:** their servers cover deploys, logs and databases. An MCP server alone is
  not a reason to move.
- **You build on Workers:** Cloudflare.
- **You want one whole server for many small projects:** Pethost sells it at a fixed price.

## Questions

### Is an MCP server better than a CLI for an agent?

For an agent in a terminal the two are close: it can run a CLI with JSON output just as well. An MCP server helps where
there is no terminal (claude.ai, ChatGPT), and it describes its tools to the model by itself. Figala has both, with the same
functions.

### Can the agent roll back by itself?

On Figala it can start the rollback, and you confirm it. Claude Code asks you at every call; in a run without a person it
refuses the step, and nothing changes.

### Which clients work?

Any client that supports MCP over HTTP or stdio. We have checked Figala with Claude Code, Codex and claude.ai.
In Claude it is in the connector directory: [claude.ai/directory/figala](https://claude.ai/directory/figala).
