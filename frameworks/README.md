---
description: Deploy apps built with Next.js, Nuxt, React Router, SvelteKit, Astro, Nitro, Express, FastAPI, Django, Flask, Laravel or Go on Figala, static sites, bots and monorepos; each guide was checked with the framework's current version.
updated: 2026-12-30
---

# Frameworks

How to deploy an app on Figala, by framework. Every guide was checked on Figala with the framework's current version, and its
`figala.toml` is the one we ran.

## JavaScript and TypeScript

| Framework | Guide | Template |
|---|---|---|
| Next.js | [Guide](nextjs.md) | `nextjs` (with Drizzle and PostgreSQL) |
| Nuxt | [Guide](nuxt.md) | `nuxt` |
| React Router (framework mode) | [Guide](react-router.md) | `react-router` |
| Nitro | [Guide](nitro.md) | `nitro` |
| Astro (server rendering) | [Guide](astro.md) | `astro` |
| SvelteKit | [Guide](sveltekit.md) | `sveltekit` |
| Express, Fastify, Hono | [Guide](express.md) | `express` (with PostgreSQL) |

## Python, PHP and Go

| Framework | Guide | Template |
|---|---|---|
| FastAPI | [Guide](fastapi.md) | `fastapi` (with PostgreSQL) |
| Django | [Guide](django.md) | `django` (with PostgreSQL) |
| Flask | [Guide](flask.md) | `flask` (with PostgreSQL) |
| Laravel | [Guide](laravel.md) | `laravel` (with PostgreSQL) |
| Go (`net/http`) | [Guide](go.md) | `go` (with PostgreSQL) |

### Python without a start command

When neither `figala.toml` nor a `Procfile` gives a start command, Figala looks for the app in the usual files (`main.py`, `app.py`,
`app/main.py`, `server.py` and similar) and starts it on `PORT` and `0.0.0.0`. The build log says which command it chose.

| In your dependencies | It starts |
|---|---|
| FastAPI with uvicorn (or `fastapi[standard]`) | `uvicorn <file>:<variable>` |
| Flask or Dash with gunicorn | `gunicorn <file>:<variable>` |
| Flask or Dash alone | the file itself, with Flask's development server and debug mode off; add gunicorn for production |
| Django without gunicorn | the migrations, then Django's development server; add gunicorn for production |
| Streamlit | `streamlit run <file>` |
| Gradio | `python <file>` |

A `start` in `figala.toml` always wins.

## Static sites

Figala finds the folder of the built site and serves it; `figala.toml` needs no `start`. The build log names the folder.

| Tool | Served folder |
|---|---|
| Vite, Create React App, Astro without a server adapter, Next.js with `output: 'export'` | the build's output folder |
| Angular | `dist/<project>/browser` |
| Docusaurus, SvelteKit with `adapter-static` | `build` |
| VitePress, VuePress | `docs/.vitepress/dist`, `docs/.vuepress/dist` (by the folder in the build script) |
| Gatsby, Hexo | `public` |
| Eleventy | `_site` |
| Nuxt with `nuxt generate` as the build script | `.output/public` |
| Plain HTML | the folder itself |

- **A folder of your own** in the tool's config is recognised. For another tool, set the variable `RAILPACK_SPA_OUTPUT_DIR` to the folder.
- **A `start` script that runs a development or preview server** (`vite`, `ng serve`, `docusaurus start`), and `next start` with
  `output: 'export'`, are not used: the built site is served instead. A `start` in `figala.toml` always wins, so leave it out for a static site.
- **Not found pages:** `404.html` of the built site is served with the status 404 (Docusaurus, VitePress, Gatsby, Eleventy, Hexo). A
  single-page app answers every path with its `index.html`.

## Node.js without a start script

Without a `start` script, the `main` file or `index.js` runs. If neither is there, Figala starts `server.js`, `app.js`, `main.js` or `bot.js` (also
in `src/`). A TypeScript project runs what `tsc` built, for example `dist/index.js` from `src/index.ts`; if the build does not compile it and `tsx` is
in `package.json`, `tsx` runs the source. Astro with `@astrojs/node`, SvelteKit with `adapter-node` or `adapter-auto`, Angular with server rendering and TanStack Start run their
built server.

## Bots and background workers

A Discord or Telegram bot, or a queue consumer, answers no HTTP requests, so it is a worker. As a web service it would wait for a port
that never opens, and the deployment would fail.

```toml
[services.bot]
type = "worker"
start = "node bot.js"
```

A worker runs all the time and needs the Pro plan. The type of an existing service cannot be changed: give the worker a new name. A bot
that receives its messages through a webhook is a normal web service, and it also runs on the free plan.

## Monorepo

An app that uses other packages of the repository is built from the root of the repository, so its `figala.toml` names the app instead of
setting `root`:

```toml
[services.web]
primary = true
build = "npm run build -w apps/web"
start = "npm start -w apps/web"
```

With pnpm it is `pnpm --filter web build` and `pnpm --filter web start`. Two apps of one repository are two services with their own `build` and
`start`. An app in a folder that needs nothing from outside it can use `root = "apps/web"` alone.

## Ruby, Java, PHP, Elixir and other languages

