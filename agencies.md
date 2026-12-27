---
description: Figala for Agencies is a free workspace for web agencies and freelancers: clients, versions a client can review, proposals and contracts, launch, monthly reports, and a quarter of what each client pays Figala.
updated: 2026-12-26
nav: Figala for Agencies
---

# Figala for Agencies

A free workspace for people who build websites and apps for others. You keep your clients, their projects and their
contracts in one place. Each site is built in your own organization, your client reviews it as numbered versions, and at
launch the client subscribes to Figala, the project moves to the client's organization, and you keep working on it. You receive
25% of the net amount the client pays.

Everything here can be clicked in the dashboard, typed in the CLI, or asked of your [AI agent](#with-your-agent).

## What it costs

| | |
|---|---|
| The workspace | 0 €, no card |
| Your own site | one project with the limits of the Pro plan, free of charge, under the condition below |
| Projects you build for clients | free while you build, with the limits of the free plan |
| The client, from the launch | the Pro plan, 12 €<!--ar--> a month<!--netto-->, net<!--/netto--> |
| Your share | 25% of the net amount of every invoice the client pays: 3 € of 12 €<!--de:  net--> |

**The condition for your own site:** it runs with the Pro limits for the first 30 days, and after that for as long as at least
one client pays. Without a paying client on day 30, the project goes back to the [free plan](https://figala.dev/pricing.md); your
clients, documents and everything else stay as they are, but a custom domain is removed from the project. The Pro limits return by
themselves with the first paying client. We write to you on day 20, on day 27, and when it happens. If your last paying client
leaves, you have 7 days.

An organization that you own yourself, or one that pays with your card, does not count as a paying client and brings no share.

## Register

You need a Figala account with a verified email address.

1. Start at [agencies.figala.dev](https://agencies.figala.dev), or run:

```bash
figala agency register "Studio North" --website https://studionorth.example --country DE
```

2. Fill in the details that go into your documents: legal name, address, tax number, and who signs.

```bash
figala agency settings --legal-name "Studio North GmbH" --address "Hafenstraße 12, 20457 Hamburg" --signer "Jana Weiss" --signer-title "Managing director"
```

3. Add your logo (PNG or WebP, 256 KB at most). Clients see it in the client room, on the document pages and in the invitation.

```bash
figala agency logo ./logo.png
```

4. Choose the project that is your own site: `figala agency own-site my-studio`.

Your team works in the workspace with the usual roles: owners, admins and developers do the work; a member with the billing
role sees the revenue only; a viewer does not see the workspace.

## The way of a project

1. **[Clients](agencies/clients.md):** a lead comes in through your form or you add it. The board shows where each one stands.
2. **[Documents](agencies/documents.md):** a proposal, then a contract, signed online.
3. **[Versions](agencies/clients.md#versions):** you deploy as usual and share what is live as a version. The client looks at it on
   desktop, tablet and phone sizes, comments, and approves it.
4. **[Launch](agencies/launch.md):** the client gets an invitation, subscribes, and the project moves over without downtime.
5. **[After the launch](agencies/launch.md#after-the-launch):** requests, monthly reports, your share every quarter.

`figala agency` shows what needs doing right now: unanswered comments and requests, failed deployments, documents that wait
for a signature, reports to approve.

## With your agent

When an organization is registered as an agency, the [MCP server](mcp.md) gives your agent 15 more tools, and the project
tools work on your clients' projects too. Ask in your own words:

<!-- prompt -->

> Read the open comments of Bakery Hofer on the current version, fix them, deploy, share it as "Homepage, third round" and
> reply to each comment.

<!-- /prompt -->

<!-- prompt -->

> Write a proposal for Bakery Hofer from the website proposal template: website 2,400, care plan 90 a month, valid for two
> weeks. Show it to me before it goes out.

<!-- /prompt -->

What the agent does not do by itself:

- **Send something to a client.** A document, a reminder, a launch invitation or a report goes out only after you confirm it; before
  that the agent shows you the recipient and the content.
- **Sign.** The agency's signature is given by a person who is signed in to the dashboard.
- **Pay, delete for good, or close the workspace.**

The tools and their parameters: [Tools for agencies](mcp.md#tools-for-agencies). The commands: `figala agency`, `figala clients`,
`figala share`, `figala launch` and `figala documents` in the [CLI reference](cli.md). Every command takes `--json`.

## Limits

| What | Limit |
|---|---|
| Client projects in the making at the same time | 5, and one more for each paying client, up to 25 |
| Emails to clients | 20 a day until your first paying client, then 200 a day |
| Files | 5 MB each (PDF, PNG, JPEG, WebP), 500 MB together |
| Team members, clients, documents | no limit |
| Agencies per client organization | one at a time |

Client projects run on the free plan until the launch: an app sleeps after 15 minutes without visitors and wakes in a few
seconds. When a client opens the client room, the site is woken first.

## Take everything with you

`figala agency export` writes the whole workspace into one ZIP: clients, projects, versions, comments, tasks and reports as JSON,
documents as PDF with their signing record, and your files.

<!-- next -->

- [Clients, versions and the client room](agencies/clients.md): how a client sees and approves the work.
- [Proposals and contracts](agencies/documents.md): templates, variables, signatures.
- [Launch and your share](agencies/launch.md): handing over, reports, payouts.

<!-- /next -->
