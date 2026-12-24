---
description: Mover aplicações de um servidor Coolify autoalojado para a Figala: recursos como serviços, Docker Compose, variáveis de ambiente, a base de dados Postgres, tarefas agendadas, o domínio e quando continuar no Coolify.
nav: A partir do Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Migrar do Coolify

O Coolify executa as suas aplicações num servidor mantido por si. Mudar para a Figala significa que o servidor, as suas atualizações, as suas cópias de segurança e a sua monitorização deixam de
estar a seu cargo. As aplicações em si mudam pouco: a Figala faz o build do mesmo Dockerfile, do mesmo ficheiro Compose e dos mesmos projetos Railpack.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer altura. Esta página foi escrita pela Figala; o que
diz sobre o Coolify foi lido na documentação do próprio Coolify a 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Escrever o figala.toml

| No Coolify | Na Figala |
|---|---|
| uma aplicação a partir do Git, com build feito pelo Nixpacks ou pelo Railpack | um serviço; o Railpack deteta-o, na maioria dos casos sem configuração |
| uma aplicação com um Dockerfile | o mesmo `Dockerfile` |
| um recurso Docker Compose | `figala init --from docker-compose.yml` escreve o `figala.toml` ([Docker Compose](../docker-compose.md)) |
| uma imagem pronta | `type = "image"` com uma tag exata |
| Ports Exposes | `port`, ou escutar em `PORT` |
| Comando de pré-implementação (pre-deployment) | `predeploy`: é executado na nova imagem antes da troca; o Coolify executa-o no contentor antigo |
| Comando de pós-implementação (post-deployment) | uma [tarefa pontual](../cli.md#figala-job) |
| Tarefas agendadas (Scheduled Tasks) | um serviço com `type = "cron"`, `schedule` e `command`; o agendamento da Figala é em UTC, o do Coolify segue o fuso horário do servidor |
| Armazenamento persistente (Persistent storage) | `volume = { path = "/data", size = "1gb" }`, ou [armazenamento de ficheiros](../storage.md) |
| um recurso Postgres | `[databases.db]` com `engine = "postgres"` |
| um serviço de um clique (n8n, Umami, …) | um dos [modelos](https://figala.dev/templates), ou a respetiva imagem |

Um exemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`. Um projeto na Figala é uma aplicação com os seus serviços e uma base de dados; crie um projeto para cada aplicação do servidor.

## 2. Mover as variáveis

Na página **Environment Variables** do recurso, mude para a vista Developer: mostra todos os valores no formato `.env`. Copie-os para um
ficheiro `.env`. Um valor bloqueado não pode voltar a ser lido: obtenha-o na origem ou crie um novo. Remova o endereço da base de dados, que
na Figala vem da base de dados do próprio projeto. Depois:

```bash
figala env push .env
```

Todos os valores são guardados como segredos; com um agente, é `set_env`. O código que lê `COOLIFY_URL`, `COOLIFY_FQDN` ou uma variável `SERVICE_FQDN_…` precisa de um valor definido por si. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

O servidor é seu, pelo que não é preciso abrir nada. Por SSH, com o nome do contentor da base de dados:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` executa o `psql` do seu computador na base de dados da Figala através de um túnel; não é preciso abrir nada à
Internet.

Depois, compare o número de linhas das suas tabelas mais importantes: `figala db query "select count(*) from users"`. Um ficheiro de cópia de segurança
criado pelo Coolify está no formato personalizado do `pg_dump`; `pg_restore --no-owner --no-acl -f dump.sql <file>` converte-o em SQL.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois dela não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e outra vez imediatamente antes da troca, para uma base de dados nova. Se a base de dados antiga usar extensões
(`pgvector`, `postgis`), indique-as primeiro no `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

## 4. Verificar e depois mudar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego mudar ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, remova o registo `A` que aponta para o seu servidor e defina o `CNAME` que a Figala apresenta. Para o domínio raiz, consulte
[o domínio raiz (apex)](../domains.md#the-apex-domain-examplecom).

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## Quando continuar no Coolify

- **Muitas aplicações pequenas num só servidor:** o servidor custa o mesmo, seja qual for o número de aplicações que executa. Para uma agência com dez sites pequenos, o Coolify é
  mais barato; [Figala vs. Coolify](https://figala.dev/compare/coolify) mostra os números.
- **Precisa de root**, de portas TCP ou UDP diretas, de uma GPU ou de software que exige uma máquina inteira.
- **Gosta de gerir servidores**, e alguém o substitui quando está de férias.

O que a Figala faz em vez de si: atualizações do sistema e da base de dados, cópias de segurança com um teste de restauro, certificados, monitorização, isolamento
entre aplicações com gVisor e entrega de e-mail. O Pro custa 12 € por mês sem IVA por projeto.

## Com um agente de IA

Cole isto no Claude Code, no Codex, no Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Mova esta aplicação do Coolify para a Figala. Leia primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/coolify.md. Escreva o
> figala.toml, faça a implementação (deploy) e avise-me antes de copiar a base de dados ou de alterar o DNS.

<!-- /prompt -->

## Fontes

Lidas a 24 de dezembro de 2026:

- [Variáveis de ambiente](https://coolify.io/docs/applications/configuration/environment-variables)
- [Configuração geral: build packs, pré e pós-implementação (deployment)](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Cópias de segurança](https://coolify.io/docs/databases/backups)
- [Tarefas agendadas](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domínios](https://coolify.io/docs/core/networking/domains)
