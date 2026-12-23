---
description: Mova uma aplicação para a Figala a partir de Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt ou Val Town: o relatório de compatibilidade com o substituto para cada ocorrência, as variáveis, a base de dados Postgres com verificação do número de linhas, o endereço figala.app e a mudança do domínio.
nav: Migrar de outra plataforma
updated: 2026-12-23
source: migrate.md
source_hash: 1c3519169a3d260d
translation: machine
---
# Migrar de outra plataforma

Uma migração tem seis passos. A plataforma antiga continua a servir os seus utilizadores até ao último:

1. Escolha a plataforma de origem e o repositório.
2. Leia o **relatório de compatibilidade**: o que no código está ligado à plataforma antiga, com o substituto na Figala.
3. Cole as variáveis.
4. Copie a base de dados Postgres. A Figala compara o número de linhas de cada tabela.
5. Verifique a aplicação no respetivo endereço Figala.
6. Mude o domínio, apenas depois de o aprovar.

No painel, esta é a página **Migração** da sua organização (Começar → Por migração). Tudo o que se segue
funciona também com a [API](/docs/api), pelo que um agente pode fazer o mesmo.

## O relatório de compatibilidade

A Figala lê o repositório e lista o que não funcionará da mesma forma fora da plataforma antiga. Cada ocorrência tem o
padrão, os ficheiros e o substituto:

