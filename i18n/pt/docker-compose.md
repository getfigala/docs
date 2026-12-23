---
description: Transforme um docker-compose.yml num figala.toml e implemente-o: contentores como serviços, Postgres, MariaDB ou Redis como base de dados gerida, palavras-passe como referências e uma lista do que não tem equivalente.
nav: Implementar a partir do Docker Compose
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Implementar a partir de um ficheiro Docker Compose

A Figala lê o seu `docker-compose.yml` e escreve o [`figala.toml`](/docs/figala-toml) correspondente. Verifica-se o ficheiro
e, em seguida, faz-se a implementação (deployment). A conversão não cria nada e não precisa de conta.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

A resposta traz o ficheiro em `data.toml`, o que é preciso saber sobre ele em `data.notes` e as variáveis que tem de definir
por si em `data.set_after`. Para escrever o ficheiro num só passo:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

Com a CLI (0.3.0 ou mais recente), o equivalente é `figala init` na pasta do ficheiro Compose, ou
`figala init --from docker-compose.prod.yml` para outro ficheiro. Um agente ligado ao servidor MCP chama
`validate_config` com o texto do ficheiro em `compose`.

## O que se transforma em quê

| No Compose | Na Figala |
|---|---|
| um serviço com `ports` | um serviço público com o seu próprio endereço HTTPS |
| um serviço sem `ports` | um worker, acessível apenas dentro do projeto pelo seu próprio nome |
| `build` | o mesmo Dockerfile, com o build feito na Figala |
| `image` | a mesma imagem; a nota avisa se a tag faltar ou for `latest` |
| o contentor `postgres`, `mariadb` ou `mysql` | a [base de dados](/docs/databases) gerida do projeto, com cópias de segurança |
| `redis` ou `valkey` ao lado dela | um contentor dentro do projeto; a base de dados gerida, se não houver outra |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` e semelhantes | referências à base de dados gerida: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` e cadeias aleatórias semelhantes | um segredo gerado, partilhado pelos serviços que já o partilhavam |
| outras palavras-passe e chaves de API | omitidas e listadas: são definidas por si com `figala env set` |
| `http://localhost:8000` para uma porta publicada | o endereço público desse serviço: `${{web.PUBLIC_URL}}` |
| um volume com nome, ou uma pasta montada a partir do anfitrião | um volume; o conteúdo não é copiado |
| um serviço de migração de execução única com a mesma imagem | `predeploy`: é executado uma vez antes de cada nova versão |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | omitidos: a plataforma faz esse trabalho |

Nenhuma palavra-passe do ficheiro Compose passa para o `figala.toml` ou para a resposta.

## Um exemplo

```yaml docker-compose.yml
services:
  web:
    build: .
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
      STRIPE_API_KEY: ${STRIPE_API_KEY}
      SITE_URL: http://localhost:8000
  worker:
    build: .
    command: celery -A app worker
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
  db:
    image: postgres:17
  cache:
    image: redis:8
  proxy:
    image: traefik:v3.6
```

transforma-se em

```toml figala.toml
project = "my-app"

[services.web]
type = "web"
primary = true
dockerfile = "Dockerfile"
port = 8000

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = { generate = "secret" }
SITE_URL = "${{web.PUBLIC_URL}}"

[services.worker]
type = "worker"
dockerfile = "Dockerfile"
start = "celery -A app worker"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = "${{web.SECRET_KEY}}"

[services.cache]
type = "worker"
image = "docker.io/library/redis:8"
port = 6379
size = "256mb"

[databases.db]
engine = "postgres"
version = "17"
```

`STRIPE_API_KEY` está em `set_after`, e o proxy consta das notas como omitido.

## Implementar o projeto

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` aplica o `figala.toml`: cria os serviços e a base de dados, inicia os serviços que são executados a partir de uma
imagem e, em seguida, faz o build do principal. Todos os outros serviços cujo build é feito a partir da pasta são implementados com `--service`. Uma
variável produz efeito com a implementação seguinte.

Este projeto precisa do plano Pro: o plano gratuito tem um serviço web e um serviço cron por projeto, e o Pro tem espaço
para três serviços ao lado da base de dados.

## O que não é transferido

- **Os dados.** Carregue a base de dados Postgres antiga como em [Migrar a partir de outra plataforma](/docs/migrate), ou com `pg_restore`
  através de `figala db connect`. O conteúdo dos volumes não é copiado.
- **Ficheiros individuais montados a partir do anfitrião** (`./nginx.conf:/etc/nginx/nginx.conf`): coloque-os na imagem com `COPY`.
- **O socket do Docker, a rede do anfitrião, contentores privilegiados, portas UDP.** As aplicações são executadas isoladas umas das outras em gVisor;
  um contentor que gere outros contentores não funciona.
- **`profiles`, `include` e `extends`**: os serviços associados a um perfil são omitidos e os ficheiros incluídos não são lidos. Junte-os
  primeiro com `docker compose config`.
- **Mais do que um volume por serviço**: o primeiro é mantido e a nota indica os outros.

O ficheiro Compose pode ter, no máximo, 64 KiB e, no máximo, 30 serviços.
