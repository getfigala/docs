---
description: Connect your own domain to a Figala app: the DNS records, setting them at your DNS provider, the apex domain, moving a live domain without downtime, and the steps per DNS provider (Cloudflare, INWX, Rackhost and others).
updated: 2026-12-31
nav: Custom domains
---

# Custom domains

Every app has an address under `figala.app`. To serve it on your own domain, add the domain and set two records at your
DNS provider. Figala issues the certificate and renews it; you manage your DNS zone yourself, we only tell you what to
set.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

The output names your DNS provider and links to its DNS page. With MCP: `add_domain`, then `domain_status`. In `figala.toml`: `domains = ["www.example.com"]` on the service.

## The records

| Type | Name | Value | Why |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (from the output) | proves the domain is yours |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (the project's target, from the output) | sends the traffic to Figala |

Figala asks the name servers of your domain directly, every minute at first and less often later, so a record counts as
soon as your DNS provider publishes it and an older answer in a cache does not hold it back. When both records are
right, the certificate is issued and the domain goes live; with a DNS provider that publishes quickly it took 3 minutes
from the CNAME to HTTPS (2026-11-06). If something is wrong, `figala domains status` says which record it is and what
DNS answers now.

- Remove an old `A` or `AAAA` record on the same name. A `CAA` record must allow one of `letsencrypt.org`,
  `pki.goog`, `ssl.com` or `digicert.com`; otherwise no certificate can be issued, and the status says so.
- A leftover `_acme-challenge` TXT record from a previous host can block the certificate; delete it.
- The mail records (MX, SPF, DKIM, DMARC) are not touched.

## Setting the records at your provider

Figala looks up the name servers of the domain and recognises 35 DNS providers from them. The domain's page in the panel,
`figala domains add` and `add_domain` then give:

- the provider's name and a link to the page where its customers edit DNS records;
- the record names the way DNS editors ask for them, without the domain (`www` and `_figala.www`; `@` is the domain
  itself);
- what is particular at that provider, for example that it needs a dot at the end of a `CNAME` value.

### In one click

[Domain Connect](https://www.domainconnect.org/) is an open standard that Cloudflare, GoDaddy, IONOS, Vercel and other
providers support. Where the provider has approved Figala's template, a button takes you to the provider's own page. You
sign in there, see the records, and approve them. Figala never sees your password, gets no access to your DNS zone, and
cannot change anything in it later. The link is signed, and the provider checks the signature against the public key in
Figala's own DNS.

> [!NOTE]
> Live at Cloudflare since 29 December 2026; GoDaddy and IONOS are still reviewing Figala's templates. Until a provider
> has them, the link to its DNS page and the records appear instead. Figala asks the provider each time,
> so the button shows up by itself once the template is live there.

One click is for subdomains, `www` included. The apex domain and a move with `--migration` need the steps below.

## The apex domain (example.com)

A zone's root cannot have a CNAME, so the apex domain depends on what your DNS provider offers. Figala recognises the
provider from the name servers and gives the matching records.

| Your DNS provider | Records |
|---|---|
| has ALIAS or CNAME flattening (Cloudflare, INWX, Namecheap, Gandi) | an `ALIAS` (or flattened `CNAME`) to the same target, the `_figala` TXT, and one more TXT that the output gives |
| does not | two `A` records to Figala's edge addresses: `redirect` mode sends `example.com` to `www.example.com`, `serve` mode serves the app on it |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> The `A`-record modes are not available yet. Until they are, use `www.example.com` as the main address, or move the
> DNS of the domain to a provider with ALIAS (a free Cloudflare account works); the mail records stay as they are.

## Moving a live domain without downtime

If the domain serves a site elsewhere now, add it with `--migration`. Figala gives the TXT records first and issues the
certificate before you switch; you change the CNAME (or ALIAS) last, and the new host answers with a valid certificate
from the first request.

```bash
figala domains add www.example.com --migration
figala domains status www.example.com            # says when the certificate is ready and the CNAME can be changed
```

This works from every DNS provider, a zone at Cloudflare included. Measured on 2026-12-31 with a Cloudflare zone: the
certificate was ready 2 minutes after the TXT record, before the switch, and 36 seconds after the CNAME was changed
Figala answered with it.

## Per DNS provider

### Cloudflare

- The `CNAME` can be proxied (orange cloud). Then your own Cloudflare zone sits in front of Figala's edge, and some of
  your zone's settings (cache, rules) apply before ours.
- The apex domain works with CNAME flattening: add `example.com` as a `CNAME`.
- Measured on 2026-11-06 (one account): live with HTTPS in 150 seconds.

### INWX

- The apex domain uses an `ALIAS` record, together with the extra TXT record the output lists; without that TXT the
  domain did not go live, with it in under 2 minutes (2026-11-06).
- MX and SPF records on the apex stay next to the ALIAS.
- The INWX "URL redirect" only answers on `http`: `https://example.com` would not open, so Figala does not use it.

### Rackhost

- Name servers `ns1-4.dns24.hu`. Add the `CNAME` and the `TXT` for a subdomain in the DNS editor; measured on
  2026-11-06: live with HTTPS in 373 seconds.
- The apex domain: Rackhost has no ALIAS, so use `www`, or move the DNS (see the note above).

### Other providers

The `CNAME` and the `TXT` work with every provider. Most editors want the name without the domain (`www` and
`_figala.www`), and the output gives it that way; `figala domains status` shows what DNS answers, so you can see whether
the record landed on the right name.

## Limits

- Custom domains come with a paid plan: one per project on Pro and Business (more with the +1 domain add-on); the free plan has none,
  its app lives at `<name>.figala.app`. A domain counts with its `www` and its other subdomains as one.
- A domain belongs to one project. After removal it is held for 30 days for your organization, so that nobody else can
  claim it in the meantime.
- A domain added during deploy before sign-in is not possible: claim the app first ([Deploy before sign-in](claim.md)).
