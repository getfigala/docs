---
description: Armazenamento de ficheiros compatível com S3 na Figala, na UE: criar um bucket, as variáveis, buckets públicos, carregamentos com mais de 100 MB com URLs pré-assinados e os limites.
nav: Armazenamento de ficheiros
updated: 2026-11-20
source: storage.md
source_hash: 1d7121a18d692669
translation: machine
---
# Armazenamento de ficheiros

Um projeto pode ter até cinco buckets de armazenamento de ficheiros compatível com S3 (Cloudflare R2 com jurisdição UE: os dados permanecem
na UE). Utilize-o para carregamentos, ficheiros gerados e conteúdos multimédia; o disco da própria aplicação não serve para dados que têm de sobreviver a uma
implementação.

```toml
[buckets.files]
public = false
```

Ou com MCP: `add_bucket`. `figala buckets` lista-os; `figala buckets delete <name>` elimina um (pede confirmação antes; os
ficheiros perdem-se definitivamente).

## As variáveis

Quando o primeiro bucket é criado, o ambiente de produção recebe as respetivas chaves como referências:

| Variável | Valor |
|---|---|
| `S3_ENDPOINT` | o endpoint na UE |
| `S3_REGION` | `auto` |
| `S3_BUCKET` | o nome do bucket |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | uma chave que funciona apenas neste bucket (a chave secreta é um segredo) |
| `S3_PUBLIC_URL` | para um bucket público: `https://<bucket>--<project>--files.figala.app` |

Outro bucket ou ambiente acede-lhes por referência: `${{files.S3_ACCESS_KEY_ID}}`.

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

`public = true` disponibiliza para leitura todos os objetos do bucket em `https://<bucket>--<project>--files.figala.app/<key>`.
A escrita exige sempre a chave. Guarde os ficheiros privados num bucket privado e partilhe-os com URLs pré-assinados.

## Carregamentos grandes

Um pedido à sua aplicação pode transportar no máximo 100 MB. Para ficheiros maiores, deixe o navegador carregar diretamente para o bucket com
um URL pré-assinado criado pela sua aplicação:

```js
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket: process.env.S3_BUCKET, Key: key }), { expiresIn: 600 });
// the browser sends the file with PUT to url
```

O bucket aceita pedidos de qualquer origem (CORS); todas as escritas têm de ser assinadas, por isso isto é seguro.

## Limites

- Cinco buckets por projeto; o armazenamento está incluído no plano (gratuito 1 GB, Pro 25 GB, Business 100 GB). Ao atingir os 100%, não é possível
  criar nenhum bucket novo; os existentes continuam a funcionar.
- O nome de um bucket não pode ser alterado.
- `figala export` inclui os ficheiros de todos os buckets.
