---
description: Implementar (deploy) uma aplicação FastAPI com PostgreSQL em servidores na UE: o figala.toml testado com uvicorn, migrações antes de cada versão, ligações assíncronas, limites e o que fazer quando falha.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# Implementar (deploy) FastAPI na Figala

A Figala executa a sua aplicação FastAPI como servidor na UE, com uma base de dados PostgreSQL gerida, domínios próprios e e-mail. Este
guia foi verificado com FastAPI 0.168, uvicorn 0.58 e asyncpg 0.32 em Python 3.13 em 2026-12-24.

O plano gratuito executa uma aplicação com o seu próprio PostgreSQL sem cartão; a aplicação adormece após 15 minutos sem pedidos e acorda com
o pedido seguinte. O Pro custa 12 € por mês por projeto, sem IVA: sem adormecimento, um domínio próprio, restauro para qualquer segundo dos últimos 14 dias
([preços](https://figala.dev/pricing.md)).

## Implementar (deploy)

- **A partir da sua pasta:** `npx figala deploy`. A CLI empacota a pasta sem `.env*`, `.git` e os pacotes instalados, faz o build e
  espera até a aplicação estar online. Sem conta, implementa na mesma e apresenta um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name` ou `connect_git`); cada push para o branch
  é implementado e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy fastapi --repo my-app`.

A Figala faz o build com o Railpack: um `requirements.txt`, um `pyproject.toml` com `uv.lock`, `poetry.lock` ou `pdm.lock`, ou um
`Pipfile` fazem com que seja uma aplicação Python. A versão do Python vem de `.python-version` ou `runtime.txt`; caso contrário, é a 3.13.

## Configuração

Este `figala.toml` na raiz do repositório é o que executámos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "uvicorn main:app --host 0.0.0.0 --port $PORT --forwarded-allow-ips '*'"
predeploy = "python migrate.py"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `main:app` é o ficheiro e a variável da sua aplicação; para um pacote é, por exemplo, `app.main:app`.
- `--forwarded-allow-ips '*'` faz com que o uvicorn leia o esquema original, para que os redirecionamentos e `request.url` indiquem `https`. Só
  o proxy da Figala e os serviços do próprio projeto conseguem aceder à aplicação, pelo que confiar neles é seguro aqui.
- `predeploy` é executado uma vez por implementação (deployment) com a nova imagem, antes da mudança do tráfego; se falhar, a versão antiga continua
  a servir. Com o Alembic é `alembic upgrade head`.

A verificação de estado (`health`) tem de responder 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.
## FastAPI na Figala

- **A base de dados** é criada com a primeira implementação (deployment), e `DATABASE_URL` é um endereço `postgresql://` normal. O asyncpg aceita-o
  tal como está:

  ```python
  import os
  from contextlib import asynccontextmanager

  import asyncpg
  from fastapi import FastAPI


  @asynccontextmanager
  async def lifespan(app: FastAPI):
      app.state.pool = await asyncpg.create_pool(os.environ["DATABASE_URL"], min_size=1, max_size=5)
      yield
      await app.state.pool.close()


  app = FastAPI(lifespan=lifespan)


  @app.get("/health")
  async def health():
      await app.state.pool.fetchval("select 1")
      return {"ok": True}
  ```

- **O SQLAlchemy** precisa do driver no endereço: substitua `postgresql://` por `postgresql+asyncpg://` (assíncrono) ou
  `postgresql+psycopg://` nas suas definições.
- **Mais workers:** `--workers 2` inicia dois processos; cada um tem o seu próprio pool de ligações e a sua própria memória. No plano gratuito
  (512 MB), um worker é o ponto de partida certo.
- **Trabalho em segundo plano:** um segundo serviço com o seu próprio `start` no mesmo `figala.toml`, ou um serviço `cron`. O plano gratuito tem espaço
  para um serviço web e uma tarefa cron; um worker permanente precisa do Pro.
- **Pesquisa vetorial:** `extensions = ["pgvector"]` em `[databases.db]`.
- **WebSockets e server-sent events** funcionam; envie um heartbeat pelo menos a cada 30 segundos.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto. Mais informações: [Variáveis e segredos](../variables.md).
- Uma nova variável é um segredo (mascarado, nunca mais apresentado), a menos que o seu nome tenha um prefixo público.

## Quanto tempo demora

A nossa aplicação de teste passou de `figala deploy` a um endereço online em 5 minutos e 47 segundos em 2026-12-24, com um armazenamento de builds vazio: o primeiro
build descarrega e descompacta a imagem de build e o Python. A segunda implementação (deployment) da mesma aplicação, com os pacotes instalados reutilizados, demorou 2 minutos e 3 segundos.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta em `127.0.0.1` em vez de `0.0.0.0`, o nome do módulo em `start` está errado, ou um pacote precisa de uma
  biblioteca de sistema que não está na imagem (nesse caso, use um `Dockerfile`).
- Logs: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
- Os valores que todas as aplicações têm de respeitar (tamanho dos pedidos, memória de build, a sandbox): [Limites](../limits.md).
