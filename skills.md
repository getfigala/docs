---
description: Six free skills for your coding agent, for design that does not look generated, a launch check, database migrations, a system plan, payments and email, and plain writing.
updated: 2026-12-24
nav: Craft skills for your agent
---

# Craft skills for your agent

These six skills are for the work around hosting: design, planning, data, payments, text, and the last look before you
share a link. They work with any framework and any host, they are open source (MIT), and they do not need a Figala account.
The source is [github.com/getfigala/skills](https://github.com/getfigala/skills).

They are separate from the [Figala plugin](agents.md), which teaches an agent to deploy and operate apps here.

## Install

<!-- tabs -->

#### Claude Code

```text
/plugin install figala-skills --marketplace getfigala/skills
```

#### Codex

```bash
codex plugin marketplace add getfigala/skills
codex plugin add figala-skills@figala-skills
```

#### Any other agent

```bash
npx skills add getfigala/skills
```

<!-- /tabs -->

The agent picks a skill when the task fits. You can also name it:

<!-- prompt -->

> Use launch-check on https://app.example.com and tell me what to fix before I share the link.

<!-- /prompt -->

## The six skills

| Skill | Use it when | What you get |
|---|---|---|
| `anti-slop-design` | you want a page or a screen | an idea taken from your subject instead of the usual template, checked in a real browser |
| `launch-check` | you are about to share the link | a list of what a stranger could see or break, worst first |
| `schema-and-migrations` | you need tables, or change a live database | a schema with the rules in the database, or a migration that loses no data, with a run sheet |
| `system-plan` | you have an idea and an empty folder | one page: the parts, the data, what can fail, and what not to build yet |
| `accounts-payments-email` | sign-in, checkout, webhooks or mail | code that holds when requests repeat, arrive late or are forged |
| `plain-writing` | text that people will read | clear text in your own voice, with every fact kept |

## What the scripts do

Five of the skills come with small scripts. They run on your computer when the agent starts them, need Node.js 20 or newer,
and install nothing.

| Script | What it does | What it contacts |
|---|---|---|
| `check-ui.mjs` | opens a page in your installed Chrome, Chromium or Edge, takes screenshots, lists sideways scroll, weak contrast, missing labels and generated-looking habits | only the page you name |
| `check-site.mjs` | looks for leaked keys, exposed files, missing headers, a forgotten `noindex` | only the address you name; with `--data` also the Supabase or Firebase project in the page's code |
| `check-migration.mjs` | reads SQL files and names what loses data, blocks a table or breaks running code | nothing |
| `test-webhook.mjs` | sends correctly signed, forged, old and repeated events to your webhook | your own app; other computers only with `--allow-remote` |
| `check-mail-dns.mjs` | reads the SPF, DKIM and DMARC records of a domain | DNS |
| `check-text.mjs` | marks stock phrases, and facts that an edit has lost | nothing |

Keys and data values that a script finds are never printed, only their kind and place. There are no hooks and no telemetry.

## Limits

The skills are instructions and checks, not a guarantee. They do not replace a security review, and `launch-check` says at
the end what it could not see. Use it only on sites that you own or may test.

Something wrong or missing? Open an issue in the repository or write to [support](support.md).
