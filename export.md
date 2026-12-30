---
description: Export a Figala project and switch to another provider, your own infrastructure or leave with erasure (EU Data Act): the export's contents and formats, the restore commands, the switching steps, the known restrictions and the open interfaces.
updated: 2026-12-16
nav: Export and switching
---

# Export and switching

Everything you run on Figala can be taken out, free of charge, at any time and without notice. This page is the exit plan
under the EU Data Act (Regulation (EU) 2023/2854, Articles 25 and 26): the procedure, the tools, the formats, the known
restrictions and how to estimate the time. The contractual side is in the [Switching and Export Terms](/legal/switching).

## Start an export

One export contains the whole project: every database, volume, variable, the settings and the last uploaded source.

| Where | How |
|---|---|
| Dashboard | the project's Settings, Export |
| CLI | `figala export --download ./export` (waits, then saves every part into the folder) |
| API | `POST /v1/projects/{id}/export`, then `GET /v1/exports/{id}` until `status` is `ready` |
| MCP | `export_project` |

Only owners and admins can start an export, because it contains every secret. The parts are assembled from fresh snapshots
and stay downloadable for 7 days. `GET /v1/exports/{id}` gives a signed link for each finished part, valid for one hour;
every request gives new links and is recorded in the audit log.

## What is in it

| Path in the export | Content | Format and standard | Restore |
|---|---|---|---|
| `figala.toml` | services, databases, volumes, file storage, app e-mail settings | TOML 1.0; the schema is in [figala.toml](/docs/figala-toml) | read by `figala deploy`, or translate it to your new platform's config |
| `variables.json` | the variables of every scope, with the secrets | JSON (RFC 8259) | import into the new platform's secret store |
| `env/<service>.env` | the resolved runtime variables of each service | dotenv (`KEY=value`, one per line) | `--env-file` in Docker, or source it |
| `databases/<name>.dump` | Postgres database | Postgres custom-format dump | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | MariaDB database | SQL dump, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | Valkey database | RDB file (Valkey and Redis) | put it into the data directory as `dump.rdb` before starting |
| `volumes/<name>.tar.gz` | a volume | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (as root, owners and permissions are kept) |
| `file-storage/<bucket>.json` | the list of objects in each bucket | JSON | copy the objects with the bucket's S3 key (below) |
| `source/` | the last uploaded source of each service | the files as uploaded | build it on the new platform; code from GitHub stays in your repository |
| `manifest.json`, `README.md` | the parts with their sizes, the steps above | JSON, Markdown | |

The objects of the file storage are not copied into the export: they stay in the bucket until the account is deleted, and
you copy them directly with any S3 tool. Get the bucket's key with `GET /v1/buckets/{id}/credentials`, then for example:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## What else you can take

