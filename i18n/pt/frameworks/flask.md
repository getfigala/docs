---
description: Implementar (deploy) uma aplicação Flask com PostgreSQL em servidores na UE: o figala.toml testado com gunicorn, um comando de migração antes de cada versão, cabeçalhos de proxy, limites e o que fazer quando falha.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Implementar (deploy) Flask na Figala

A Figala executa a sua aplicação Flask com gunicorn em servidores na UE, com uma base de dados PostgreSQL gerida, domínios próprios e
e-mail. Este guia foi verificado com Flask 3.1, gunicorn 27 e psycopg 3.3 em Python 3.13 em 2026-12-24.

O plano gratuito executa uma aplicação com o seu próprio PostgreSQL sem cartão; a aplicação é suspensa após 15 minutos sem pedidos e é reativada
com o pedido seguinte. O Pro custa 12 € por mês por projeto, sem IVA: sem suspensão, um domínio próprio, restauro para qualquer segundo dos últimos 14 dias
([preços](https://figala.dev/pricing.md)).

## Implementar (deploy)

- **A partir da sua pasta:** `npx figala deploy`. A CLI empacota a pasta sem `.env*`, `.git` e os pacotes instalados, faz o build e
  espera até a aplicação estar online. Sem uma conta, implementa na mesma e apresenta um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name` ou `connect_git`); cada push para o branch
  desencadeia uma implementação e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy flask --repo my-app`.

A Figala faz o build com o Railpack: um `requirements.txt`, um `pyproject.toml` com `uv.lock`, `poetry.lock` ou `pdm.lock`, ou um
`Pipfile` fazem com que seja uma aplicação Python. A versão do Python é obtida de `.python-version` ou `runtime.txt`; caso contrário, é a 3.13.

## Configuração

Este `figala.toml` na raiz do repositório é o que executámos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "flask --app app migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `app:app` é o ficheiro e a variável da sua aplicação; com uma factory, é `"app:create_app()"`.
- O gunicorn tem de constar do seu `requirements.txt`: `flask run` é o servidor de desenvolvimento.
- `predeploy` é executado uma vez por implementação com a nova imagem, antes de o tráfego mudar; se falhar, a versão antiga continua a
  servir pedidos. Aqui é um comando da própria aplicação (`@app.cli.command("migrate")`); com Flask-Migrate, é `flask db upgrade`.

A verificação de estado (`health`) tem de responder 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.
## Flask na Figala

- **A base de dados** é criada com a primeira implementação e `DATABASE_URL` é um endereço `postgresql://` normal, que o psycopg 3
  aceita tal como está. Com SQLAlchemy e psycopg 3, substitua `postgresql://` por `postgresql+psycopg://`.
- **HTTPS atrás do proxy:** a Figala termina o HTTPS no edge e reencaminha o esquema original. Para `url_for(..., _external=True)`
  e redirecionamentos seguros, envolva a aplicação uma vez:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **A chave de sessão:** `SECRET_KEY = { generate = "secret" }` em `[services.web.env]` cria uma na primeira implementação e
  mantém-na daí em diante.
- **Memória:** cada worker do gunicorn é um processo próprio. Dois workers de uma aplicação pequena cabem nos 512 MB do plano gratuito; adicione threads
  (`--threads 4`) antes de adicionar workers.
- **Trabalho em segundo plano** (a partir do plano Pro): um segundo serviço com o seu próprio `start`, por exemplo `celery -A app worker`, no mesmo
  `figala.toml`. O broker é um contentor Valkey ao lado, acessível em `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **Os ficheiros carregados** não permanecem no disco da aplicação após uma implementação: utilize o [armazenamento de ficheiros](../storage.md) ou um volume.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto. Mais informações: [Variáveis e segredos](../variables.md).
- Uma nova variável é um segredo (mascarado, nunca mais apresentado), a menos que o seu nome tenha um prefixo público.

## Quanto tempo demora

A nossa aplicação de teste passou de `figala deploy` a um endereço online em 2 minutos e 27 segundos em 2026-12-24, num projeto que já tinha feito o build de uma aplicação Python
anteriormente. O primeiro build de um projeto demora 4 a 6 minutos, porque descarrega e descompacta a imagem de build.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: o gunicorn não consta de `requirements.txt`, a aplicação escuta em `127.0.0.1` em vez de `0.0.0.0` ou o nome do módulo
  em `start` está errado.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
- Os números que todas as aplicações têm de respeitar (tamanho dos pedidos, memória de build, a sandbox): [Limites](../limits.md).