Figala builds with Railpack, which also detects other PHP apps, Ruby, Java, Kotlin, .NET, Rust, Elixir and Deno projects, and it builds any
`Dockerfile`. The app has to listen on `0.0.0.0`, best on the port in `PORT`. A `.dockerignore` counts in a build without a `Dockerfile` too, except
one that leaves out everything (`*`) and lists the few files a Dockerfile copies.

### Which version the build uses

The build log says which version it chose and where it read it.

| Language | It reads | Without it |
|---|---|---|
| Node.js | `.nvmrc`, `.node-version`, `engines` in `package.json`; a range such as `>=18` gets 24 when it allows it | 24 |
| Python | `.python-version`, `requires-python` when there is no `requirements.txt` | 3.13 |
| PHP | `php` under `require` in `composer.json`, and what the packages in `composer.lock` need: 8.2 to 8.6 | 8.4 |
| Ruby | `.ruby-version`, the `ruby` line of the `Gemfile` | 3.4 |
| Java, Kotlin | `.java-version`, `.sdkmanrc`, `system.properties`, the Maven or Gradle files | 21 |
| Elixir | `.elixir-version`, `mix.exs` | 1.18 |
| Go | `go.mod` | 1.25 |
| Rust | `rust-toolchain.toml`, `rust-version` in `Cargo.toml` | 1.100 |

A Python project needs a `requirements.txt`, a `Pipfile` or a `pyproject.toml`; a `uv.lock`, `poetry.lock` or `pdm.lock` is followed when it is
there.

### Ruby on Rails

Rails runs in production mode, writes its log to `figala logs` and serves its own assets. It needs one secret: set `RAILS_MASTER_KEY` to the
content of `config/master.key` (Git leaves that file out), or `SECRET_KEY_BASE` if the app keeps nothing in the credentials.

```toml
[services.web]
primary = true
predeploy = "bundle exec rails db:prepare"
health = "/up"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
SECRET_KEY_BASE = { generate = "secret" }

[databases.db]
engine = "postgres"
```

### Java and Kotlin

Maven, Gradle and their wrappers work, also in a project with several modules. Without `gradle-wrapper.jar` the build uses the Gradle version in
`gradle-wrapper.properties`, or Gradle 8 (9 for Java 25). After the build Figala looks for the program: a jar with a
`Main-Class` (Spring Boot, the shade or shadow plugin), a Quarkus app, or the script of Gradle's `application` plugin. The build log names it. The
app gets the port as `server.port` too, so Spring Boot needs no setting. The heap takes up to 60% of the memory of the service. Set
`RAILPACK_JDK_VERSION` with the build-time flag for another JDK.

### PHP without Laravel

A folder named `public`, `web`, `webroot`, `public_html`, `htdocs`, `www` or `docroot` with an `index.php` is the web root; otherwise it is the folder of
the project. Set `RAILPACK_PHP_ROOT_DIR` for another one. The extensions come from `composer.json` and from what the packages in `composer.lock`
ask for. The database driver comes along when the project has a `DATABASE_URL`, or when the code calls `mysqli` or `pg_connect`. For another
extension set `RAILPACK_PHP_EXTENSIONS=redis,gd`.

Composer plugins run in the build when `composer.json` names them under `config.allow-plugins`: `composer/installers` puts WordPress plugins and
Drupal modules in their folders, and Drupal and TYPO3 write their `index.php` into the web root that `composer.json` gives. If a plugin is missing
from `allow-plugins`, none of them run, and the build log names it.

### Symfony

The build runs `assets:install`, `importmap:install` and `asset-map:compile` (with `sass:build` or `tailwind:build` before it) when the app has them,
and `npm run build` for Webpack Encore. The app runs with `APP_ENV=prod`, runs its Doctrine migrations at the start, and trusts the proxy in front of it,
so links start with `https://`. `figala deploy` does not send any `.env` file, so set the values that your `.env` gives the app:

```toml
[services.web]
primary = true

[services.web.env]
APP_SECRET = { generate = "secret" }
DATABASE_URL = "${{db.DATABASE_URL}}?serverVersion=18&charset=utf8"

[databases.db]
engine = "postgres"
```

### Elixir and Deno

A Phoenix app runs its release with the web server on and `PHX_HOST` set to its Figala address; after you connect your own domain, set
`PHX_HOST` to that. It needs `SECRET_KEY_BASE`. The lines that `fly launch` writes into `rel/env.sh.eex` stay out of the build, because they
only work on Fly.io.

A Deno app runs the `build` task if there is one, and then the `start` task, unless that one watches the files; without a `start` task it
runs `main.ts`.

## Ports

An app with a fixed port works too. Without a `port` in `figala.toml`, Figala takes the port from the image (`EXPOSE`, also the one of the base
image, so `FROM nginx` needs no line of its own), then from the app's own log: when the app says `listening on port 8080`, the traffic goes to
8080 after about 20 seconds, and later deployments start there.

## Deploy

Deploy an app from its folder with `npx figala@latest deploy`, or start from the template with
`figala templates deploy <template> --repo <name>`: it creates a repository in your GitHub account and deploys it.

An AI agent with nothing but `https://figala.dev/agents.md` deployed a Next.js, a Nuxt, a React Router, a Nitro and an Astro app in 4 to 9
minutes each on 2026-11-19 (286 to 508 seconds); the person only opened the sign-in link, and answered one or two questions for two of
the apps.
