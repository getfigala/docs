---
description: Stocare de fișiere compatibilă S3 pe Figala, în UE: crearea unui bucket, variabilele, bucket-urile publice, încărcările mai mari de 100 MB cu URL-uri presemnate și limitele.
nav: Stocare de fișiere
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Stocare de fișiere

Un proiect poate avea până la cinci bucket-uri de stocare de fișiere compatibilă S3 (Cloudflare R2 cu jurisdicție UE: datele rămân
în UE). Folosiți-o pentru încărcări, fișiere generate și media; discul propriu al aplicației nu este destinat datelor care trebuie să se păstreze după o
implementare.

```toml
[buckets.files]
public = false
```

Sau prin MCP: `add_bucket`. `figala buckets` le listează; `figala buckets delete <name>` șterge unul (cere mai întâi confirmarea;
fișierele se pierd definitiv).

## Variabilele

La crearea primului bucket, mediul de producție primește cheile acestuia ca referințe:

| Variabilă | Valoare |
|---|---|
| `S3_ENDPOINT` | endpoint-ul UE |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | numele bucket-ului |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | o cheie care funcționează doar pentru acest bucket (cheia secretă este un secret) |
| `S3_PUBLIC_URL` | pentru un bucket public: `https://<bucket>--<project>--files.figala.app` |

Un alt bucket sau mediu le accesează prin referință: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Bucket-uri publice

`public = true` face ca fiecare obiect din bucket să fie disponibil pentru citire la `https://<bucket>--<project>--files.figala.app/<key>`.
Scrierea necesită întotdeauna cheia. Păstrați fișierele private într-un bucket privat și distribuiți-le prin URL-uri presemnate.

## Încărcări mari

O cerere către aplicația dumneavoastră poate transporta cel mult 100 MB. Pentru fișiere mai mari, lăsați browserul să încarce direct în bucket
cu un URL presemnat creat de aplicația dumneavoastră:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

Bucket-ul acceptă cereri de la orice origine (CORS); fiecare scriere trebuie să fie semnată, așa că acest lucru este sigur.

## Limite

- Cinci bucket-uri per proiect; spațiul de stocare este inclus în plan (gratuit 1 GB, Pro 25 GB, Business 100 GB). La 100% nu se mai poate
  crea un bucket nou; cele existente continuă să funcționeze.
- Numele unui bucket nu poate fi schimbat.
- `figala export` include fișierele din fiecare bucket.
