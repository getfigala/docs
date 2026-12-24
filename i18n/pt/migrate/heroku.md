---
description: Mover uma aplicação do Heroku para a Figala passo a passo: o Procfile como figala.toml, as variáveis de configuração, o Heroku Postgres com verificação do número de linhas, as tarefas do Scheduler, o domínio e o que é diferente.
nav: A partir do Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Migrar do Heroku

Uma aplicação do Heroku passa para a Figala tal como está: o mesmo código, iniciado com os mesmos comandos. O `Procfile` passa a ser `figala.toml`, as
variáveis de configuração são transferidas com dois comandos e a Figala copia a base de dados Postgres.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer altura. Esta página foi escrita pela Figala; o que
diz sobre o Heroku foi lido na documentação do próprio Heroku em 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Converter o Procfile em figala.toml

| No Heroku | Na Figala |
|---|---|
| `web:` no `Procfile` | um serviço com `primary = true` e `start` |
| `worker:` e outros tipos de processo | um serviço com `type = "worker"` (plano Pro e superiores) |
| `release:` | `predeploy` no serviço web: é executado uma vez antes da troca e, se falhar, a versão antiga mantém-se |
| Heroku Scheduler | um serviço com `type = "cron"`, `schedule` (UTC) e `command` |
| Heroku Postgres | `[databases.db]` com `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"` se for a única base de dados, ou um contentor Valkey ao lado do Postgres |
| Buildpacks | detetados pelo [Railpack](https://railpack.com) a partir do lockfile, ou o seu `Dockerfile` |
| `heroku-postbuild` em `package.json` | mova o comando para o script `build` |
| Tamanho do dyno | `size` do serviço; a memória do plano é partilhada pelos serviços do projeto |

Este `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

passa a ser este `figala.toml` na raiz do repositório:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`. Tal como no Heroku, a aplicação escuta em `PORT`; associe-a a `0.0.0.0`.

## 2. Mover as variáveis

```bash
heroku config -a <app> -s > .env
```

Remova do ficheiro `DATABASE_URL`, `REDIS_URL` e os endereços dos outros extras: na Figala, estes provêm dos recursos do próprio
projeto. Depois:

```bash
figala env push .env
```

Cada valor é guardado como segredo; com um agente, é `set_env`. O código que lê `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` ou `DYNO` precisa de um valor definido por si. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

O Heroku Postgres aceita ligações do exterior com SSL, exceto em Private Spaces e nos planos Shield. Obtenha o endereço:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

A Figala copia a base de dados por si e compara o número de linhas de cada tabela em ambos os lados. No painel, é a página
**Migração**; com a API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` é o do relatório de compatibilidade ([como iniciar um](../migrate.md#the-compatibility-report)). A cadeia de ligação é
guardada encriptada e eliminada quando a cópia termina.

Manualmente, ou a partir de um Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` executa o `psql` do seu computador na base de dados da Figala através de um túnel; não é necessário abrir nada à
Internet.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois dela não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e novamente logo antes da troca, para uma base de dados nova. Se a base de dados antiga utilizar extensões
(`pgvector`, `postgis`), indique-as primeiro em `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

## 4. Verificar e, em seguida, trocar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego ser transferido ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, substitua o `CNAME` para `….herokudns.com` pelo que a Figala apresenta. O Heroku precisa de um `ALIAS` ou `ANAME` para um domínio
raiz; o que a Figala precisa está em [o domínio raiz (apex)](../domains.md#the-apex-domain-examplecom).

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **O preço é fixo por projeto.** O Pro custa 12 € por mês sem IVA para até 3 serviços em 1 GB de memória, com a base de dados
  incluída nessa memória. [Figala vs. Heroku](https://figala.dev/compare/heroku) calcula três cargas de trabalho linha a linha, também nos casos em que o Heroku é mais barato.
- **O plano gratuito** executa um serviço web, uma tarefa cron e uma base de dados Postgres sem cartão; a aplicação fica suspensa após 15 minutos
  sem pedidos.
- **O disco:** o sistema de ficheiros de um dyno é descartado a cada reinício. Na Figala, um serviço pode ter um `volume` persistente, e existe
  [armazenamento de ficheiros](../storage.md) para carregamentos.
- **O e-mail** faz parte da plataforma: o [e-mail da aplicação](../email.md) substitui um extra de e-mail para correio transacional.
- **Uma região**, Nuremberga, na Alemanha. No Heroku, escolhe-se entre os Estados Unidos e a Europa.
- **Não existe um marketplace de extras.** Um serviço que utilize através de um extra continua a funcionar com o seu próprio endereço e chave.
- O Heroku anunciou em 2026 que os novos contratos Enterprise Account só estão disponíveis em casos limitados; para os clientes que pagam com
  cartão, não anunciou qualquer alteração de preço.

## Dois meses de crédito

Com a sua última fatura do Heroku, recebe dois meses de mensalidades da Figala em crédito, uma vez por organização: [como
enviá-la](../migrate.md#migration-credit).

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Mova esta aplicação do Heroku para a Figala. Leia primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/heroku.md. Escreva o
> figala.toml, implemente (deploy) e avise-me antes de copiar a base de dados ou alterar o DNS.

<!-- /prompt -->

## Fontes

Lidas em 24 de dezembro de 2026:

- [Comandos da CLI do Heroku](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Ligar ao Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Importar e exportar bases de dados Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [O Procfile](https://devcenter.heroku.com/articles/procfile)
- [Fase de release](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dynos: sistema de ficheiros efémero](https://devcenter.heroku.com/articles/dynos)
- [Nomes de domínio próprios](https://devcenter.heroku.com/articles/custom-domains)
- [Uma atualização sobre o Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
