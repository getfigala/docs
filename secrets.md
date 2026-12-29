---
description: How Figala stores secrets. Encryption of variables, who can read a value, where it is masked and where it is not, builds, previews, agents, rotation after a leak, export and deletion.
updated: 2026-12-29
nav: How secrets are handled
---

# How secrets are handled

A secret is a value your app needs and nobody else should see: an API key, a password, a signing key. On Figala it is a
[variable](variables.md), and every new variable is a secret unless its name has a public prefix. This page says where the
value is stored, who can read it, and what to do when one leaks.

## Where a value is stored

| Place | How |
|---|---|
| The platform's database | Encrypted with AES-256-GCM. Every value has a data key of its own, and that key is wrapped by a master key (envelope encryption). The encrypted value is bound to its row: copied to another one, it cannot be decrypted |
| Backups of that database | The same encrypted values. The master key is in neither the database nor its backups |
| The cluster | While the app runs, its variables are in a Kubernetes Secret in the project's own namespace, and the cluster stores Secrets encrypted |
| Your app | Environment variables of the process, in plain text, as every app expects them |
| Past deployments | Each deployment keeps an encrypted copy of the values it ran with, so that a rollback starts the app as it was |

The master key is held by Figala. There is no customer-managed key: for data that Figala must not be able to read, encrypt it
in the browser or on your own side, with a key you never store here.
[Who runs Figala](https://figala.dev/trust) explains what that means.

## Who can read a value

| Who | What they get |
|---|---|
| Listing variables: the dashboard, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | The names. The value of a secret is `null` for everyone, owners included |
| `figala run`, `figala db connect` | The values, for one local command or connection. It needs an owner or admin, or a token with the `admin` scope, and every use is in the audit log |
| `figala export` | The values, in `variables.json` and `env/`. Only owners and admins can start it, and every download is in the audit log |
| Your agent through MCP | Never a value. No tool returns one, so it cannot end up in a conversation |
| Your app | Its own variables. Another project cannot reach them |
| Figala's staff | The internal admin has no view of values |

Changes are in the audit log with the names of the variables, without the values.

## Where values are masked, and where they are not

Known secret values are replaced with `[redacted]` in:

- the build log,
- the log of a migration and of a one-off job (`figala job`),
- the excerpt that goes to the AI explanation of a failed deployment. There, common key formats, passwords inside URLs and
  e-mail addresses are removed too, even if they were never set as a variable.

**The runtime log is not masked.** What your app prints while it runs is stored as it is. Do not print tokens, whole request
headers or the environment.

Values shorter than 4 characters are not masked anywhere: masking them would make the log unreadable.

## Secrets in a build

- A build gets only the variables marked for build time (`--build`) and those with a public prefix.
- The value reaches the build as a mounted secret file, so it is not written into a layer of the image. A build step of your
  own can still copy it into a file: do not do that.
- `NEXT_PUBLIC_`, `VITE_` and the other [public prefixes](variables.md#public-prefixes-and-build-time) are for values the
  browser gets. Anything with such a name is public.

## Previews

A preview gets the variables of the organization, the project and its own environment, never those of production. A preview
of a pull request from a fork gets no secrets of the organization or the project, and it is not built until an owner or
admin approves it ([Previews](previews.md)).

## Setting a secret safely

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

For a value nobody has to know, let Figala create it. In `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Do not commit secrets: `figala deploy` leaves `.env` files out of the upload.

## When a secret leaks

1. **Create the new key** at the service that issued it.
2. **Set it:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Redeploy:** `figala redeploy`. Running instances keep the old value until then.
4. **Revoke the old key** at the service that issued it. This step stops the misuse. A rollback to an older deployment brings
   back the value that deployment ran with, so an old key must not work any more.
5. **Look at the audit log** in the dashboard for `variables.reveal` and `variables.update`.

What can be replaced on Figala:

| Credential | How |
|---|---|
| API token (`fgl_…`) | Revoke it in the dashboard and create a new one. Tokens expire after at most 365 days, and only a hash of them is stored |
| SMTP credential | `figala mail smtp revoke <id>`, then `figala mail smtp create` |
| Keys of a bucket | `POST /v1/buckets/{id}/keys`, or the bucket's page in the dashboard |
| A generated secret | `figala env set SESSION_SECRET --stdin` with a new value |
| Password of a database | Not available yet. Access from the internet is off by default, and `figala db public off` closes it at once; inside the cluster only a project you [share it](databases.md#share-with-another-project) with can reach the database, with a login of its own that ends with the share |

## Export and deletion

An export contains every secret, because the project is yours; its parts are encrypted at rest and downloaded through links
that work for one hour ([Export and switching](export.md)).

When a project is deleted, its variables are kept encrypted for 7 days, so that it can be restored, and are then deleted
permanently.

## Reporting a problem

If a secret shows up where this page says it cannot, tell us: [Security](security.md).
