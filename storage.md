---
description: S3-compatible file storage on Figala, in the EU: creating a bucket, the variables, public buckets, uploads larger than 100 MB with presigned URLs, and the limits.
updated: 2026-12-27
nav: File storage
---

# File storage

A project can have up to five buckets of S3-compatible file storage (Cloudflare R2 with EU jurisdiction: the data stays
in the EU). Use it for uploads, generated files and media; the app's own disk is not for data that must survive a
deployment.

```toml
[buckets.files]
public = false
```

Or with MCP: `add_bucket`. `figala buckets` lists them; `figala buckets delete <name>` deletes one (asks first; the
files are gone for good).

## The variables

When the first bucket is created, the production environment gets its keys as references:

| Variable | Value |
|---|---|
| `S3_ENDPOINT` | the EU endpoint |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | the bucket's name |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | a key that works on this bucket only (the secret key is a secret) |
| `S3_PUBLIC_URL` | for a public bucket: `https://<bucket>--<project>--files.figala.app` |

Another bucket or environment reaches them by reference: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf, ContentType: "application/pdf" }));
```

## Public buckets

`public = true` serves every object of the bucket for reading at `https://<bucket>--<project>--files.figala.app/<key>`.
Writing always needs the key. Keep private files in a private bucket and give them out with presigned URLs.

- Turning public reading on takes up to two minutes; `public_ready` in `GET /v1/buckets/{id}` says when the address is
  connected. Turning it off closes the address within seconds.
- A file is served with the `ContentType` of its upload. Set it: an SVG, a stylesheet or a script without a type does not
  work on a web page. The dashboard sets it for you.

## Large uploads

A request to your app can carry at most 100 MB. For larger files, let the browser upload straight to the bucket with
a presigned URL that your app creates:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

The bucket accepts requests from any origin (CORS); every write must be signed, so this is safe.

## Limits

- Five buckets per project; the storage comes with the plan (free 1 GB, Pro 25 GB, Business 75 GB for the organization). At 100% no new
  bucket can be created; the existing ones keep working.
- A bucket's name cannot be changed.
- `figala export` lists the files of every bucket; you copy them with the bucket's key and any S3 tool
  ([Export and switching](export.md#what-is-in-it)).
