---
description: S3-kompatibler Dateispeicher auf Figala, in der EU: einen Bucket anlegen, die Variablen, öffentliche Buckets, Uploads über 100 MB mit vorsignierten URLs und die Limits.
nav: Dateispeicher
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Dateispeicher

Ein Projekt kann bis zu fünf Buckets mit S3-kompatiblem Dateispeicher haben (Cloudflare R2 mit EU-Gerichtsbarkeit: Die Daten bleiben
in der EU). Verwenden Sie ihn für Uploads, generierte Dateien und Medien. Die eigene Festplatte der App ist nicht für Daten gedacht, die ein
Deployment überstehen müssen.

```toml
[buckets.files]
public = false
```

Oder per MCP: `add_bucket`. `figala buckets` listet sie auf; `figala buckets delete <name>` löscht einen (mit vorheriger Rückfrage; die
Dateien sind endgültig weg).

## Die Variablen

Wenn der erste Bucket angelegt wird, erhält die Produktionsumgebung seine Schlüssel als Referenzen:

| Variable | Wert |
|---|---|
| `S3_ENDPOINT` | der EU-Endpunkt |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | der Name des Buckets |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | ein Schlüssel, der nur für diesen Bucket gilt (der geheime Schlüssel ist ein Secret) |
| `S3_PUBLIC_URL` | bei einem öffentlichen Bucket: `https://<bucket>--<project>--files.figala.app` |

Ein anderer Bucket oder eine andere Umgebung greift per Referenz darauf zu: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Öffentliche Buckets

`public = true` liefert jedes Objekt des Buckets zum Lesen unter `https://<bucket>--<project>--files.figala.app/<key>` aus.
Schreiben erfordert immer den Schlüssel. Bewahren Sie private Dateien in einem privaten Bucket auf und geben Sie sie mit vorsignierten URLs heraus.

## Große Uploads

Eine Anfrage an Ihre App darf höchstens 100 MB umfassen. Bei größeren Dateien lassen Sie den Browser direkt in den Bucket hochladen, mit
einer vorsignierten URL, die Ihre App erstellt:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

Der Bucket akzeptiert Anfragen von jedem Origin (CORS). Jeder Schreibvorgang muss signiert sein, daher ist das sicher.

## Limits

- Fünf Buckets pro Projekt; der Speicherplatz ist im Tarif enthalten (kostenloser Tarif 1 GB, Pro 25 GB, Business 100 GB). Bei 100 % kann kein neuer
  Bucket angelegt werden; die bestehenden funktionieren weiter.
- Der Name eines Buckets kann nicht geändert werden.
- `figala export` schließt die Dateien aller Buckets ein.
