---
description: Keep leads and clients on one board, take leads from a form on your site, build each project in your organization, share numbered versions, and let the client comment and approve in a client room.
updated: 2026-12-26
nav: Clients and versions
---

# Clients, versions and the client room

## The board

A client is a card with a name, a contact, the expected value and the next step. A client does not need a Figala account. The card
stands in one of six stages:

| Stage | Meaning | Moves there by itself |
|---|---|---|
| `new` | a lead you have not answered yet | when your form is sent |
| `talking` | you are in touch | |
| `proposal` | they have your proposal | when you send one |
| `contract` | they have your contract | when you send one |
| `client` | you work together | when a contract is signed, or the project is launched |
| `lost` | it did not happen; write down why | |

A stage moves by itself only forward. You can move a card anywhere by hand.

```bash
figala clients add "Bakery Hofer" --contact "Anna Hofer" --email anna@hofer.example --value 2400 --monthly 90
figala clients edit "Bakery Hofer" --stage talking --next-step "Send the proposal" --next-step-on 2027-01-12
figala clients note "Bakery Hofer" "Prefers phone calls in the afternoon"
figala clients
```

Notes are internal: the client never sees them. A deleted client can be restored for 30 days, after that its data is erased. Documents
that were signed stay until you delete them.

## Leads from your site

Create a form, and put it on your site or send its link:

```bash
figala agency forms add --title "Start a project" --field budget=required --field phone=off
```

The result has two things: `url`, a page with your name and logo, and `html`, a plain form to paste into any site. It needs no
script. A filled form becomes a card in the `new` stage, and you get an email. Spam is caught with a hidden field and a limit
per address.

## A project for the client

```bash
figala clients new-project "Bakery Hofer" "Hofer website" --slug hofer-website
figala deploy --project hofer-website
```

The project lives in your organization until the launch, and works like any other: [Git deploys](../previews.md), databases,
variables, email, logs, rollback. An existing project is attached with
`figala clients assign "Bakery Hofer" hofer-website`.

## Versions

A version is a name for what is live right now. Deploy as often as you like; share when there is something to look at.

```bash
figala share "Homepage, second round" --note "New opening hours block, larger photos, the menu in two languages"
```

- The client sees the versions in the client room, numbered, with your note.
- The client **approves** a version or **asks for changes**. Both show up in your list of things to do.
- `figala share present 2` puts version 2 live again within seconds, from the same image, without a build. If the database
  has changed since then, the answer says so (`migration_between`): the data does not go back.

The images of the last 10 shared versions are kept, even when older deployments are cleaned up.

## The client room

Each client has one private link, `https://agencies.figala.dev/c/…`, with your logo and name. No account and no password are
needed. In the room the client can:

- look at the site in desktop, tablet and phone sizes, and write a comment pinned to a place on the page;
- approve a version or ask for changes;
- read and sign documents (opening one asks for a code sent by email);
- send requests and follow what happens with them;
- read the monthly reports.

```bash
figala clients room "Bakery Hofer"          # the link
figala clients room "Bakery Hofer" --new    # a new link; the old one stops working at once (asks first)
figala clients room "Bakery Hofer" --close
```

Whoever has the link can open the room. Make a new link if it went to the wrong person.

### Pins that stay on their place

The site runs in a frame inside the room, on its own address, so the room cannot see which page the client is on or how far they
have scrolled. One line in the site's `<head>` tells it, and a pin then stays on the element it was put on, on every page:

```html
<script>self!==top&&document.head.append(Object.assign(document.createElement("script"),{src:"https://figala.dev/review.js"}))</script>
```

It loads only when the site is shown in a frame, so ordinary visitors never download it. It sends the page's path, its size and
the scroll position to Figala's own frame, and nothing else. Without the line, comments still work: the pin keeps its place on the
screen the client was looking at. If the site sends a `Content-Security-Policy` header, allow `https://figala.dev` in `script-src`.

## Comments and requests

```bash
figala share comments                    # the open ones, with the page and the place
figala share reply <comment id> "Done, the photo is larger now."
figala share resolve <comment id>
figala agency tasks                      # your tasks and the clients' requests
figala agency tasks edit <task id> --status done --reply "The new prices are online."
```

The client reads replies and the status of their requests in the room. A task of your own is internal, unless you make it visible
with `--visible yes`.

<!-- next -->

- [Proposals and contracts](documents.md): templates, variables, signatures.
- [Launch and your share](launch.md): handing over, reports, payouts.

<!-- /next -->
