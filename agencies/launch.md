---
description: Hand a finished project to the client's own organization without downtime, keep working on it through a connection the client can end, send monthly reports, and receive a quarter of what the client pays.
updated: 2026-12-26
nav: Launch and your share
---

# Launch and your share

## Before the launch

```bash
figala launch check
```

The checklist is measured, there is nothing to tick: a live deployment, the custom domain and its certificate, the mail records, the
database backup, an approved version, a signed contract, and the client's payment method. The custom domain and the payment
method come with the launch, because both need the Pro plan. An open point does not block the launch.

## The invitation

```bash
figala launch send                  # shows who gets it and what it says, sends nothing
figala launch send --yes --message "It was a pleasure to build this with you."
```

An owner or an admin of the agency sends it. The client gets a link, valid for 14 days, to a page that says what they receive, that
the Pro plan costs 12 €<!--ar--> a month<!--netto--> (net; the checkout adds the local tax)<!--/netto-->, and that you look after the project. The page also says that
you receive a share of the plan, and that their price is the same with or without you.

The client signs in or opens a Figala account, chooses or creates an organization, and pays. Then:

- the project moves to the client's organization **without downtime**: the same address, database, files, variables and domains;
- the client is its owner, and their contract with Figala is their own;
- you stay connected and keep working on it.

If the client's organization already has the Business plan, the project joins its shared limits, and there is nothing to pay
at the launch. `figala launch cancel` withdraws an invitation that is still open.

## What you can do in a client's organization

The connection gives the owners, admins and developers of your agency the `agency` role in the client's organization.

| You can | You cannot |
|---|---|
| see, create, change and deploy projects | delete a project |
| set variables, domains, email, databases | see or change the members |
| read logs, roll back | see invoices, change the plan or pay |
| | create API tokens of the client |

`figala projects` lists your clients' projects next to yours, and the project commands and tools work on them in the same way.

**The client can end the connection** at any time under **Settings**. Your access ends at that moment, and so does your share. What runs
keeps running; services that deploy from a repository through your GitHub connection are detached, and the client connects their
own. You can end it too: `figala agency disconnect <organization>`. Versions, comments and signed documents stay in your workspace.

## After the launch

- **The client room stays open:** new versions, requests and documents work as before.
- **Monthly reports:** on the first day of each month a report is prepared for every launched project: availability, requests and
  traffic, deployments, backups, and the requests you finished. It contains only what was measured. If something was not
  measured, the report says so.

```bash
figala agency reports
figala agency reports edit <report id> --note "We added the Christmas opening hours and a new gallery."
figala agency reports send <report id> --yes
figala agency settings --auto-reports on     # send them without approval
```

- **A failed payment:** if a client's payment fails, you hear about it on the same day, so that you can call them. The
  [timeline](https://figala.dev/legal/terms) gives them 14 days before anything stops.

## Your share

- **25% of the net amount** of every paid invoice of a client you launched, for as long as the client pays and the connection exists.
  Refunds and credit notes are deducted.
- **No share** is due for an organization that already paid Figala before your invitation, or if it is your own (the same owner or
  the same payment method). The connection works in these cases too.
- **Every quarter:** a statement is ready on the 5th day after the quarter. You upload an invoice for the amount, and we
  transfer it to your bank account within 30 days. An amount under 50 € moves to the next quarter.
- `figala agency revenue` shows the monthly share per client, the current quarter and the past statements. Only owners, admins and the
  billing role see it.

<!-- next -->

- [Figala for Agencies](../agencies.md): the conditions and the limits.
- [Notifications and webhooks](../webhooks.md): the events of an agency.

<!-- /next -->
