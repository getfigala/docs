---
description: Stockage de fichiers compatible S3 sur Figala, dans l'UE : créer un bucket, les variables, les buckets publics, les envois de plus de 100 MB avec des URL présignées, et les limites.
nav: Stockage de fichiers
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Stockage de fichiers

Un projet peut avoir jusqu'à cinq buckets de stockage de fichiers compatible S3 (Cloudflare R2 sous juridiction UE : les données restent
dans l'UE). Utilisez-le pour les envois de fichiers, les fichiers générés et les médias ; le disque propre de l'application n'est pas fait pour les données qui doivent survivre à un
déploiement.

```toml
[buckets.files]
public = false
```

Ou avec MCP : `add_bucket`. `figala buckets` les liste ; `figala buckets delete <name>` en supprime un (demande d'abord une confirmation ; les
fichiers sont définitivement perdus).

## Les variables

Lors de la création du premier bucket, l'environnement de production reçoit ses clés sous forme de références :

| Variable | Valeur |
|---|---|
| `S3_ENDPOINT` | l'endpoint UE |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | le nom du bucket |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | une clé qui ne fonctionne que sur ce bucket (la clé secrète est un secret) |
| `S3_PUBLIC_URL` | pour un bucket public : `https://<bucket>--<project>--files.figala.app` |

Un autre bucket ou environnement y accède par référence : `${{files.S3_ACCESS_KEY_ID}}`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION,
  credentials: { accessKeyId: process.env.S3_ACCESS_KEY_ID, secretAccessKey: process.env.S3_SECRET_ACCESS_KEY },
});
await s3.send(new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: "reports/2026-11.pdf", Body: pdf }));
```

## Buckets publics

`public = true` rend chaque objet du bucket accessible en lecture à l'adresse `https://<bucket>--<project>--files.figala.app/<key>`.
L'écriture nécessite toujours la clé. Conservez les fichiers privés dans un bucket privé et distribuez-les avec des URL présignées.

## Envois volumineux

Une requête vers votre application peut transporter au maximum 100 MB. Pour les fichiers plus volumineux, laissez le navigateur envoyer directement le fichier dans le bucket avec
une URL présignée que votre application crée :

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

Le bucket accepte les requêtes de n'importe quelle origine (CORS) ; chaque écriture doit être signée, ce n'est donc pas un risque.

## Limites

- Cinq buckets par projet ; le stockage est inclus dans l'offre (gratuite 1 GB, Pro 25 GB, Business 100 GB). À 100 %, aucun nouveau
  bucket ne peut être créé ; les buckets existants continuent de fonctionner.
- Le nom d'un bucket ne peut pas être modifié.
- `figala export` inclut les fichiers de chaque bucket.