| Data | How |
|---|---|
| Container image of the running version | on request, free of charge: write to support@figala.dev with the project and the service. You get an OCI image archive (OCI Image Format Specification), loadable with `docker load`, `podman load` or `skopeo copy oci-archive:...` |
| App, build and deployment logs | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (within the plan's retention) |
| Deployment history, usage, domains, members and roles, notification settings, audit log | the API, as JSON ([API](/docs/api)) |
| App e-mail delivery log and suppression list | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Invoices | PDF, on the Billing page |

Not exportable, because they concern only the platform's internal functioning: the internal logs and metrics of the
platform's own components, the configuration of our infrastructure, our abuse detection rules and our software. The private
keys that sign your app e-mail stay with us; the new provider creates its own.

## Switching or leaving

Use the switching option of the cancellation form (Billing, End contracts here), or
`POST /v1/orgs/{org}/cancellations` with `switching`, or write to legal@figala.dev. It works for the whole subscription or
for one project.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | What happens |
|---|---|
| `provider` | switch to another provider: the notice period (the rest of the paid cycle, at most two months, also for annual billing), then the transition you chose (0-30 days) at the usual fee |
| `on_premises` | move to your own infrastructure: the same as `provider` |
| `erase` | leave without switching: the contract ends at the end of the notice period, and the data is erased right after it (it can be restored on request for 7 days); with `scope: subscription` this is the data of every paid project of the organization, also of one that is already stopped; `keep_data: true` keeps it downloadable for 76 days instead |

During the switch:

- **The switch is complete:** `POST /v1/orgs/{org}/cancellations/{id}/completed`, or the button on the Billing page. The
  contract then ends as soon as possible: at the end of the notice period, or about one hour later if that has passed.
- **Not completed:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. The contract continues at the usual fee until
  you send a new switching notice; nothing stops and nothing is erased. Write to support@figala.dev about what got stuck.
- **More time:** `POST /v1/orgs/{org}/cancellations/{id}/transition` with `ends_at`. It can be extended once, by up to 12
  months, and shortened to the end of the notice period, until one hour before the end.
- Without a message the switch counts as completed at the end of the transition; we ask you by e-mail seven days before.

After the end, fees already paid for the time after the end are refunded with a credit note. A switched project does not
return to the free plan unless you set `stay_free: true`; it stops, and its data can be exported for 76 days. After that the
data is erased; it can be restored on request for 7 more days, then it is erased permanently, including the backups, and we
confirm this by e-mail. Invoices are kept as the law requires.

## The procedure

1. **Prepare the target.** Create the services, databases and buckets on the new platform; `figala.toml` lists what you need.
2. **Trial export.** Run one export early: `manifest.json` shows the size of every part and the export shows how long it took.
   This is your time estimate for the final run.
3. **Set up e-mail first.** App e-mail stops when your domain's records no longer point to us: set up the new sender before
   you move the domain.
4. **Stop writes, final export.** An export is a snapshot: what your app writes after it is not in it. Put the app into
   maintenance mode or scale it to zero (`figala scale 0 --service <service>`), then export again.
5. **Restore** with the commands in the table above, and copy the file storage.
6. **Move the domains.** Lower the DNS record's TTL a day before; resolvers may use the old address until the old TTL expires.
7. **Tell us** that the switch is complete.

## Estimating the time

The time is mostly the size of the data divided by the speed of the slowest link: our export, your download, and the
restore on the target. The export's `manifest.json` gives the size of every part, and a trial export gives the duration on
our side (`started_at` and `finished_at` of `GET /v1/exports/{id}`). Postgres restore time depends on the indexes; `pg_restore --jobs=<n>` restores tables in parallel. For a large
file storage, copying the objects directly from the bucket with `rclone copy --transfers=<n>` is the fastest way.

## Deleting a project and restoring it

Deleting a project (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) stops its apps at once and removes
its public addresses, its custom domains, its app e-mail domains and its SMTP credentials. Its volumes, databases, file
storage, variables, images and backups are kept for 7 days, and the project can be restored:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

The restored project has the data it had at the deletion, and its apps start again. Add its custom domains again
(`figala domains add <host>`; they stay reserved for your organization for 30 days), and its app e-mail domains and SMTP
credentials too. A paid project stays paid if its paid period has not ended; otherwise it returns to the free plan if it
fits, or stays stopped until you order a plan again.

After 7 days the project is deleted permanently, including its backups. To erase it at once, without the 7 days:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`), or for a project already
deleted `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). Its namespace, volumes and
databases go within minutes, its file storage and backups within an hour, its images within a day. This cannot be undone.

A deleted service can be restored for 7 days too, with its volume and its address: `figala services deleted`, then
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Open interfaces and standards

| Interface | Specification |
|---|---|
| REST API | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | the PostgreSQL frontend/backend protocol, standard clients and `pg_dump` |
| MariaDB | the MariaDB client/server protocol, standard clients |
| File storage | the Amazon S3 API (the subset supported by Cloudflare R2) |
| App e-mail | SMTP (RFC 5321) with TLS |
| Container images | OCI Image Format and Distribution Specifications |
| Data files | JSON (RFC 8259), TOML 1.0, tar and gzip (RFC 1952), dotenv |

All of them are open and free of charge, for you and for the provider you switch to.