| Ocorrência | Substituto na Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | O pacote `pg` com `DATABASE_URL`, uma base de dados Valkey com `REDIS_URL`, armazenamento de ficheiros com qualquer cliente S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Só medem na Vercel: remova-os ou implemente (deploy) o modelo Umami |
| `export const runtime = 'edge'` | Elimine a linha: a Figala executa Node, a rota funciona da mesma forma |
| Redirects, rewrites e headers do `vercel.json` | Os da própria framework (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Crons do `vercel.json` | Um serviço cron em `figala.toml` |
| Funções em `api/` (Vercel, sem Next.js), `netlify/functions/` | Rotas da aplicação ou um serviço separado |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; o formulário tratado pela aplicação, o e-mail enviado com o [e-mail da aplicação](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Serviços e bases de dados em [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Convertido automaticamente em `figala.toml`: [Implementar (deploy) a partir de um ficheiro Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` e outras variáveis da plataforma | Uma variável sua ou o endereço do serviço |

Inicie um relatório a partir de um repositório na instalação do GitHub da sua organização (a Figala apenas o lê):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Ou envie os próprios ficheiros (`files`: caminho → conteúdo, no máximo 300 ficheiros e 2 MB), por exemplo a partir de uma pasta local
que não esteja no GitHub. Volte a ler o relatório em qualquer momento com `GET /v1/imports/{id}/report`; as ocorrências estão em
`findings`, cada uma com `id`, `rule`, `severity` (`warning` ou `info`), `pattern`, `files` e `replacement` (em inglês;
o painel mostra-o no seu idioma).

## Variáveis

Cole o `.env` da plataforma antiga num serviço com `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Cada valor é guardado como segredo. As variáveis próprias da plataforma antiga
são ignoradas: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` e
`FIGALA_*`. A resposta lista as chaves, nunca os valores. A próxima implementação (deployment) arranca com elas.

## Base de dados

A Figala copia uma base de dados Postgres para uma base de dados Postgres do projeto com `pg_dump` e `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- O destino tem de estar pronto. As respetivas tabelas com os mesmos nomes são substituídas, por isso copie para uma base de dados nova.
- O esquema, os dados, as sequências, os índices, as vistas e as restrições são transferidos. Os proprietários e as permissões (grants) não:
  tudo pertence ao utilizador próprio da base de dados.
- Se a origem usar extensões, ative-as primeiro no destino ([Bases de dados](/docs/databases)).
- A base de dados antiga tem de aceitar ligações a partir da internet com palavra-passe (a maioria dos fornecedores tem uma cadeia
  de ligação para isto).
- A importação é executada em segundo plano. `GET /v1/imports/{id}` mostra `database.status`: `queued`, `running` e depois `done`,
  com o número de tabelas e linhas de ambos os lados, ou `failed`, com o erro. Uma tabela cujo número de linhas seja diferente é
  listada, e a importação conta como falhada.
- A cadeia de ligação é guardada encriptada e eliminada quando a importação termina.

MariaDB, Valkey e outras bases de dados não são copiadas desta forma: exporte do fornecedor antigo e importe com as
ferramentas da própria base de dados.

## Primeiro o endereço figala.app, depois o domínio

A aplicação é executada no respetivo endereço Figala (`<service>--<project>.figala.app`) enquanto a plataforma antiga continua a servir o domínio.
Quando tudo funcionar aí, adicione o domínio ao serviço e altere os registos como se descreve em
[Domínios próprios](/docs/domains). Até o fazer, nada muda.

## A partir do Val Town

O Val Town deixa de executar vals a 10 de janeiro de 2027; o código está em modo só de leitura desde 10 de dezembro de 2026
([anúncio](https://blog.val.town/winding-down), 10 de novembro de 2026). Um val passa para a Figala como uma pequena aplicação Deno ou Node.
O handler fica como está; só a linha que o serve é nova.

**1. Obter o código.** Clone cada val com a CLI `vt` do Val Town (`deno install -grAf jsr:@valtown/vt`, depois `vt clone <val>`)
ou use a respetiva sincronização com o GitHub. As importações de `https://esm.town/v/…` são carregadas do Val Town e deixam de funcionar com ele: copie esses ficheiros
para o projeto.

**2. Servir o handler HTTP.** O ficheiro HTTP de um val exporta uma função de `Request` para `Response` (uma aplicação Hono exporta
`app.fetch`). Adicione `main.ts` ao lado dele e um `deno.json` com uma tarefa de arranque:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

As importações `npm:` e `jsr:` funcionam como no Val Town. Implemente (deploy) a pasta com `figala deploy` (ou com o carregamento no painel); o
build reconhece o `deno.json`. O próprio Val Town recomenda Node a longo prazo, porque o alojamento do próprio Deno também está a ser
encerrado: o mesmo handler é executado em Node com `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. O que substitui a biblioteca padrão do Val Town:**

| No Val Town | Na Figala |
|---|---|
| `std/sqlite` (libSQL) | uma [base de dados Postgres](/docs/databases), com o esquema reescrito para Postgres (um dump de SQLite não é carregado no Postgres tal como está); ou o pacote `@libsql/client` com um ficheiro SQLite num [volume](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [armazenamento de ficheiros](/docs/storage) com qualquer cliente S3 |
| `std/email` (envio) | [e-mail da aplicação](/docs/email) por SMTP; a receção de e-mail num endereço (`@valtown.email`) não tem equivalente na Figala |
| Vals cron | um serviço `cron` em [`figala.toml`](/docs/figala-toml): o agendamento é em UTC, como no Val Town; chame o handler a partir do comando e guarde `lastRunAt` por sua conta, se o val o usava |
| Variáveis de ambiente | [variáveis](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` lê-as |

**4. O endereço.** Um endereço `*.val.run` já não pode ser apontado para outro destino (os redirecionamentos do Val Town podiam ser definidos até
10 de dezembro de 2026). Os webhooks e os links que o usam precisam do novo endereço; um domínio próprio é transferido como se descreve em
[Domínios próprios](/docs/domains). No plano gratuito, a aplicação adormece após 15 minutos sem pedidos e desperta com
o seguinte.

## Crédito de migração

Carregue a última fatura do fornecedor antigo (PDF, no máximo 5 MB) com `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, função de proprietário ou de faturação). Depois de um administrador da Figala a aprovar, recebe dois meses de mensalidades em
crédito: num plano mensal, 100% de desconto durante dois meses; num plano anual, o valor de dois meses no saldo. É concedido uma única vez por
organização.

## Com um agente

Dê ao seu agente o relatório e esta página, por exemplo: "Leia figala.dev/docs/migrate e faça as alterações do relatório de compatibilidade
da Figala neste repositório; o relatório é `GET /v1/imports/<id>/report`." O painel tem esta frase
pronta a copiar. A mudança do domínio continua a ser feita por si.
