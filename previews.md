---
description: Pull request previews on Figala: an environment with its own address and database for every pull request, protection, forks, sleeping and the limits.
updated: 2026-12-31
nav: Previews
---

# Previews

With a connected GitHub repository, every pull request gets its own environment: the services built from the pull
request's head, with their own address and, if production has a database, an empty database of their own. When the pull
request is closed, the preview and its database are deleted. Previews are in Pro and Business.

| What | Value |
|---|---|
| Environment name | `pr-<number>` |
| Address | `<service>--<project>--pr-<number>.figala.app` |
| Size | 384 MB of memory for the app, 128 MB for the database |
| Awake at the same time | Pro 1 per project, Business 3 across the organization |
| Sleep | after 24 hours without a request; the first request wakes it |

The pull request gets one comment that is updated with the address and the state, a check, and a GitHub deployment.

On the Free plan there is no preview: the first pull request of the project gets one comment that says so. After you
change the project to Pro or Business, the five most recently updated open pull requests get their previews without a new
commit; the others get theirs with their next commit.

## The pull request's own `figala.toml`

The preview is built with the `figala.toml` at the head of the pull request, so a change to the file is visible before
the merge:

- A new service in the file runs in the preview; production does not change until the merge.
- Settings such as `start`, `predeploy`, `health` and `port` come from the file.
- The first database of the project is created in the preview too.
- If production would refuse the file after the merge (an unknown key, a second database, more than the plan allows), the
  preview is not built, and the comment shows the reason with the line. Fix the file and push again.
- The comment lists what the merge changes in production.

These parts stay out of a preview, and the comment names them: file storage (a preview has no access to the files of
production), services that run from a ready image, volumes, databases shared from another project, app email that is not
turned on in production, and every variable that refers to one of these.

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

A preview gets the variables of the organization, the project and its own environment, never those of production. It also
gets the values written in the pull request's `figala.toml`; a `{ generate = "secret" }` gets its own value, different from
production, and keeps it for the life of the preview. Set preview-only values with `--scope environment --env pr-12`, or
at project scope for every preview.

## Pull requests from forks

Nothing from a fork builds until an owner or admin approves it: `figala previews approve <pr>`, the `approve_preview`
tool (a person confirms), or a `/figala approve` comment from a GitHub account linked to such a user. Every new commit
needs a new approval. A fork's preview gets no secrets of the
organization or the project, and no key to its file storage.

## Commands

```bash
figala previews                 # the previews, their state, and why one was not built
figala previews sleep 12        # asks first
figala previews wake 12
```

With MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Preview databases are not
backed up.
