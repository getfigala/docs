---
description: Pull request previews on Figala: an environment with its own address and database for every pull request, protection, forks, sleeping and the limits.
updated: 2026-11-20
nav: Previews
---

# Previews

With a connected GitHub repository, every pull request gets its own environment: the services built from the pull
request's head, with their own address and, if production has a database, an empty database of their own. When the pull
request is closed, the preview and its database are deleted. Previews are in Pro, Business, Studio and Agency.

| What | Value |
|---|---|
| Environment name | `pr-<number>` |
| Address | `<service>--<project>--pr-<number>.figala.app` |
| Size | 384 MB of memory for the app, 128 MB for the database |
| Awake at the same time | Pro 1 per project, Business 3; Studio 2 and Agency 5 across the organization |
| Sleep | after 24 hours without a request; the first request wakes it |

The pull request gets one comment that is updated with the address and the state, a check, and a GitHub deployment.

## Configuration

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: the preview's database starts `empty`; run your migrations and seed in `predeploy`. Copying production
  data into a preview is not available yet.
- `protection`: who can open a preview. `none` (anyone with the address), `figala-login` (members of the organization,
  after signing in), or `password` (set the password with `figala previews protect <pr> password --stdin`, never in the
  file).

## Variables

A preview gets the variables of the organization, the project and its own environment, never those of production.
Set preview-only values with `--scope environment --env pr-12`, or at project scope for every preview.

## Pull requests from forks

Nothing from a fork builds until an owner or admin approves it: `figala previews approve <pr>`, the `approve_preview`
tool (a person confirms), or a `/figala approve` comment from a GitHub account linked to such a user. Every new commit
needs a new approval. A fork's preview gets no secrets of the organization or the project.

## Commands

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

With MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Preview databases are not
backed up.
