---
description: Pré-visualizações de pull requests na Figala: um ambiente com endereço e base de dados próprios para cada pull request, proteção, forks, suspensão e os limites.
nav: Pré-visualizações
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Pré-visualizações

Com um repositório GitHub ligado, cada pull request recebe o seu próprio ambiente: os serviços construídos a partir do head
do pull request, com o seu próprio endereço e, se a produção tiver uma base de dados, uma base de dados vazia própria. Quando o pull
request é fechado, a pré-visualização e a sua base de dados são eliminadas. As pré-visualizações estão disponíveis nos planos Pro, Business, Studio e Agency.

| O quê | Valor |
|---|---|
| Nome do ambiente | `pr-<number>` |
| Endereço | `<service>--<project>--pr-<number>.figala.app` |
| Tamanho | 384 MB de memória para a aplicação, 128 MB para a base de dados |
| Ativas ao mesmo tempo | Pro 1 por projeto, Business 3; Studio 2 e Agency 5 em toda a organização |
| Suspensão | após 24 horas sem pedidos; o primeiro pedido reativa-a |

O pull request recebe um comentário, que é atualizado com o endereço e o estado, além de uma verificação (check) e de uma implementação (deployment) no GitHub.

## Configuração

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: a base de dados da pré-visualização começa vazia (`empty`); execute as suas migrações e o seed em `predeploy`. Ainda não é
  possível copiar dados de produção para uma pré-visualização.
- `protection`: quem pode abrir uma pré-visualização. `none` (qualquer pessoa com o endereço), `figala-login` (membros da organização,
  depois de iniciarem sessão) ou `password` (defina a palavra-passe com `figala previews protect <pr> password --stdin`, nunca no
  ficheiro).

## Variáveis

Uma pré-visualização recebe as variáveis da organização, do projeto e do seu próprio ambiente, nunca as da produção.
Defina valores exclusivos das pré-visualizações com `--scope environment --env pr-12`, ou ao nível do projeto para todas as pré-visualizações.

## Pull requests de forks

Não é feito o build de nada que venha de um fork até que um proprietário ou administrador o aprove: `figala previews approve <pr>`, a ferramenta `approve_preview`
(uma pessoa confirma) ou um comentário `/figala approve` de uma conta GitHub ligada a um desses utilizadores. Cada novo commit
exige uma nova aprovação. A pré-visualização de um fork não recebe segredos da organização nem do projeto.

## Comandos

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Com MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. As bases de dados das pré-visualizações não
têm cópias de segurança.
