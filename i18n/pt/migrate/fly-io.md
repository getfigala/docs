---
description: Mover uma aplicação do Fly.io para a Figala: fly.toml como figala.toml, segredos, Managed Postgres através de fly mpg proxy, volumes, tarefas agendadas, o domínio e o que é diferente.
nav: A partir do Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Migrar do Fly.io

Uma aplicação do Fly.io é normalmente um Dockerfile e um `fly.toml`. A Figala faz o build do mesmo Dockerfile; o `fly.toml` passa a `figala.toml`, e a
base de dados é movida através do proxy do próprio Fly.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer momento. Esta página é escrita pela Figala; o que
diz sobre o Fly.io foi lido na documentação do próprio Fly.io em 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Converter o fly.toml em figala.toml

Se o ficheiro não estiver no repositório, `fly config save -a <app>` escreve-o.

| Em `fly.toml` | Em `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; um ficheiro com o nome `Dockerfile` na raiz é encontrado sem esta opção |
| `[http_service] internal_port` | `port`, ou omita-o e escute em `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | um serviço para cada um: o processo web com `primary = true`, os outros com `type = "worker"` (plano Pro e superiores) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, Machines agendadas | um serviço com `type = "cron"`, `schedule` (UTC) e `command` |
| Managed Postgres | `[databases.db]` com `engine = "postgres"` |
| `<app>.internal` | o nome do serviço como nome de anfitrião, dentro do projeto |
| `primary_region`, `fly scale count` em mais regiões | não disponível: uma região, `replicas` para mais instâncias |

Um exemplo completo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`.

## 2. Mover as variáveis

O Fly mostra o nome de um segredo, nunca o seu valor. A sua aplicação em execução tem-nos no respetivo ambiente:

```bash
fly ssh console -a <app> -C printenv > .env
```

Mantenha no ficheiro apenas as suas próprias variáveis: elimine `FLY_*`, `PATH`, `HOME` e semelhantes, bem como `DATABASE_URL`, que na Figala vem da base de dados
do próprio projeto. Depois:

```bash
figala env push .env
```

Todos os valores são guardados como segredos; com um agente, é `set_env`. O código que lê `FLY_REGION`, `FLY_APP_NAME` ou `PRIMARY_REGION` precisa de um valor definido por si, ou a linha pode ser removida. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

O Managed Postgres do Fly não é acessível a partir da internet, por isso copie-o a partir do seu próprio computador. Num terminal:

```bash
fly mpg proxy <cluster id>
```

Fica à escuta em `localhost:16380`. Noutro, com o utilizador, a palavra-passe e o nome da base de dados do cluster:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` executa o `psql` do seu computador na base de dados da Figala através de um túnel; não é necessário abrir nada à
internet.

Para o Fly Postgres mais antigo, não gerido, é `fly proxy 5432 -a <database app>`.

No fim, compare o número de linhas das suas tabelas mais importantes: `figala db query "select count(*) from users"`.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois da cópia não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e novamente logo antes da mudança, para uma base de dados nova. Se a base de dados antiga usar extensões
(`pgvector`, `postgis`), indique-as primeiro em `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

## 4. Verificar e depois mudar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego ser movido ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, remova os registos `A` e `AAAA` do Fly para esse nome e defina o `CNAME` que a Figala apresenta. Para o domínio raiz, consulte
[o domínio raiz (apex)](../domains.md#the-apex-domain-examplecom).

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **Uma região.** Se a sua aplicação é executada perto dos utilizadores em vários continentes, esse é o ponto forte do Fly, e a Figala não o substitui. A Figala
  funciona em Nuremberga, na Alemanha, atrás do edge da Cloudflare.
- **Um preço fixo em vez de utilização.** O Pro custa 12 € por mês sem IVA por projeto, com a base de dados incluída.
  [Figala vs Fly.io](https://figala.dev/compare/fly) calcula três cargas de trabalho linha a linha, também nos casos em que o Fly.io é mais barato.
- **Sem máquina virtual:** as aplicações são executadas como contentores sob gVisor. Não há `ssh` para a aplicação; as [tarefas pontuais](../cli.md#figala-job) executam um comando
  com a imagem e as variáveis da versão online.
- **Apenas HTTP, WebSocket e SSE** entram a partir da internet: um serviço TCP ou UDP em bruto não pode ser movido.
- **A base de dados** tem restauro para um momento exato no Pro: qualquer segundo dos últimos 14 dias.

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Move esta aplicação do Fly.io para a Figala. Lê primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/fly-io.md. Escreve o
> figala.toml, implementa (deploy) e avisa-me antes de copiares a base de dados ou alterares o DNS.

<!-- /prompt -->

## Fontes

Lidas em 24 de dezembro de 2026:

- [Referência do fly.toml](https://docs.fly.io/reference/configuration)
- [Segredos](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: criar e ligar](https://docs.fly.io/postgres/create-and-connect)
- [Agendamento de tarefas](https://docs.fly.io/blueprints/task-scheduling)
- [Domínios próprios](https://docs.fly.io/networking/custom-domain)
