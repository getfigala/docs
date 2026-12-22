---
description: S3-compatibele bestandsopslag op Figala, in de EU: een bucket aanmaken, de variabelen, publieke buckets, uploads groter dan 100 MB met presigned URL's, en de limieten.
nav: Bestandsopslag
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Bestandsopslag

Een project kan maximaal vijf buckets S3-compatibele bestandsopslag hebben (Cloudflare R2 met EU-jurisdictie: de data blijft
in de EU). Gebruik het voor uploads, gegenereerde bestanden en media; de eigen schijf van de app is niet bedoeld voor data die een
deployment moet overleven.

```toml
[buckets.files]
public = false
```

Of met MCP: `add_bucket`. `figala buckets` toont ze; `figala buckets delete <name>` verwijdert er een (vraagt eerst om bevestiging; de
bestanden zijn definitief weg).

## De variabelen

Wanneer de eerste bucket wordt aangemaakt, krijgt de productieomgeving de sleutels ervan als referenties:

| Variabele | Waarde |
|---|---|
| `S3_ENDPOINT` | het EU-endpoint |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | de naam van de bucket |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | een sleutel die alleen voor deze bucket werkt (de geheime sleutel is een secret) |
| `S3_PUBLIC_URL` | voor een publieke bucket: `https://<bucket>--<project>--files.figala.app` |

Een andere bucket of omgeving bereikt ze via een referentie: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Publieke buckets

`public = true` maakt elk object van de bucket leesbaar via `https://<bucket>--<project>--files.figala.app/<key>`.
Schrijven vereist altijd de sleutel. Bewaar privébestanden in een privébucket en deel ze uit met presigned URL's.

## Grote uploads

Een request naar je app kan maximaal 100 MB bevatten. Laat de browser grotere bestanden rechtstreeks naar de bucket uploaden met
een presigned URL die je app aanmaakt:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

De bucket accepteert requests van elke origin (CORS); elke schrijfactie moet ondertekend zijn, dus dit is veilig.

## Limieten

- Vijf buckets per project; de opslag hoort bij het abonnement (gratis 1 GB, Pro 25 GB, Business 100 GB). Bij 100% kan er geen nieuwe
  bucket worden aangemaakt; de bestaande blijven werken.
- De naam van een bucket kan niet worden gewijzigd.
- `figala export` neemt de bestanden van elke bucket mee.
