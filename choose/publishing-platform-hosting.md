---
description: Hosting for Ghost on servers in the EU at a fixed price. What Ghost needs, what it costs next to Ghost(Pro) and PikaPods, the configuration that runs it with its own MySQL on Figala, newsletters, backups, updates, and how to move a site.
updated: 2026-12-26
nav: Hosting for Ghost
---

# Hosting for Ghost on a European server

**Short answer.** Ghost is a publishing platform for blogs, newsletters and paid memberships, under the MIT licence. Your own copy
needs about 1 GB of memory for Ghost and its MySQL 8 database. On Figala the template starts both on servers in Germany in
about two minutes, for 12 €<!--ar--> a month, however many readers or members you have. Newsletters go out through your own
Mailgun account, because Ghost can send them only that way. Take Ghost(Pro) if nobody on your side wants to update Ghost, and
PikaPods if the lowest price matters most.

This page is written by Figala, which is independent of the Ghost Foundation. The facts about Ghost come from its documentation,
the prices from the providers' own pages, read on 25 December 2026 and listed under [Sources](sources.md#hosting-for-ghost).

## What Ghost needs

| Need | Why |
|---|---|
| 1 GB of memory | Ghost's own minimum for a server; on Figala 512 MB goes to Ghost and 512 MB to MySQL |
| MySQL 8 | the only database Ghost supports in production; PostgreSQL and MariaDB are not supported |
| A volume | pictures, themes and files are stored on the disk, outside the database |
| An SMTP server | sign-in links for members, invitations, password resets, sign-in codes for the staff |
| A Mailgun account | only for newsletters: Ghost sends them through Mailgun's API and cannot use SMTP for them |
| Its final address in `url` | Ghost builds every link from it |

## What it costs

A month, at net list price.<!--de:  Figala's price includes {afa}, with the net amount beside it.-->

| Where | Price | What to know |
|---|---|---|
| **Figala** Pro | 12 €<!--ar--> | no limit on members or staff; 2,500 sign-in and system emails; one domain of your own; hourly backups kept 14 days; you update Ghost |
| **Ghost(Pro)** Starter | $18, billed yearly | up to 1,000 members, one staff user, newsletters included; no custom themes and no paid subscriptions |
| **Ghost(Pro)** Publisher | $29, billed yearly | up to 1,000 members, 3 staff users, custom themes, paid subscriptions |
| **PikaPods** | from $3.30 | updates included; EU and US regions; nightly backups go to an S3 storage that you bring |

The price of Ghost(Pro) grows with the number of members. On Figala and on PikaPods, Mailgun bills the newsletters separately.

## Deploy it on Figala

