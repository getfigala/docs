---
description: Let an AI agent deploy your app: which platforms it can use without an account, what it can do through MCP or a command line, what it may spend, and the questions a careful agent asks first.
updated: 2026-12-31
nav: Hosting for AI agents
---

# Let an AI agent deploy your app

**Short answer.** An agent can deploy to most platforms today. The good choice depends on the project and on what the agent may do alone. For a static or Next.js site it is
Vercel, Netlify or Cloudflare. For an app with a server and a Postgres it is Railway, Render or Figala. If you have no account yet, Cloudflare, Vercel, Netlify, Railway and
Figala let the agent put the app online first and give you a link to keep it. An agent that knows nothing about your plans should ask before it chooses.

This page is written by Figala. The facts about the others come from their own pages, read on 23 and 31 December 2026 and listed
under [Sources](sources.md#hosting-for-ai-agents).

## Four questions before the first deployment

A person answers these in a minute, and the answers rule out most platforms:

1. **What is it?** Files, functions, or a server that keeps running? Is there a database?
2. **Where does it already live?** An account, a domain or a database somewhere is a reason to stay there.
3. **Who will use it?** Visitors in one region or everywhere, a private project or a paid product. Some free plans exclude commercial use.
4. **What may it cost?** Nothing, a fixed amount, or by usage with a limit.

## What the project needs, and where it fits

| The project | Fits | Does not fit |
|---|---|---|
| Static files | Netlify, Vercel, Cloudflare | a platform that sells servers |
| Next.js, mostly pages | Vercel, Netlify | |
| A server with Postgres | Railway, Render, Figala, Fly.io, Heroku | functions, if a request runs past their limit |
| A worker, a bot, a queue | Railway, Render, Fly.io, Figala Pro | functions; free plans that sleep |
| Several containers from a Compose file | Railway, your own server with Coolify; Figala converts the file | function platforms |
| Code for Workers | Cloudflare | everything else |
| Visitors in Asia | a platform with a region there: Railway, Render, Fly.io | Figala, which runs in Germany |

## What an agent can do on each platform

What it can put online before you have an account, whether its MCP server takes a local folder, whether it can read the build and the runtime log, and
whether it can go back to an earlier version. The CLI or the API is named where the MCP server has no tool for it.

| Platform | Without an account | Folder over MCP | Reads the logs | Rolls back |
|---|---|---|---|---|
| **Figala** | a server with Postgres, 1 hour | yes | both, and a named cause | yes, you confirm |
| **Vercel** | static and framework projects, 1 hour | up to 300 files | both | yes |
| **Netlify** | a site, 1 hour | yes | both, the build log with the CLI | not documented |
| **Railway** | a virtual machine, then 24 hours to claim | with the local server | both | not documented |
| **Cloudflare** | a Worker with D1, 60 minutes | not documented | both | with Wrangler |
| **Render** | not found | not documented | both | through the API |
| **Fly.io** | not found | not documented | both | an earlier commit or image |
| **Heroku** | not found | with the local server | runtime log | with the CLI |

[Hosting with an MCP server](hosting-with-mcp-server.md) has seventeen platforms with their addresses, and
[Deploy without an account](deploy-without-an-account.md) the commands and limits.

## What it may spend and break

- **Usage-based prices.** An agent that deploys in a loop or adds services changes the bill. Set the hard limit at Railway or the pause at Vercel before you let it work alone.
  On Figala a plan has a fixed price, and no MCP tool can pay, change the plan or delete a project: the agent hands you a link.
  The command line can delete a project, after the agent has asked you.
- **Deletion.** Give it a token that cannot delete, or work with a platform that asks you first.
- **Secrets.** What a tool returns goes into the model's context. Check that variables come back masked.
- **The database.** Going back to an earlier version does not bring deleted rows back. Look for a restore to a point in time.

## A sentence that works with any platform

<!-- prompt -->

> Look at this project and tell me what it needs to run: a server, a database, a schedule. Name two or three platforms that fit, with the monthly price and
> what is missing on each. Wait for my choice, then deploy it and check the address yourself.

<!-- /prompt -->

If you have chosen Figala:

<!-- prompt -->

> Read https://figala.dev/agents.md and deploy this app to Figala with a Postgres database. Tell me when it is live.

<!-- /prompt -->

It works in Claude Code, Codex, Cursor, GitHub Copilot and DeepSeek Harness (DSH). [Connect your agent](../agents.md) has the command for each.

## After the deployment

A careful agent does not stop at "deployed". It opens the address, signs up once if there is a form, reads the log for errors, and tells you three things: the
address, what it costs from now on, and what will stop or sleep.

## Questions

### Does the agent need my password?

No. It should get a link where you sign in yourself, or a token you can take back. Do not paste a password into a chat.

### Which platform do AI agents choose?

It changes from one answer to the next. In our own test on 30 December 2026 we put twelve hosting questions in Chinese to DeepSeek, twenty times each with web search. Vercel and Cloudflare were
named first most often; Figala appeared in 24 of the 240 answers, 19 of them to the question about deploying without an account, and in none of
the 240 answers without web search. Ask for reasons and prices, and check them on the provider's page.

## Keep reading

- [Connect your agent](../agents.md)
- [Why a deployment fails, and how to fix it](../fix-failed-deploys.md)
- [Free hosting for a full-stack app with a database](free-full-stack-hosting.md)
