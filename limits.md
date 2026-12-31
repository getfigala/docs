---
description: Every limit of Figala in one place, honestly: the edge, the sandbox, builds, memory, databases, logs, email, names, and what Figala does not do.
updated: 2026-12-29
---

# Limits

What Figala cannot do, and the numbers your app has to fit. The limits that grow with the plan, and the
prices, are on the [pricing page](https://figala.dev/pricing.md). This page lists the limits that hold
everywhere, and what to do about each.

## Requests (the edge)

Every request goes through Cloudflare's edge and a Cloudflare Tunnel to the servers in Nuremberg.

| What | Limit | What to do |
|---|---|---|
| Request body | 100 MB | Upload large files straight to [file storage](storage.md#large-uploads) with a presigned URL. |
| Time to the first byte of the response | 125 seconds | Stream the response, or move the work to a [job](cli.md#figala-job) or a worker and poll. |
| SSE and WebSocket | stay open, but send a heartbeat at least every 30 seconds | An idle connection is closed by the edge. |
| Cookies under `figala.app` | not isolated between apps | `figala.app` is not on the Public Suffix List yet: never set a cookie on `figala.app` itself, and use your own domain for an app with sign-in or payments. |
| The visitor's address | `CF-Connecting-IP` | The first entry of `X-Forwarded-For` is written by the visitor and can be forged. |

## The sandbox

Apps and builds run under gVisor, a sandbox between your code and the server's kernel.

- **No raw ICMP**: `ping` does not work from an app (an uptime check over HTTP does).
- **No Docker inside the app**, no privileged containers, no kernel modules.
- **Outgoing connections are IPv4 only**, and ports 25, 465 and 587 are closed to the internet: send mail through
  [app email](email.md) or a provider's HTTP API.
- **No fixed outgoing address.** A connection leaves from the server the app runs on at that moment, and that can change. Do
  not build an allow list on it. On the free plan only ports 80 and 443 are open to the internet.
- **Memory is a hard limit.** Above it the app is restarted (`deploy.oom`); the invoice never grows.
- **A Dockerfile step cannot rename a symbolic link from an earlier step**, or a folder that has one. For npm, Yarn and pnpm Figala handles it: the
  build runs once more with a workaround, and the log says so. For `mv`, copy and delete: `cp -a a b && rm -rf a`.
- **Images built for musl (Alpine) are slower** under gVisor than glibc ones (Debian, Ubuntu): prefer a glibc base image.

## Builds

| What | Limit |
|---|---|
| Machine | 2 vCPU and 2 GiB of memory per build; a build that needs more fails with `build.oom` |
| Disk | 10 GB per build, for the packages, the caches and the finished image (`build.disk_full`) |
| Time | 30 minutes, on every plan (`build.timeout`) |
| Upload (`figala deploy`) | 100 MB packed, 1 GB unpacked, 100,000 files |
| An upload waits | 24 hours for its build |
| Repository from GitHub | 100 MB packed, without the files of Git submodules; Git LFS files come only if the repository includes them in its archives (GitHub: **Settings → General → Archives**) |
| Build minutes and concurrent builds | with the plan |

The dependency cache makes the next build faster; the first build of a project is a cold one. `figala deploy` says which part
runs (source, checks, build, image upload) and at the end where the time went, and every line of `figala logs --build --json`
has its time. A Dockerfile on Alpine Linux builds and runs slower in our sandbox than the same one on Debian: `node:22-slim` in
place of `node:22-alpine`.

**Yarn 4 in your own Dockerfile** repacks the packages in several workers at once, and with Next.js that needs 3 GB. Above the install, add
`ENV YARN_TASK_POOL_MODE=async YARN_TASK_POOL_CONCURRENCY=1`: half the memory, in the same time. Builds without a Dockerfile have this set.

**PyTorch** comes from PyPI with its CUDA libraries, more than 7 GB of code for a GPU, and the servers have none. With a
`requirements.txt`, the build takes the CPU version, unless the file names an index of its own. With uv, add this to
`pyproject.toml` and run `uv lock`:

```text
[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[tool.uv.sources]
torch = { index = "pytorch-cpu" }
```

## Services

- **Memory** is shared by the services of a project, counted as size × instances, within the plan (free 512 MB, Pro
  1 GB). On Business the projects of the organization share 4.5 GB, databases included. A service takes `256mb`, `512mb`, `1gb`, `2gb` or `4gb` (`size` in `figala.toml`).
- **0-10 instances** per service (`replicas`); without it, one. More instances share the plan's memory and run on separate
  machines. A service with a volume has one instance, and a new version replaces it with a short stop.
- **Cron** schedules are five fields, in UTC.
- **One-off jobs**: at most three at a time per project, each at most an hour.
- **One region**: Nuremberg, Germany. There is no second region and no edge function.

## Data

- **Projects on Business:** 3 are in the plan; each further project is €9<!--ar--> a month and adds its share of the limits. On Pro
  each project has its own plan.
- **One database per environment** (Postgres; MariaDB and Valkey from the Pro plan). Point-in-time restore is
  Postgres only; MariaDB restores the last daily dump, Valkey the last hourly snapshot.
- **A database belongs to its project.** Another project can only read it, and only after you
  [share it](databases.md#share-with-another-project): Postgres, both projects on a paid plan, at most 3 projects per database
  and 5 connections each. The [public address](databases.md#postgres-only) does not work from inside Figala.
- **Preview databases** start empty and are not backed up.
- **Five buckets** per project.
- **Logs** are kept 30 days; the free plan can search the last day. Above the plan's monthly log volume, one line in ten is kept
  until the end of the month; the app keeps running. When a process stops or runs out of memory, Figala writes a line into the log
  at that moment, and `figala status` shows the last one.

## Email

Transactional only: no mailboxes, no forwarding, no newsletters or bulk mail. One recipient per message, 10 MB at
most, and a monthly number with the plan. [App email](email.md#limits).

## Names

- A project's name is 3-24 characters, a service's and a database's 1-20: `[a-z0-9-]`, starting with a letter, without
  `--`. A name is taken across Figala, since it is part of the address.
- Names like `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` are reserved; so is every service name that starts
  with `pg-`.

## Agencies

The workspace of [Figala for Agencies](agencies.md#limits) has its own limits: client projects in the making, emails to clients a day,
files.

## Support

E-mail support goes to `support@figala.dev`, from the address of your Figala account (that is how the plan is
recognised). Pro and Business get a reply within 1 business day. Business hours are Monday to Friday, 9:00-17:00 Hungarian time (Europe/Budapest), except Hungarian public holidays;
one business day is 8 business hours. The free plan has no e-mail support: the docs and the failure explanation help
(`figala deploy` prints it when a deployment fails; with MCP, `explain_failure`). Paid expert help is in the dashboard, next to a failed deployment.

On the page of a failed deployment the dashboard can also ask an AI system why it failed. It is marked as AI, and the
language model (Anthropic, in the United States) gets the end of the deployment's logs, the last 100 lines with your
project's secrets removed, and the rule-based diagnosis. It can be wrong. One answer per
deployment, at most 10 a month per organization without a subscription and 50 with one; the count resets on the 1st of
the month (UTC). Agents use the rule-based `explain_failure`: they are language models themselves.

## What Figala does not do

GPUs and running AI models, edge functions, Windows containers, mailboxes and email forwarding, managing your DNS zone,
and 24/7 phone support. Figala does not buy domains for you yet.
