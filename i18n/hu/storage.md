---
description: S3-kompatibilis fájltár a Figalán, az EU-ban: bucket létrehozása, a változók, nyilvános bucketek, 100 MB-nál nagyobb feltöltések előre aláírt URL-ekkel, és a korlátok.
nav: Fájltár
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Fájltár

Egy projektnek legfeljebb öt bucketje lehet S3-kompatibilis fájltárban (Cloudflare R2 EU-s joghatósággal: az adatok
az EU-ban maradnak). Feltöltésekhez, generált fájlokhoz és médiához használd; az app saját lemeze nem alkalmas olyan
adatokra, amelyeknek túl kell élniük egy telepítést.

```toml
[buckets.files]
public = false
```

Vagy MCP-vel: `add_bucket`. A `figala buckets` kilistázza őket; a `figala buckets delete <name>` töröl egyet (előtte
rákérdez; a fájlok végleg elvesznek).

## A változók

Az első bucket létrehozásakor az éles környezet hivatkozásként megkapja a kulcsait:

| Változó | Érték |
|---|---|
| `S3_ENDPOINT` | az EU-s végpont |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | a bucket neve |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | egy kulcs, amely csak ezen a bucketen működik (a titkos kulcs titok) |
| `S3_PUBLIC_URL` | nyilvános bucketnél: `https://<bucket>--<project>--files.figala.app` |

Egy másik bucket vagy környezet hivatkozással éri el őket: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Nyilvános bucketek

A `public = true` a bucket minden objektumát olvasásra kiszolgálja a `https://<bucket>--<project>--files.figala.app/<key>` címen.
Íráshoz mindig kell a kulcs. A privát fájlokat tartsd privát bucketben, és előre aláírt URL-ekkel add ki őket.

## Nagy feltöltések

Egy appodhoz érkező kérés legfeljebb 100 MB-ot vihet. Nagyobb fájloknál hagyd, hogy a böngésző közvetlenül a bucketbe
töltsön fel egy előre aláírt URL-lel, amelyet az appod hoz létre:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

A bucket bármely originről fogad kéréseket (CORS); minden írást alá kell írni, így ez biztonságos.

## Korlátok

- Projektenként öt bucket; a tárhely a csomaggal jár (ingyenes 1 GB, Pro 25 GB, Business 100 GB). 100%-nál nem hozható
  létre új bucket; a meglévők tovább működnek.
- A bucket neve nem változtatható meg.
- A `figala export` minden bucket fájljait tartalmazza.
