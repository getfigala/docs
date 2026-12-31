---
description: Environment variables on Figala: secrets by default, public prefixes, build-time values, scopes, references to databases and other services, generated secrets, and the automatic variables.
updated: 2026-12-29
nav: Variables and secrets
---

# Variables and secrets

Configuration that is not code goes into variables: keys, passwords, addresses, feature flags. A new variable is a
**secret** unless its name has a public prefix: a secret's value is encrypted, masked in the build log, and does not come
back when you list the variables. [How secrets are handled](secrets.md) says who can still read one, and what to do when one
leaks.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

With MCP: `set_env` and `get_env`. A change takes effect on the next deployment; `figala redeploy` deploys the live
version again without a build.

## Public prefixes and build time

Names that start with `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` or `GATSBY_`
are not secret and are also given to the build, because the framework puts them into the code the browser gets.
Changing one needs a new build (`figala deploy`, or a push). Any other variable can be made available to the build with
`--build`.

`figala deploy` leaves every `.env` file on your machine. It names the variables with a public prefix that the files have and
Figala does not, so you can set them before the page is built without them.

### In a Dockerfile

A Dockerfile has to ask for a build-time variable. One with a public prefix arrives as a build argument; every other one is
a secret mount, so its value does not stay in the image.

```dockerfile
ARG VITE_API_URL
RUN npm run build
RUN --mount=type=secret,id=SENTRY_AUTH_TOKEN,env=SENTRY_AUTH_TOKEN npm run upload-sourcemaps
```

## Scopes

A variable belongs to a service (the default), an environment, a project or the organization (`--scope`). The narrower
one wins: a service's value overrides the environment's, which overrides the project's.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## References

A value can point at another resource of the same environment with `${{name.KEY}}`. It is resolved at each deployment,
so it always has the current value; a reference to a secret is a secret itself.

| Reference | Value |
|---|---|
| `${{db.DATABASE_URL}}` | the database `db` ([Databases](databases.md#the-variables-the-app-gets) lists every key) |
| `${{api.PRIVATE_URL}}` | `http://api`: the service `api` inside the project's network |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: the public address of `web` |
| `${{files.S3_BUCKET}}` | the bucket `files` and its `S3_*` keys ([File storage](storage.md)) |
| `${{mail.SMTP_URL}}` | app email with the service's own SMTP credential ([App email](email.md)) |

An unknown reference stops the deployment before the build starts (`build.variables_unresolved`, with the name of the
reference); the previous version keeps running.

## In figala.toml

Non-secret values and references can live in the file; secrets never do.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` creates a random secret (64 hex characters) on the first deploy and keeps it afterwards: the
templates use it for session and encryption keys.

## Automatic variables

Every service gets these; the names are reserved, as is every name that starts with `FIGALA_`.

| Variable | Value |
|---|---|
| `PORT` | the port the app must listen on, on `0.0.0.0`: the service's `port`, else the port the image exposes (`EXPOSE`), else 3000; when the app's log names another port, [Figala follows it](frameworks/README.md#ports) |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `prod` in production, or the preview's name (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | the id of the running deployment |
| `FIGALA_PUBLIC_URL` | the service's public address, if it has one |

## Local development

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` does not write secrets to disk, and it reaches the database through a local tunnel.