The template is at [figala.dev/templates/blog](https://figala.dev/templates/blog). With the CLI:

```bash
npm i -g figala
figala login
figala templates deploy blog
```

Or tell your agent:

<!-- prompt -->

> Deploy the Ghost template on Figala, and give me the address.

<!-- /prompt -->

This is what the template contains, if you prefer to keep it in your own repository:

```toml
[services.blog]
type = "image"
image = "docker.io/library/ghost:6.85.1"
primary = true
port = 2368
health = "/ghost/api/admin/site/"
size = "512mb"
volume = { path = "/var/lib/ghost/content", size = "2gb" }
# Ghost waits until MySQL accepts connections.
start = "until node -e \"require('net').connect(3306,'mysql').on('connect',()=>process.exit(0)).on('error',()=>process.exit(1))\"; do sleep 2; done; exec docker-entrypoint.sh node current/index.js"

[services.blog.env]
url = "${{blog.PUBLIC_URL}}"
database__client = "mysql"
database__connection__host = "mysql"
database__connection__port = "3306"
database__connection__user = "ghost"
database__connection__password = "${{mysql.MYSQL_PASSWORD}}"
database__connection__database = "ghost"
mail__transport = "SMTP"
mail__from = "${{mail.SMTP_FROM}}"
# Every email leaves from the address above.
hostSettings__managedEmail__enabled = "true"
mail__options__host = "${{mail.SMTP_HOST}}"
mail__options__port = "${{mail.SMTP_PORT}}"
mail__options__secure = "true"
mail__options__auth__user = "${{mail.SMTP_USER}}"
mail__options__auth__pass = "${{mail.SMTP_PASSWORD}}"

[services.mysql]
type = "worker"
image = "docker.io/library/mysql:8.4.13"
port = 3306
size = "512mb"
volume = { path = "/var/lib/mysql", size = "2gb" }

[services.mysql.env]
MYSQL_DATABASE = "ghost"
MYSQL_USER = "ghost"
MYSQL_PASSWORD = { generate = "secret" }
MYSQL_ROOT_PASSWORD = { generate = "secret" }

[mail]
smtp = true
```

The database has no public address, and its passwords are generated once and stay the same at every deployment. We deployed this
twice on 25 December 2026: Ghost answered after 109 and 115 seconds, with its tables created.

Then:

1. Open `/ghost` at the address and create the owner account. **Until you open the site to everybody, only your Figala
   organization can see it**, so nobody else can take the owner account first.
2. Delete the sample post "Coming soon".
3. Make the address public on the page of the project, or with `figala protection off`.

When you sign in from a new browser, Ghost sends you a code by email. It arrives through Figala, with nothing to set up.

### Your own domain

1. Add it with `figala domains add blog.example.com`, and set the record it prints.
2. When it is active, tell Ghost its new address:

   ```bash
   figala env set url=https://blog.example.com --plain --service blog
   figala redeploy --service blog
   ```

3. If you keep a `figala.toml`, write the same address into it, `url = "https://blog.example.com"`. A value in the file wins at the
   next `figala deploy`, and `${{blog.PUBLIC_URL}}` is always the `figala.app` address.

Do this before you publish: Ghost writes the address into every link and into the emails.

### Emails from your own domain

A new site sends its emails from a shared address, `<name>@apps.figala.app`, at most 50 a day and 200 a month. That is enough to set
it up. Before you invite readers, add your domain as a sender too:

```bash
figala mail domains add example.com
```

Set the records it prints. When they are active, run `figala redeploy --service blog`: the emails now leave from
`noreply@example.com`, up to 2,500 a month on Pro. [App email](../email.md) has the details.

## Newsletters

Ghost sends newsletters only through Mailgun. Open an account there and enter the region, the domain and the key in the email
settings of Ghost. Ghost knows Mailgun's US and EU regions; choose the one where you added your domain at Mailgun.

Newsletters need [your own domain as a sender](#emails-from-your-own-domain) first: mail servers refuse a newsletter that comes
through your Mailgun account but names `apps.figala.app` as its sender. To choose the sender of each newsletter in Ghost, such as
`anna@example.com`, allow your domain there:

```bash
figala env set hostSettings__managedEmail__sendingDomain=example.com --plain --service blog
figala redeploy --service blog
```

Without Mailgun you can still publish, collect members and take payments through Stripe. Only the posts are not sent by email.

## Backups

On Pro both volumes are backed up every hour, encrypted, and the backups are kept for 14 days. If a server is lost, Figala brings
the volumes back on another one from the latest backup.

**You cannot go back to an earlier hour yourself.** Figala's own Postgres can do that; a volume, and so the MySQL of Ghost, cannot
yet. Take a copy of your own before every update and every larger change:

- In Ghost: Settings, Advanced, Import/Export, Export, All data. The file holds the posts, the settings, the members and the themes.
- `figala export --download backup` saves the whole project, with the pictures and the files of the database.

## Move an existing site

We moved a test site with posts, pictures and members this way. The order matters.

1. **Export.** In the old Ghost: Settings, Advanced, Import/Export, Export, All data. You get one zip file with `export.json`,
   `members.csv`, `routes.yaml`, `redirects.yaml` and the themes. Ghost(Pro) can add the pictures to it. From your own server, zip
   the folder yourself:

   ```bash
   cd /var/www/ghost/content
   zip -r images.zip images
   ```

2. **Posts.** In the new Ghost: Import/Export, Universal import, and choose `export.json`. It also brings the title and the settings
   of the old site.
3. **Routes, redirects and the theme**, if you changed them: the first two under Settings, Labs, the theme under Settings, Theme.
4. **Pictures.** Import `images.zip` the same way as the posts. `images` has to be the only folder at the top of the zip file. Keep
   it apart from the posts: when we put `export.json` and the pictures into one zip file, Ghost stored them under a different
   address. One upload can be 100 MB at most, so split a larger folder into several zip files.
5. **Members.** If you have paying members, first connect the new Ghost to the same Stripe account as the old one. Then open Members,
   Import members, and choose `members.csv`.
6. **Check** a few posts with pictures, and delete the second "Coming soon".
7. **The domain last:** move the DNS record when the new site is complete, and set `url` and the sender as described above. Then
   connect Mailgun.

## When Figala is not the right place

- **You want somebody else to update Ghost.** There is a new version almost every week. Ghost(Pro) and PikaPods install it for you;
  on Figala you change the version and deploy.
- **You want newsletters without a second account.** Ghost(Pro) includes them.
- **You look for the lowest price.** PikaPods is cheaper, if you bring the storage for the backups.
- **You want the social web (ActivityPub) or Ghost's own web analytics.** Both need more than Ghost and MySQL: extra routes to
  another service, and a Tinybird account. The template sets up neither.
- **No American company may be involved.** On Figala the traffic goes through Cloudflare, and Mailgun is American too.

## Questions

### Is the free plan enough?

No. Ghost and MySQL are two services with two volumes, and the free plan runs one app. The template needs Pro.

### How do I update Ghost?

Take a copy as described under [Backups](#backups). Then save
[the file of the template](https://github.com/getfigala/templates/blob/main/blog/figala.toml) as `figala.toml` in an empty
folder, change the version in `image`, write your own domain into `url` if you have one, and run `figala deploy` with
`--project` and the name of your project. The posts, the pictures and the generated passwords stay. Ghost updates its tables
when it starts. Read the breaking changes before a new major version.

### Does the price change when a post goes viral?

No. Pro includes 500 GB of traffic a month, and there is no bill for more. You get a notice at 80%.

---

Ghost is a trademark of Ghost Foundation - https://ghost.org. Figala is not affiliated with the Ghost Foundation, and not sponsored
or approved by it.
