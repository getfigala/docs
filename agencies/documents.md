---
description: Write proposals and contracts from templates or your own Markdown or PDF, send them for signature with an emailed code, and get a PDF with the signatures and a record of every step.
updated: 2026-12-26
nav: Proposals and contracts
---

# Proposals and contracts

Three kinds of documents: a **proposal** is accepted, a **contract** and an **other** document are signed. The agreement is between you
and your client; Figala is not a party to it.

> The built-in templates are a starting point, not legal advice. Have your own version checked for your country, then save it as
> your template.

## Write one

| Built-in template | Kind |
|---|---|
| Website proposal | proposal |
| Web development agreement | contract |
| Care plan agreement | contract |
| Data processing agreement | other |
| Non-disclosure agreement | other |
| Change request | other |

```bash
figala documents templates
figala documents create --client "Bakery Hofer" --template "Website proposal" --item "Website=2400" --item "Care plan=90/month" --valid-until 2027-01-31
figala documents create --client "Bakery Hofer" --file ./contract.md --title "Web development agreement" --kind contract
figala documents create --client "Bakery Hofer" --pdf ./contract.pdf --title "Framework agreement" --kind contract
figala documents templates save "Our care plan" --file ./care-plan.md
```

Prices are net amounts in the currency of the document. The text is Markdown with variables, filled in when the document is sent:

| From | Variables |
|---|---|
| The client's card | `{{client.name}}`, `{{client.legal_name}}`, `{{client.contact}}`, `{{client.address}}`, `{{client.country}}`, `{{client.tax_id}}`, `{{client.email}}` |
| Your settings | `{{agency.name}}`, `{{agency.legal_name}}`, `{{agency.address}}`, `{{agency.country}}`, `{{agency.tax_id}}`, `{{agency.email}}`, `{{agency.website}}`, `{{agency.signer_name}}`, `{{agency.signer_title}}` |
| The project the document is about | `{{project.name}}`, `{{project.url}}` |
| The items | `{{price.items}}`, `{{price.once}}`, `{{price.monthly}}` |
| The document | `{{date}}`, `{{valid_until}}`, `{{ends_on}}`, `{{document.number}}` |

Places in square brackets, such as `[number of pages]`, are for you to fill in. While a variable has no value or a bracket is
left, the document cannot be sent; `figala documents show <document>` lists what is missing.

## Send it

```bash
figala documents send 12          # shows the recipient and the title, sends nothing
figala documents send 12 --yes
```

Sending freezes the text and stores its SHA-256 fingerprint: from then on nobody can change it, you included. To change something,
void it, duplicate it and send the new one. The email comes from Figala in your name, and answers go to your contact address.

| Status | Meaning |
|---|---|
| `draft` | only you see it |
| `sent`, `viewed` | it waits for the client; `viewed` after the first opening |
| `accepted`, `signed` | everyone who had to has accepted or signed |
| `declined` | the client said no, with a reason if they gave one |
| `expired` | the last day passed |
| `void` | you withdrew it |

A document that still waits for a signature after 3 days gets one reminder by itself. `figala documents remind <document>` sends another, at most
once a day.

## How signing works

1. The client opens the link and asks for a code. The code goes to the signer's email address, is valid for 10 minutes, and
   allows 5 tries.
2. The client reads the document, types or draws the signature, and ticks the consent.
3. If you sign too, you sign in the dashboard after the client. An AI agent cannot sign for you.
4. Both sides get the PDF by email: the text, the signatures, and a page with the record.

The record lists every step with time, IP address and browser: sent, opened, code sent, signed. Each entry carries the fingerprint of
the one before it, so a later change would show.

**The legal level:** this is a simple electronic signature under Article 25 of the eIDAS Regulation. A court in the EU
may not refuse it as evidence only because it is electronic. Where the law asks for a notary, a handwritten signature or a qualified electronic signature, use that instead.

<!-- next -->

- [Launch and your share](launch.md): what happens when the client says yes.
- [Clients, versions and the client room](clients.md): where the client finds the documents.

<!-- /next -->
