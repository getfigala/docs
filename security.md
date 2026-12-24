---
description: How to report a security vulnerability in Figala, the CLI or the MCP server, what we do with the report, which CLI versions get fixes, and where the SBOM is.
updated: 2026-12-24
---

# Security

If you found a vulnerability in Figala, tell us first and give us time to fix it. This page says how, and what you can
expect from us.

## Report a vulnerability

Write to **support@figala.dev** with "Security" in the subject. Include:

- what is affected (figala.dev, the dashboard, the API, an address under `figala.app`, the CLI, the MCP server, the agent
  plugin) and the version, if it is the CLI;
- the steps to reproduce it, and what an attacker gains;
- whether you have told anyone else, and when you plan to publish.

Please do not put the details in a public GitHub issue.

| We | Within |
|---|---|
| confirm that the report arrived | 2 business days |
| tell you whether we can reproduce it and how severe we think it is | 10 business days |
| fix a critical or high severity issue | as fast as we can, and tell you the date |
| publish an advisory and credit you, if you want | when the fix is out; by default 90 days after your report at the latest, earlier if it is exploited |

The same address is listed in [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## In scope

- figala.dev, the dashboard, the API (`/v1`), the remote MCP server (`/mcp`), the sign-in;
- the isolation between customers: reaching another customer's app, database, files, logs or build cache from your own
  project is the most important class of bug for us;
- the `figala` CLI and its MCP server, the agent plugin and the skills;
- the platform parts of an app under `figala.app`: routing, TLS, the wake-up proxy, the error pages.

**Out of scope:** the code of the apps our customers run on Figala. If an app under `figala.app` or a custom domain is
vulnerable, tell its owner; if it is used for phishing or malware, use the [report form](https://figala.dev/report).

## Testing rules

We will not take legal action against research done in good faith that follows these rules:

- use only your own Account and projects; the free plan is enough for almost everything;
- stop as soon as you see data that is not yours, do not keep it, and tell us what you saw;
- no denial of service, load testing, spam, social engineering, or physical attacks;
- no automated scanning of addresses under `figala.app` or of custom domains: they belong to our customers.

## The CLI: supported versions and updates

- Security fixes ship in a new release of the CLI. The latest version is free for everyone and runs on the same systems as
  the earlier ones, so we fix the latest version and do not backport.
- We support the CLI with security updates for at least five years: until at least December 2031.
- The `--version` flag shows your version. Update with `npm install -g figala@latest`, `brew upgrade figala`, or the
  [install script](https://figala.dev/install.sh).
- Advisories are published on GitHub under [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Software bill of materials

Every CLI release has an SBOM in CycloneDX format: `dist/figala.cdx.json` inside the npm package, and
`figala.cdx.json` and `figala-binaries.cdx.json` with the release on GitHub. Their checksums are in `SHA256SUMS`, which
carries a build provenance attestation.

## How we protect your data

The technical and organisational measures are listed in Annex 1 of the
[Data Processing Agreement](https://figala.dev/legal/dpa). What separates customers from each other, and what we test with the
date of the last run, is on [figala.dev/security](https://figala.dev/security). The company, every provider that touches your
data, and what is still missing are on [figala.dev/trust](https://figala.dev/trust). Secrets have a page of their own:
[How secrets are handled](secrets.md). The sandbox and the network limits of your apps are on the [limits page](limits.md).
