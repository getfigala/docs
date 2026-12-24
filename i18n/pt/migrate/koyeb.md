---
description: Mova uma aplicação da Koyeb para a Figala: serviços e portas em figala.toml, variáveis de ambiente, a base de dados Postgres, o domínio e o que mudou na Koyeb em 2026.
nav: A partir da Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Migrar da Koyeb

A Koyeb juntou-se à Mistral AI em fevereiro de 2026 e anunciou que o seu plano Starter deixa de existir para novos utilizadores, enquanto as organizações existentes mantêm
o que têm. Se quiser mover uma aplicação web e a respetiva base de dados Postgres, este é o caminho para a Figala.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer momento. Esta página é escrita pela Figala; o que
diz sobre a Koyeb foi lido na documentação da própria Koyeb em 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Escrever figala.toml

A Koyeb guarda as definições de um serviço no seu painel de controlo, não num ficheiro, por isso escreva-as uma vez:

| Na Koyeb | Em `figala.toml` |
|---|---|
| um Web Service | um serviço com `primary = true` |
| um Worker | `type = "worker"` (plano Pro e superiores) |
| Build command, Run command | `build`, `start`; omita-os quando o comando detetado for o correto |
| `web:` num `Procfile` | `start` |
| a porta exposta | `port`, ou escute em `PORT` |
| verificação de estado HTTP | `health` |
| um Volume | `volume = { path = "/data", size = "1gb" }` |
| um Database Service | `[databases.db]` com `engine = "postgres"` |
| um Secret | `figala env set KEY=value` |
| escalamento automático, mais regiões | não disponível: `replicas` é um número fixo, numa única região |
| instâncias com GPU | não disponível |

Um exemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`. A documentação da Koyeb não descreve nenhum comando de pré-implementação (pre-deploy) nem cron; na Figala são `predeploy` e um serviço com
`type = "cron"`.

## 2. Mover as variáveis

Nas definições (Settings) do serviço, em **Environment variables and files**, abra **Bulk Edit**: mostra as variáveis como linhas `NAME=VALUE`. Copie-as
para um ficheiro `.env`. Para um valor que provém de um segredo da Koyeb, `koyeb secrets reveal <name>` mostra-o. Omita o endereço da base de
dados, que na Figala provém da base de dados do próprio projeto. Depois:

```bash
figala env push .env
```

Cada valor é guardado como segredo; com um agente, é `set_env`. O código que lê `KOYEB_PUBLIC_DOMAIN` ou `KOYEB_APP_NAME` precisa de um valor definido por si. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

A cadeia de ligação está no separador **Connection Details** do Database Service; o ícone do olho mostra a palavra-passe. Mantenha `sslmode=require` no final.

A Figala copia a base de dados por si e compara o número de linhas de cada tabela em ambos os lados. No painel, é a página
**Migration**; com a API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` é o do relatório de compatibilidade ([como iniciar um](../migrate.md#the-compatibility-report)). A cadeia de ligação é
guardada de forma encriptada e eliminada quando a cópia termina.

Manualmente:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` executa o `psql` do seu computador na base de dados da Figala através de um túnel; não é necessário abrir nada à
internet.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois da cópia não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e novamente imediatamente antes da mudança, para uma base de dados nova. Se a base de dados antiga usar extensões
(`pgvector`, `postgis`), indique-as primeiro em `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

## 4. Verificar e depois mudar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego ser movido ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, substitua o `CNAME` para `….cname.koyeb.app` pelo que a Figala apresenta.

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **Um preço fixo por projeto.** O Pro custa 12 € por mês, sem IVA, para um máximo de 3 serviços em 1 GB de memória, com a base de dados incluída
  ([preços](https://figala.dev/pricing.md)).
- **O plano gratuito** executa um serviço web, uma tarefa cron e uma base de dados Postgres sem cartão, também para uso comercial; a aplicação entra em suspensão após 15
  minutos sem pedidos.
- **Uma única região**, Nuremberga, na Alemanha, e sem GPU. Para servir modelos de IA, a Koyeb continua a ser a opção mais adequada.
- **O e-mail** faz parte da plataforma: [e-mail da aplicação](../email.md) por SMTP.

## Dois meses de crédito

Com a sua última fatura da Koyeb, recebe dois meses de mensalidades da Figala como crédito, uma vez por organização: [como
enviá-la](../migrate.md#migration-credit).

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Mova esta aplicação da Koyeb para a Figala. Leia primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/koyeb.md. Escreva
> figala.toml, implemente (deploy) e avise-me antes de copiar a base de dados ou alterar o DNS.

<!-- /prompt -->

## Fontes

Lidas em 24 de dezembro de 2026:

- [A Koyeb junta-se à Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Variáveis de ambiente](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build a partir do Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Bases de dados](https://www.koyeb.com/docs/databases)
- [Referência da CLI da Koyeb](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domínios](https://www.koyeb.com/docs/run-and-scale/domains)
