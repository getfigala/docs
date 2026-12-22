---
description: Magazyn plików zgodny z S3 w Figala, w UE: tworzenie bucketu, zmienne, publiczne buckety, przesyłanie plików większych niż 100 MB za pomocą presigned URL-i oraz limity.
nav: Magazyn plików
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Magazyn plików

Projekt może mieć do pięciu bucketów magazynu plików zgodnego z S3 (Cloudflare R2 z jurysdykcją UE: dane pozostają
w UE). Używaj go do przesyłanych plików, generowanych plików i multimediów. Własny dysk aplikacji nie służy do danych, które muszą
przetrwać wdrożenie.

```toml
[buckets.files]
public = false
```

Albo przez MCP: `add_bucket`. `figala buckets` wyświetla ich listę. `figala buckets delete <name>` usuwa jeden (najpierw pyta, a
pliki znikają bezpowrotnie).

## Zmienne

Po utworzeniu pierwszego bucketu środowisko produkcyjne otrzymuje jego klucze jako referencje:

| Zmienna | Wartość |
|---|---|
| `S3_ENDPOINT` | endpoint w UE |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | nazwa bucketu |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | klucz, który działa tylko na tym buckecie (klucz tajny jest sekretem) |
| `S3_PUBLIC_URL` | dla publicznego bucketu: `https://<bucket>--<project>--files.figala.app` |

Inny bucket lub inne środowisko uzyskuje do nich dostęp przez referencję: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Publiczne buckety

`public = true` udostępnia każdy obiekt bucketu do odczytu pod adresem `https://<bucket>--<project>--files.figala.app/<key>`.
Zapis zawsze wymaga klucza. Prywatne pliki trzymaj w prywatnym buckecie i udostępniaj je za pomocą presigned URL-i.

## Przesyłanie dużych plików

Żądanie do twojej aplikacji może zawierać maksymalnie 100 MB. W przypadku większych plików pozwól przeglądarce przesłać je
bezpośrednio do bucketu za pomocą presigned URL-a, który tworzy twoja aplikacja:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

Bucket przyjmuje żądania z dowolnego źródła (CORS). Każdy zapis musi być podpisany, więc jest to bezpieczne.

## Limity

- Pięć bucketów na projekt. Przestrzeń na dane jest zawarta w planie (darmowy 1 GB, Pro 25 GB, Business 100 GB). Przy 100%
  nie można utworzyć nowego bucketu, ale istniejące działają dalej.
- Nazwy bucketu nie można zmienić.
- `figala export` obejmuje pliki ze wszystkich bucketów.
