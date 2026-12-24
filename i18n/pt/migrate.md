---
description: "Mover uma aplicação para a Figala a partir de Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable ou Bolt: um guia por plataforma, o relatório de compatibilidade, as variáveis, a base de dados Postgres com verificação do número de linhas e a mudança do domínio."
nav: Migrar de outra plataforma
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Migrar de outra plataforma

Uma migração tem seis passos. A plataforma antiga continua a servir os seus utilizadores até ao último:

1. Escolha a plataforma de origem e o repositório.
2. Leia o **relatório de compatibilidade**: o que no código está dependente da plataforma antiga, com o substituto na Figala.
3. Cole as variáveis.
4. Copie a base de dados Postgres. A Figala compara o número de linhas de cada tabela.
5. Verifique a aplicação no respetivo endereço Figala.
6. Mude o domínio, apenas depois de o aprovar.

No painel, esta é a página **Migração** da sua organização (Começar → Por migração). Tudo o que
se segue também funciona com a [API](/docs/api), pelo que um agente pode fazer o mesmo.

## Um guia por plataforma

Cada guia faz corresponder, linha a linha, a configuração da plataforma antiga ao `figala.toml`, explica como extrair as variáveis e a base de dados
e indica o que é diferente ou não existe na Figala:

| De | O que é movido |
|---|---|
| [Heroku](migrate/heroku.md) | o `Procfile`, as variáveis de configuração, Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, variáveis de ambiente, Render Postgres, tarefas cron, discos |
| [Railway](migrate/railway.md) | `railway.json` ou `railway.toml`, variáveis, Postgres, volumes, agendamentos cron |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, segredos, Managed Postgres, volumes, tarefas agendadas |
| [Vercel](migrate/vercel.md) | funções, `vercel.json`, crons, variáveis de ambiente, uma base de dados do Marketplace |
| [Netlify](migrate/netlify.md) | `netlify.toml`, funções, formulários, funções agendadas, variáveis de ambiente |
| [Coolify](migrate/coolify.md) | aplicações, recursos Docker Compose, bases de dados, tarefas agendadas |
| [Koyeb](migrate/koyeb.md) | serviços, variáveis de ambiente, um Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | aplicações `Deno.serve`, Deno KV, `Deno.cron`, uma base de dados Prisma Postgres |
| [Val Town](migrate/val-town.md) | vals HTTP e cron, `std/sqlite`, `std/blob` |
| Lovable ou Bolt | [Alojar uma aplicação Lovable](choose/lovable-app-hosting.md) |
| um ficheiro Docker Compose em qualquer servidor | [Implementar (deploy) a partir de um ficheiro Docker Compose](/docs/docker-compose) |

A partir de uma plataforma que não consta da lista, funcionam os mesmos três comandos: `npx figala deploy` na pasta, `figala env push .env` para as
variáveis e `figala db shell -- -f dump.sql` para um dump de Postgres.

## O relatório de compatibilidade

A Figala lê o repositório e lista o que não funcionará da mesma forma fora da plataforma antiga. Cada resultado inclui o
padrão, os ficheiros e o substituto:

| Resultado | Substituto na Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | O pacote `pg` com `DATABASE_URL`, uma base de dados Valkey com `REDIS_URL`, armazenamento de ficheiros com qualquer cliente S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Só medem na Vercel: remova-os ou implemente (deploy) o modelo Umami |
| `export const runtime = 'edge'` | Elimine a linha: a Figala executa Node, a rota funciona da mesma forma |
| Redirecionamentos, reescritas e cabeçalhos de `vercel.json` | Os da própria framework (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Crons de `vercel.json` | Um serviço cron em `figala.toml` |
| Funções em `api/` (Vercel, sem Next.js), `netlify/functions/` | Rotas da aplicação ou um serviço separado |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; o formulário tratado pela aplicação, a mensagem enviada com o [e-mail da aplicação](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Serviços e bases de dados em [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Convertido em `figala.toml` por si: [Implementar (deploy) a partir de um ficheiro Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` e outras variáveis da plataforma | A sua própria variável ou o endereço do serviço |

Inicie um relatório a partir de um repositório na instalação do GitHub da sua organização (a Figala apenas o lê):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Ou envie os próprios ficheiros (`files`: caminho → conteúdo, no máximo 300 ficheiros e 2 MB), por exemplo a partir de uma pasta local
que não está no GitHub. Volte a ler o relatório em qualquer altura com `GET /v1/imports/{id}/report`; os resultados estão em
`findings`, cada um com `id`, `rule`, `severity` (`warning` ou `info`), `pattern`, `files` e `replacement` (em inglês;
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

- O destino tem de estar pronto. As suas tabelas com os mesmos nomes são substituídas, por isso copie para uma base de dados nova.
- O esquema, os dados, as sequências, os índices, as vistas e as restrições são transferidos. Os proprietários e as permissões não:
  tudo pertence ao utilizador próprio da base de dados.
- Se a origem usar extensões, ative-as primeiro no destino ([Bases de dados](/docs/databases)).
- A base de dados antiga tem de aceitar ligações a partir da Internet com uma palavra-passe (a maioria dos fornecedores tem uma cadeia
  de ligação para este fim).
- A importação é executada em segundo plano. `GET /v1/imports/{id}` mostra `database.status`: `queued`, `running` e depois `done`
  com o número de tabelas e linhas em ambos os lados, ou `failed` com o erro. Uma tabela cujo número de linhas seja diferente é
  listada, e a importação conta como falhada.
- A cadeia de ligação é guardada de forma encriptada e eliminada quando a importação termina.

Se não for possível aceder à base de dados antiga a partir da Internet, crie um dump num local onde ela esteja acessível
(`pg_dump --no-owner --no-acl -f dump.sql …`) e carregue-o através de um túnel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey e outras bases de dados não são copiadas desta forma: exporte do fornecedor antigo e importe com as
ferramentas próprias da base de dados.

## Primeiro o endereço figala.app, depois o domínio

A aplicação é executada no respetivo endereço Figala (`<service>--<project>.figala.app`) enquanto a plataforma antiga continua a servir o domínio.
Quando tudo funcionar aí, adicione o domínio ao serviço e altere os registos como
se descreve em [Domínios próprios](/docs/domains). Até o fazer, nada é movido.

## Plataformas que vão encerrar

- **Val Town** deixa de executar vals a 10 de janeiro de 2027. Um val passa para a Figala como uma pequena aplicação Deno ou Node, e o seu handler fica como está:
  [Migrar de Val Town](migrate/val-town.md).
- **Deno Deploy** encerra em abril de 2027. A aplicação mantém `Deno.serve`; Deno KV passa para Postgres com um script:
  [Migrar de Deno Deploy](migrate/deno-deploy.md).

## Crédito de migração

Carregue a última fatura do fornecedor antigo (PDF, no máximo 5 MB) com `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, função de proprietário ou de faturação). Depois de um administrador da Figala a aprovar, recebe dois meses de mensalidades como
crédito: num plano mensal, 100% de desconto durante dois meses; num plano anual, o valor de dois meses no saldo. É atribuído uma vez por
organização.

## Com um agente

Dê ao seu agente o relatório e esta página, por exemplo: "Lê figala.dev/docs/migrate e faz as alterações do relatório de
compatibilidade da Figala neste repositório; o relatório é `GET /v1/imports/<id>/report`." O painel tem esta frase
pronta a copiar. A mudança do domínio fica a seu cargo.
