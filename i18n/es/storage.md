---
description: Almacenamiento de archivos compatible con S3 en Figala, en la UE: crear un bucket, las variables, los buckets públicos, las subidas de más de 100 MB con URL prefirmadas y los límites.
nav: Almacenamiento de archivos
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Almacenamiento de archivos

Un proyecto puede tener hasta cinco buckets de almacenamiento de archivos compatible con S3 (Cloudflare R2 con jurisdicción UE: los datos se quedan
en la UE). Úsalo para subidas, archivos generados y contenido multimedia; el disco propio de la aplicación no sirve para datos que tengan que sobrevivir a un
despliegue.

```toml
[buckets.files]
public = false
```

O con MCP: `add_bucket`. `figala buckets` los lista; `figala buckets delete <name>` elimina uno (pregunta antes; los
archivos se pierden para siempre).

## Las variables

Al crear el primer bucket, el entorno de producción recibe sus claves como referencias:

| Variable | Valor |
|---|---|
| `S3_ENDPOINT` | el endpoint de la UE |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | el nombre del bucket |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | una clave que solo funciona en este bucket (la clave secreta es un secreto) |
| `S3_PUBLIC_URL` | para un bucket público: `https://<bucket>--<project>--files.figala.app` |

Otro bucket u otro entorno accede a ellas mediante una referencia: `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Buckets públicos

`public = true` sirve todos los objetos del bucket para lectura en `https://<bucket>--<project>--files.figala.app/<key>`.
Para escribir siempre hace falta la clave. Guarda los archivos privados en un bucket privado y compártelos con URL prefirmadas.

## Subidas grandes

Una petición a tu aplicación puede llevar como máximo 100 MB. Para archivos más grandes, deja que el navegador los suba directamente al bucket con
una URL prefirmada que crea tu aplicación:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

El bucket acepta peticiones de cualquier origen (CORS); toda escritura tiene que estar firmada, así que esto es seguro.

## Límites

- Cinco buckets por proyecto; el almacenamiento viene incluido en el plan (gratuito 1 GB, Pro 25 GB, Business 100 GB). Al 100 % no se puede
  crear ningún bucket nuevo; los existentes siguen funcionando.
- El nombre de un bucket no se puede cambiar.
- `figala export` incluye los archivos de todos los buckets.
