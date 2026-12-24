---
description: Mover uma aplicação do Render para a Figala: render.yaml como figala.toml, variáveis de ambiente, Render Postgres com verificação do número de linhas, tarefas cron, discos, o domínio e o que é diferente.
nav: A partir do Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Migrar a partir do Render

O Render e a Figala descrevem uma aplicação da mesma forma: serviços web, workers, tarefas cron e uma base de dados Postgres, com um comando de build, um
comando de arranque e um comando de pré-implementação. A maior parte do `render.yaml` transfere-se linha a linha.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer momento. Esta página é escrita pela Figala; o que
diz sobre o Render foi lido na documentação do próprio Render em 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Transformar o render.yaml em figala.toml

| No `render.yaml` | No `figala.toml` |
|---|---|
| `type: web` | um serviço com `primary = true` |
| `type: worker` | `type = "worker"` (plano Pro e superiores) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) e `command` |
| `type: pserv` (serviço privado) | `type = "worker"` com um `port`: os outros serviços conseguem aceder-lhe, a Internet não |
| site estático | `type = "static"` |
| `buildCommand` | `build`, apenas se o detetado não for o correto |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` com `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` com `engine = "postgres"` |
| `fromDatabase` | a referência `${{db.DATABASE_URL}}` |
| `envVars` com `sync: false` | `figala env set KEY=value` |
| `autoscaling` | não disponível: `replicas` é um número fixo, de 0 a 10 |

Um exemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`. O Render espera a porta 10000, salvo indicação em contrário; a Figala define `PORT`, pelo que deve ler essa variável em vez de um número
fixo e escutar em `0.0.0.0`.

## 2. Mover as variáveis

A documentação do Render descreve a importação de um ficheiro `.env`, mas nenhuma exportação: copie os valores da página **Environment** do serviço para um
ficheiro `.env`. Deixe de fora o endereço da base de dados: na Figala, provém da base de dados do próprio projeto. Depois:

```bash
figala env push .env
```

Cada valor é guardado como segredo; com um agente, é `set_env`. O código que lê `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` ou `RENDER_GIT_COMMIT` precisa de um valor definido por si. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

O **URL externo** encontra-se na página Info da base de dados. O Render aceita ligações externas por predefinição e recusa-as sem SSL, pelo que deve manter
`sslmode=require` no fim; se restringiu os endereços, autorize a cópia enquanto esta durar.

A Figala copia a base de dados por si e compara o número de linhas de cada tabela em ambos os lados. No painel, é a página
**Migration**; com a API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` é o do relatório de compatibilidade ([como iniciar um](../migrate.md#the-compatibility-report)). A cadeia de ligação é
guardada encriptada e eliminada quando a cópia termina.

Manualmente:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` executa o `psql` do seu computador na base de dados da Figala através de um túnel; não é necessário abrir nada à
Internet.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois dela não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e novamente logo antes da mudança, para uma base de dados nova. Se a base de dados antiga usar extensões
(`pgvector`, `postgis`), indique-as primeiro no `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

Uma base de dados Render Postgres gratuita expira 30 dias após a sua criação: copie-a antes disso. A base de dados gratuita da Figala não tem um prazo
desse tipo.

## 4. Verificar e depois mudar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego ser transferido ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, substitua o `CNAME` para `….onrender.com` pelo que a Figala apresenta. Para um domínio raiz, remova o registo `A`
`216.24.57.1` e siga [o domínio raiz (apex)](../domains.md#the-apex-domain-examplecom).

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **O preço é por projeto, não por serviço.** O Pro custa €12 por mês sem IVA para até 3 serviços em 1 GB de memória, com
  a base de dados incluída. No Render, as instâncias, a base de dados e o tráfego acima do incluído no plano são itens separados.
  [Figala vs. Render](https://figala.dev/compare/render) calcula três cargas de trabalho linha a linha, também nos casos em que o Render é mais barato.
- **O tráfego não é faturado.** O workspace Hobby do Render inclui 5 GB, e o tráfego adicional custa $0.15 por GB.
- **O plano gratuito** executa um serviço web, uma tarefa cron e uma base de dados Postgres sem cartão; a aplicação fica suspensa após 15 minutos
  sem pedidos, tal como um serviço web gratuito do Render.
- **Sem escalamento automático** e **uma única região**: Nuremberga, na Alemanha. O Render tem regiões também nos EUA e na Ásia.
- **O e-mail** faz parte da plataforma: [e-mail da aplicação](../email.md) por SMTP, em portas que estão abertas.

## Dois meses de crédito

Com a sua última fatura do Render, recebe dois meses de mensalidades da Figala como crédito, uma vez por organização: [como
enviá-la](../migrate.md#migration-credit).

## Com um agente de IA

Cole isto no Claude Code, no Codex, no Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Mova esta aplicação do Render para a Figala. Leia primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/render.md. Escreva o
> figala.toml, implemente (deploy) e avise-me antes de copiar a base de dados ou alterar o DNS.

<!-- /prompt -->

## Fontes

Lidas em 24 de dezembro de 2026:

- [Especificação do Blueprint](https://render.com/docs/blueprint-spec)
- [Variáveis de ambiente](https://render.com/docs/configure-environment-variables)
- [Ligar ao Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Cópias de segurança do Render Postgres](https://render.com/docs/postgresql-backups)
- [Serviços web: a porta](https://render.com/docs/web-services)
- [Instâncias gratuitas](https://render.com/docs/free)
- [Domínios próprios](https://render.com/docs/custom-domains)
- [Novos planos de workspace](https://render.com/blog/better-pricing-for-fast-growing-teams)
