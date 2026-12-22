---
description: Variáveis de ambiente na Figala: segredos por omissão, prefixos públicos, valores em tempo de build, âmbitos, referências a bases de dados e a outros serviços, segredos gerados e as variáveis automáticas.
nav: Variáveis e segredos
updated: 2026-11-20
source: variables.md
source_hash: aaa2802f7b5c4ef7
translation: machine
---
# Variáveis e segredos

A configuração que não é código fica em variáveis: chaves, palavras-passe, endereços, feature flags. Uma nova variável é um
**segredo**, a não ser que o nome tenha um prefixo público: o valor de um segredo é cifrado, ocultado no registo do build e
nunca é devolvido pela API, pela CLI nem por uma ferramenta MCP.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Com MCP: `set_env` e `get_env`. Uma alteração entra em vigor na implementação seguinte; `figala redeploy` volta a implementar
a versão online sem build.

## Prefixos públicos e tempo de build

Os nomes que começam por `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` ou `GATSBY_`
não são secretos e também são passados ao build, porque a framework coloca-os no código que o browser recebe.
Alterar um deles exige um novo build (`figala deploy`, ou um push). Qualquer outra variável pode ser disponibilizada ao build
com `--build`.

## Âmbitos

Uma variável pertence a um serviço (por omissão), a um ambiente, a um projeto ou à organização (`--scope`). Prevalece a
mais restrita: o valor de um serviço substitui o do ambiente, que por sua vez substitui o do projeto.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Referências

Um valor pode apontar para outro recurso do mesmo ambiente com `${{name.KEY}}`. É resolvido em cada implementação,
pelo que tem sempre o valor atual; uma referência a um segredo é, ela própria, um segredo.

| Referência | Valor |
|---|---|
| `${{db.DATABASE_URL}}` | a base de dados `db` ([Bases de dados](databases.md#the-variables-the-app-gets) lista todas as chaves) |
| `${{api.PRIVATE_URL}}` | `http://api`: o serviço `api` dentro da rede do projeto |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: o endereço público de `web` |
| `${{files.S3_BUCKET}}` | o bucket `files` e as respetivas chaves `S3_*` ([Armazenamento de ficheiros](storage.md)) |
| `${{mail.SMTP_URL}}` | e-mail da aplicação com a credencial SMTP própria do serviço ([E-mail da aplicação](email.md)) |

Uma referência desconhecida faz falhar a implementação com `deploy.variables_unresolved`; a versão anterior continua em execução.

## No figala.toml

Os valores não secretos e as referências podem ficar no ficheiro; os segredos nunca.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` cria um segredo aleatório (64 caracteres hexadecimais) na primeira implementação e mantém-no
depois: os modelos usam-no para chaves de sessão e de cifra.

## Variáveis automáticas

Todos os serviços recebem estas variáveis; os nomes estão reservados, tal como todos os nomes que começam por `FIGALA_`.

| Variável | Valor |
|---|---|
| `PORT` | a porta em que a aplicação deve escutar, em `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production`, ou o nome da pré-visualização (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | o id da implementação em execução |
| `FIGALA_PUBLIC_URL` | o endereço público do serviço, se tiver um |

## Desenvolvimento local

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` não escreve segredos no disco e acede à base de dados através de um túnel local.
