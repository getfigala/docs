---
description: Figala Sites is WordPress that your AI agent builds and runs: starting a site, the WordPress tool, plugins, the edge cache, email, backups and undo, and the limits.
updated: 2026-11-20
nav: Figala Sites (WordPress)
---

# Figala Sites

Figala Sites is WordPress that your AI agent builds and runs for you. You describe the site you want; the agent installs
WordPress, picks a theme, creates the pages and the menu, adds the plugins, and keeps it running, through the Figala MCP
server. Before every change it makes a backup, and one request undoes the change.

It is your own WordPress installation, on the Pro plan or a Studio or Agency pool. Updating WordPress, the themes and the
plugins is yours; minor WordPress releases and plugin and theme updates install automatically.

## Start a site

Ask your agent:

<!-- prompt -->

> Create a WordPress site on Figala for a small bakery in Vienna: a home page, a menu page with prices, opening hours and
> a contact form.

<!-- /prompt -->

Or start it yourself:

```bash
figala templates deploy wordpress
```

What you get, in about 85 seconds:

- **WordPress** from the official image, with the uploads, themes and plugins on a volume;
- **MariaDB**, with a daily backup;
- **a real cron**: WordPress's scheduled tasks run every 5 minutes, even without visitors;
- **email** through [app email](email.md): password resets and form messages leave from your domain;
- **the edge cache** for visitors who are not signed in (below);
- **private until set up**: until the installer has run, only the members of your organization can open the address.
  Then make it public with `figala protection off` (or ask the agent).

## The WordPress tool

The agent works with WP-CLI, the official command line of WordPress, through one MCP tool, `wordpress`, or the CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Each call runs in a one-off job with the site's own files and database, as the web server's user. Every WP-CLI command
works, plugins' own commands too, except the ones that could run arbitrary code or read secrets: `eval`, `eval-file`,
`shell`, `db`, `config`, `cli`, `package`, `server`, and `--exec`, `--require`. Password hashes and session tokens
are not shown.

**Plugins** from wordpress.org are checked against the plugin directory first: a closed or unknown plugin is not
installed, and one without an update for two years gets a warning. A plugin from a URL or a ZIP needs your
confirmation (`--yes` in the CLI).

## Backups and undo

Before every command that changes the site, the tool backs it up (the database tables, the plugins and the themes; the
last ten are kept). If something went wrong:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

A restore backs up the current state first, so it can be undone too. The agent asks you before it restores. Uploads
are on the volume and are not part of these backups; the volume has its own hourly backup.

## The edge cache

Pages for visitors who are not signed in are cached at Cloudflare's edge, next to the visitor:

| Measured on 2026-11-19 | From the edge | From the server |
|---|---|---|
| Home page | 72-112 ms | 252 ms |
| A post | 23-25 ms | 126-135 ms |

Signed-in users, the admin, the cart and the checkout always come from the server. When a post, a page or a menu is
saved, the site's pages are purged from the edge; the new version showed up within 4 seconds. On your own domain the
cache works the same way. Repeated attempts on `wp-login.php` and `xmlrpc.php` are slowed down at the edge.

## Security defaults

- XML-RPC is off, and the file editor in the admin is disabled.
- WP-CLI, the backups and Figala's plugin live in `wp-content/figala`, which the web server does not serve.
- Plugin and theme updates install automatically.

## Limits

- A page that is not cached (signed-in users, a shop's cart) comes from WordPress itself, with 512 MB of memory and 10
  web server workers: 126-257 ms for a small site, more with heavy plugins. An object cache made a small site slower in our measurement (147 → 194 ms), so it
  is not set up.
- A request can take at most 125 seconds and an upload at most 100 MB.
- Trying out a big change on a copy of the site first is not available yet; the backup before each change is the safety
  net.
