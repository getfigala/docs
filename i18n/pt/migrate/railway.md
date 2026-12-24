---
description: Mover um projeto da Railway para a Figala: railway.json ou railway.toml como figala.toml, variáveis, Postgres da Railway com verificação do número de linhas, volumes, cron, o domínio e o que é diferente.
nav: A partir da Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Migrar da Railway

Um projeto da Railway passa para a Figala serviço a serviço: o mesmo comando de arranque, a mesma ferramenta de build (ambas usam o Railpack), uma base de dados
Postgres e as respetivas variáveis.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer momento. Esta página é escrita pela Figala; o que
diz sobre a Railway foi lido na documentação da própria Railway em 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Escrever o figala.toml

A Railway lê `railway.json` e `railway.toml` até 1 de janeiro de 2027; depois disso, só conta o seu ficheiro mais recente `.railway/railway.ts`. Se tiver
de reescrever o ficheiro de qualquer forma, eis no que cada chave se transforma na Figala:

| Na Railway | Em `figala.toml` |
|---|---|
| um serviço do projeto | `[services.<name>]`; o público recebe `primary = true` |
| `build.buildCommand` | `build`, apenas se o detetado não for o correto |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | um serviço com `type = "cron"`, `schedule` (UTC) e `command` |
| `deploy.numReplicas` | `replicas` |
| um volume | `volume = { path = "/data", size = "1gb" }` |
| o serviço Postgres | `[databases.db]` com `engine = "postgres"` |
| o serviço Redis | `engine = "valkey"` se for a única base de dados, ou um contentor Valkey ao lado do Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: a mesma sintaxe, com o nome que deu à base de dados |
| rede privada (`<service>.railway.internal`) | `<service>` como nome de anfitrião, dentro do projeto |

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

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`. Tal como na Railway, a aplicação escuta em `PORT`. Um worker precisa do plano Pro; o plano gratuito executa um serviço
web e uma tarefa cron.

## 2. Mover as variáveis

```bash
railway variable list --kv -s <service> > .env
```

Remova do ficheiro `DATABASE_URL` e os outros endereços dos serviços da própria Railway: na Figala, estes vêm dos recursos do próprio
projeto. Depois:

```bash
figala env push .env
```

Cada valor é guardado como segredo; com um agente, é `set_env`. O código que lê `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` ou `RAILWAY_GIT_COMMIT_SHA` precisa de um valor definido por si. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

As bases de dados da Railway são privadas por predefinição. Para a cópia, adicione **Public Access** nas Settings do serviço Postgres, em Networking; o
endereço fica então na variável `DATABASE_PUBLIC_URL`. A Railway cobra o tráfego que sai da base de dados. Desative novamente o acesso depois da
mudança.

A Figala copia a base de dados por si e compara o número de linhas de cada tabela em ambos os lados. No painel, é a página
**Migration**; com a API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` é o do relatório de compatibilidade ([como iniciar um](../migrate.md#the-compatibility-report)). A cadeia de ligação é
guardada de forma encriptada e eliminada quando a cópia termina.

Manualmente:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` executa o `psql` do seu computador na base de dados da Figala através de um túnel; nada tem de ser aberto à
Internet.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois dela não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e novamente logo antes da mudança, para uma base de dados nova. Se a base de dados antiga usar extensões
(`pgvector`, `postgis`), indique-as primeiro em `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

## 4. Verificar e depois mudar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego mudar ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, substitua o `CNAME` para a Railway pelo que a Figala apresenta e elimine o registo `TXT` de verificação da própria Railway
depois da mudança.

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **Um preço fixo em vez de utilização.** A Railway cobra memória, processador, volume e tráfego pela utilização. Na Figala, o Pro custa 12 € por mês,
  sem IVA, por projeto, com a base de dados, e não aumenta: no limite, a aplicação abranda ou reinicia, e recebe um aviso aos 80%.
  [Figala vs Railway](https://figala.dev/compare/railway) calcula três cargas de trabalho linha a linha, incluindo os casos em que a Railway é mais barata.
- **A memória tem um teto.** A Railway deixa um serviço crescer com a carga. Na Figala, os serviços de um projeto partilham a memória do plano: 1 GB no Pro,
  4 GB no Business. Para uma aplicação com picos curtos e elevados, a faturação baseada na utilização pode ser mais adequada.
- **Uma região**, Nuremberga, na Alemanha.
- **O e-mail** faz parte da plataforma: [e-mail da aplicação](../email.md) por SMTP.
- **Agentes:** a Figala tem um [servidor MCP alojado](../mcp.md) e uma CLI com saída em JSON; um agente pode implementar (deploy) antes de alguém iniciar sessão, e você
  pode [reivindicar a aplicação](../claim.md) com um link.

## Dois meses de crédito

Com a sua última fatura da Railway, recebe dois meses de mensalidades da Figala como crédito, uma vez por organização: [como
enviá-la](../migrate.md#migration-credit).

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Move esta aplicação da Railway para a Figala. Lê primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/railway.md. Escreve
> o figala.toml, implementa (deploy) e avisa-me antes de copiares a base de dados ou de alterares o DNS.

<!-- /prompt -->

## Fontes

Lidas em 24 de dezembro de 2026:

- [Infraestrutura como código, com o fim de railway.json e railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Referência da configuração como código](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL na Railway](https://docs.railway.com/databases/postgresql)
- [Verificações de estado e a variável PORT](https://docs.railway.com/deployments/healthchecks)
- [Trabalhar com domínios](https://docs.railway.com/networking/domains/working-with-domains)
- [Referência de variáveis](https://docs.railway.com/variables/reference)
