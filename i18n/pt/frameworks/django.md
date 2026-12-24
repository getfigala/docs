---
description: Implementar (deploy) uma aplicação Django com PostgreSQL em servidores na UE: o figala.toml testado com gunicorn, WhiteNoise e migrações, uma chave secreta gerada, CSRF atrás do proxy, o utilizador administrador, limites e o que fazer quando falha.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Implementar Django na Figala

A Figala executa a sua aplicação Django com gunicorn em servidores na UE, com uma base de dados PostgreSQL gerida, domínios próprios e
e-mail. Este guia foi verificado com Django 6.1, gunicorn 27 e psycopg 3.3 em Python 3.13 em 2026-11-19.

O plano gratuito executa uma aplicação com o seu próprio PostgreSQL sem cartão; a aplicação é suspensa após 15 minutos sem pedidos e reativada
com o pedido seguinte. O Pro custa 12 € por mês por projeto, sem IVA: sem suspensão, um domínio próprio, restauro para qualquer segundo dos últimos 14 dias
([preços](https://figala.dev/pricing.md)).

## Implementar

- **A partir da sua pasta:** `npx figala deploy`. A CLI empacota a pasta sem `.env*`, `.git` e pacotes instalados, faz o build e
  espera até a aplicação estar online. Sem conta, implementa na mesma e apresenta um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name` ou `connect_git`); cada push para o branch
  é implementado e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy django --repo my-app`.

A Figala faz o build com o Railpack: um `requirements.txt`, um `pyproject.toml` com `uv.lock`, `poetry.lock` ou `pdm.lock`, ou um
`Pipfile` faz com que seja uma aplicação Python. A versão do Python vem de `.python-version` ou `runtime.txt`; caso contrário, é a 3.13.

## Configuração

Este `figala.toml` na raiz do repositório é o que o modelo utiliza (o `predeploy` do modelo também repete a tentativa duas vezes, porque uma base de dados
criada há um minuto ainda pode reiniciar):

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
build = "python manage.py collectstatic --noinput"
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "python manage.py migrate --noinput"
health = "/health/"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
DJANGO_SECRET_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

- `config.wsgi` é o pacote que contém o seu `wsgi.py`.
- `predeploy` é executado uma vez por implementação (deployment) com a nova imagem, antes de o tráfego mudar; se uma migração falhar, a versão antiga
  continua a servir pedidos.
- A chave secreta gerada é criada na primeira implementação e mantém-se igual a partir daí.

A verificação de estado (`health`) tem de responder 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.
## Django na Figala

- **As definições que importam** atrás do proxy da Figala:

  ```python
  import os

  SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "")
  DEBUG = os.environ.get("DJANGO_DEBUG") == "1"
  ALLOWED_HOSTS = ["*"]  # Figala routes only your project's addresses to the app; list your domains if you like
  PUBLIC_URL = os.environ.get("FIGALA_PUBLIC_URL", "")
  CSRF_TRUSTED_ORIGINS = [PUBLIC_URL] if PUBLIC_URL else []
  SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
  SESSION_COOKIE_SECURE = CSRF_COOKIE_SECURE = not DEBUG
  ```

  Com um domínio próprio, adicione-o a `CSRF_TRUSTED_ORIGINS`; caso contrário, o formulário de início de sessão da administração responde 403.
- **A base de dados:** `DATABASE_URL` é um endereço `postgresql://` normal; `dj-database-url` ou algumas linhas com `urllib.parse` convertem-no
  na entrada `DATABASES`.
- **Ficheiros estáticos:** o WhiteNoise serve-os a partir da aplicação (`whitenoise.middleware.WhiteNoiseMiddleware` logo a seguir a
  `SecurityMiddleware`); `collectstatic` é executado no build.
- **O utilizador administrador:** `figala run -- python manage.py createsuperuser` executa o comando na sua máquina com as variáveis
  do serviço e acede à base de dados através de um túnel.
- **Os ficheiros multimédia carregados** não permanecem no disco da aplicação após uma implementação: utilize o [armazenamento de ficheiros](../storage.md) com
  `django-storages`, ou um volume.
- **Celery** (a partir do plano Pro): um segundo serviço com `start = "celery -A config worker"` no mesmo `figala.toml`; o broker é um
  contentor Valkey ao lado, como no [guia do Flask](flask.md#flask-on-figala).

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto. Mais informações: [Variáveis e segredos](../variables.md).
- Uma nova variável é um segredo (ocultado, nunca mais apresentado), a menos que o seu nome tenha um prefixo público.

## Quanto tempo demora

O modelo ficou online a partir de uma pasta em menos de 5 minutos num build a frio (229 a 287 segundos, 2026-11-19); os builds posteriores reutilizam a
cache.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: o nome do pacote em `start` está errado, `collectstatic` falha porque uma definição precisa de uma variável que o build não
  tem (atribua-lhe um valor predefinido), ou o caminho da verificação de estado não tem barra final e responde com um redirecionamento.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
- Os valores que todas as aplicações têm de respeitar (tamanho dos pedidos, memória do build, a sandbox): [Limites](../limits.md).
