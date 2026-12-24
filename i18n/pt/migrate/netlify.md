---
description: Mover um site ou uma aplicação da Netlify para a Figala: netlify.toml, Netlify Functions e Forms, variáveis de ambiente, funções agendadas, a base de dados, o domínio e o que é diferente.
nav: Da Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Migrar da Netlify

Um site estático passa para a Figala com duas linhas de configuração. Uma aplicação com uma parte de servidor é executada como um único servidor de longa duração, em vez de
funções. As funções, os formulários e as funções agendadas precisam de uma pequena alteração no código.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer momento. Esta página foi escrita pela Figala; o que
diz sobre a Netlify foi lido na documentação da própria Netlify em 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Verificar o código

Inicie um [relatório de compatibilidade](../migrate.md#the-compatibility-report): este lê o repositório e lista cada um destes elementos com os respetivos ficheiros.

| Na Netlify | Na Figala |
|---|---|
| `[build] command` | `build`, apenas se o detetado não for o correto |
| `[build] publish` de um site estático | um serviço com `type = "static"`; a pasta de saída do build é reconhecida |
| `[build] base` | `root` |
| `netlify/functions/` | rotas da aplicação (route handlers do Next.js, Express, Hono) ou um serviço separado |
| `schedule` de uma função | um serviço com `type = "cron"`, `schedule` (UTC em ambos) e um `command`; o limite de 30 segundos deixa de existir |
| `netlify/edge-functions/` | middleware ou rotas em Node |
| `[[redirects]]`, `[[headers]]` | os da própria framework |
| Netlify Forms (`data-netlify="true"`) | uma rota que recebe o formulário e o envia com o [e-mail da aplicação](../email.md) |
| Netlify Blobs | [armazenamento de ficheiros](../storage.md) com qualquer cliente S3 |
| `URL`, `DEPLOY_PRIME_URL` | uma variável definida por si |

`figala.toml` para um site estático:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Para uma aplicação com um servidor e uma tarefa agendada:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`. Remova o adaptador da Netlify da framework (`@netlify/plugin-nextjs`, `@astrojs/netlify` e semelhantes) e use o respetivo adaptador
para Node; os [guias das frameworks](../frameworks/README.md) mostram como.

## 2. Mover as variáveis

```bash
netlify env:list --plain --context production > .env
```

A Netlify não devolve o valor de uma variável marcada como segredo: obtenha esses valores na sua origem ou crie novos. Depois:

```bash
figala env push .env
```

Todos os valores são guardados como segredos; com um agente, é `set_env`. Sem `--context production`, a Netlify escreve os valores do desenvolvimento local. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

Se os seus dados estiverem noutro fornecedor (Neon, Supabase), pode deixá-los lá e mover apenas a variável. Para uma Netlify Database, este comando mostra a
cadeia de ligação com a palavra-passe:

```bash
netlify database status --branch production --show-credentials
```

A documentação da Netlify não indica se esse endereço responde a partir do exterior da Netlify. Experimente primeiro com `psql`. Se responder:

A Figala copia a base de dados por si e compara o número de linhas de cada tabela em ambos os lados. No painel, é a página
**Migração**; com a API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` é o do relatório de compatibilidade ([como iniciar um](../migrate.md#the-compatibility-report)). A cadeia de ligação é
guardada de forma encriptada e eliminada quando a cópia termina.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois dela não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e novamente imediatamente antes da mudança, para uma base de dados nova. Se a base de dados antiga usar extensões
(`pgvector`, `postgis`), liste-as primeiro em `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

## 4. Verificar e, depois, mudar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego mudar ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, substitua o `CNAME` para `….netlify.app` pelo que a Figala apresenta; para um domínio raiz, remova o registo `A` `75.2.60.5`
e siga [o domínio raiz (apex)](../domains.md#the-apex-domain-examplecom). Se os servidores de nomes forem os da Netlify, mova primeiro a zona para um fornecedor de DNS: a Figala
não aloja zonas DNS.

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **Um servidor, não funções:** os WebSockets funcionam, a memória mantém-se entre pedidos e um pedido não é interrompido pelo limite de tempo de uma função; o
  primeiro byte tem de chegar no prazo de 125 segundos.
- **Um preço fixo, sem créditos.** A Netlify contabiliza a largura de banda, a computação e os pedidos em créditos. Na Figala, o Pro custa 12 € por mês sem IVA, por projeto, com
  a base de dados, 2500 e-mails e 500 GB de tráfego incluídos, e sem taxa por excesso de utilização ([preços](https://figala.dev/pricing.md)).
- **Se tiver apenas um site estático**, o plano gratuito da Netlify pode ser tudo o que precisa: para nos 300 créditos por mês e serve a partir de uma rede global.
  A Figala serve ficheiros estáticos a partir de Nuremberga através do edge da Cloudflare.
- **Sem testes A/B, sem editor visual, sem serviço de identidade.**

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Mova esta aplicação da Netlify para a Figala. Leia primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/netlify.md. Escreva
> o figala.toml, faça a implementação (deploy) e avise-me antes de copiar a base de dados ou alterar o DNS.

<!-- /prompt -->

## Fontes

Lidas em 24 de dezembro de 2026:

- [Configuração baseada em ficheiros](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Variáveis de ambiente](https://docs.netlify.com/build/environment-variables/get-started)
- [Valores secretos](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Funções agendadas](https://docs.netlify.com/build/functions/scheduled-functions)
- [CLI da Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [DNS externo](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Atualizações de preços, abril de 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
