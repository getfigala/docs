---
description: Archiviazione file compatibile con S3 su Figala, nell'UE: creare un bucket, le variabili, i bucket pubblici, i caricamenti oltre 100 MB con URL prefirmati e i limiti.
nav: Archiviazione file
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Archiviazione file

Un progetto può avere fino a cinque bucket di archiviazione file compatibile con S3 (Cloudflare R2 con giurisdizione UE: i dati restano
nell'UE). Usala per i caricamenti, i file generati e i contenuti multimediali; il disco dell'app non è adatto ai dati che devono sopravvivere a un
deployment.

```toml
[buckets.files]
public = false
```

Oppure con MCP: `add_bucket`. `figala buckets` li elenca; `figala buckets delete <name>` ne elimina uno (chiede prima conferma; i
file vengono eliminati definitivamente).

## Le variabili

Quando viene creato il primo bucket, l'ambiente di produzione riceve le sue chiavi come riferimenti:

| Variabile | Valore |
|---|---|
| `S3_ENDPOINT` | l'endpoint UE |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | il nome del bucket |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | una chiave che funziona solo su questo bucket (la chiave segreta è un segreto) |
| `S3_PUBLIC_URL` | per un bucket pubblico: `https://<bucket>--<project>--files.figala.app` |

Un altro bucket o ambiente vi accede tramite riferimento: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Bucket pubblici

`public = true` rende ogni oggetto del bucket leggibile all'indirizzo `https://<bucket>--<project>--files.figala.app/<key>`.
La scrittura richiede sempre la chiave. Tieni i file privati in un bucket privato e condividili con URL prefirmati.

## Caricamenti di grandi dimensioni

Una richiesta alla tua app può trasportare al massimo 100 MB. Per i file più grandi, fai caricare il file dal browser direttamente nel bucket con
un URL prefirmato creato dalla tua app:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

Il bucket accetta richieste da qualsiasi origine (CORS); ogni scrittura deve essere firmata, quindi è sicuro.

## Limiti

- Cinque bucket per progetto; lo spazio di archiviazione è incluso nel piano (gratuito 1 GB, Pro 25 GB, Business 100 GB). Al 100% non è
  possibile creare nuovi bucket; quelli esistenti continuano a funzionare.
- Il nome di un bucket non può essere modificato.
- `figala export` include i file di tutti i bucket.
