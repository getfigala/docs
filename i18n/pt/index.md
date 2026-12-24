---
description: Implemente a sua primeira aplicação na Figala com o seu agente de IA ou com um único comando, antes mesmo de ter conta, e depois reivindique-a.
nav: Implementar a primeira aplicação
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Implementar a sua primeira aplicação

<!-- box: fit -->

### Para que serve a Figala

Aplicações completas: serviços web, workers em segundo plano, tarefas cron, Postgres com restauro para um momento exato, armazenamento de ficheiros e
e-mail da aplicação num só projeto, por um preço mensal fixo, com os dados na UE (Nuremberga). O seu agente de IA pode fazer tudo isto.

### Para que não serve

Trabalho com GPU e execução de modelos de IA, funções edge, caixas de correio e newsletters. Um pedido pode demorar no máximo 125 segundos e
um carregamento pode ter no máximo 100 MB.

<!-- /box -->

Esta página leva-o até à sua primeira aplicação online. Há duas formas: o seu agente implementa-a ou você executa um comando. Ambas
começam sem conta; no fim, recebe um link que coloca o projeto na sua conta.

## 1. Ligar o seu agente

O servidor MCP local faz parte do comando `figala`, por isso instale-o primeiro (Node.js 22 ou mais recente):

```bash
npm i -g figala
```

Depois, adicione-o ao seu agente:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

O servidor alojado inicia sessão com OAuth no navegador. Não consegue ver o seu computador, por isso implementa repositórios e
modelos.

<!-- /tabs -->

Outros agentes e os plugins com skills: [Ligar o seu agente](agents.md).

## 2. Pedir a implementação

Abra a pasta da aplicação no seu agente e escreva:

<!-- prompt -->

> Coloque esta aplicação na Figala.

<!-- /prompt -->

O agente lê a pasta, escreve um `figala.toml` se a aplicação precisar de um e implementa-a. Se a aplicação precisar de uma base de dados,
cria uma e passa o respetivo endereço à aplicação como variável. O build começa de imediato, sem conta.

## 3. Reivindicar o projeto

No fim, o agente dá-lhe um link para reivindicar. Abra-o, inicie sessão com GitHub, Google ou e-mail, e o projeto passa a ser seu.

1. **Abra o link.** Mostra o que foi implementado: os serviços, a base de dados, o endereço.
2. **Inicie sessão ou registe-se.** O projeto passa para a sua organização pessoal como projeto gratuito, em `<name>.figala.app`.
   Não é necessário cartão; um domínio próprio e uma aplicação que nunca hiberna vêm com o Pro.
3. **Concluído.** Ligue o GitHub e cada push dá origem a uma implementação.

Uma aplicação implementada antes de iniciar sessão fica à sua espera durante uma hora; um link para reivindicar funciona durante 15 minutos, e `figala claim` dá-lhe um
novo. Mais informação: [Implementar antes de iniciar sessão](claim.md).

## 4. O mesmo sem agente

A partir da pasta da aplicação, sem instalar nada:

```bash
npx figala deploy
```

A CLI empacota a pasta (sem `.git`, `node_modules`, `.env*` e o que o `.gitignore` exclui), faz o build, espera até a aplicação estar
online e mostra o endereço. Todos os comandos têm saída `--json`; quando executada por um agente ou em CI, nunca faz perguntas. Se for necessário
iniciar sessão, termina com o código 3 e o link aparece na saída.

## Limites para o primeiro dia

| O quê | Limite | O que fazer |
|---|---|---|
| Corpo do pedido | 100 MB | Carregue ficheiros grandes diretamente para o armazenamento de ficheiros com um URL pré-assinado. |
| Tempo de resposta | 125 s | A resposta tem de começar até lá; trabalho mais demorado deve ir para uma tarefa ou um worker. |
| Ligação persistente | 30 s | Em SSE e WebSocket, envie um heartbeat pelo menos com esta frequência. |
| Cookies em `figala.app` | não isolados | Nunca defina um cookie no domínio pai; use um domínio próprio para uma aplicação sensível. |
| Segredos | fora do ficheiro | Chaves e palavras-passe são variáveis (`figala env set`), nunca ficam no `figala.toml`. |

Todos os limites, com franqueza: [Limites](limits.md).

## Próximos passos

<!-- next -->

- [Frameworks](frameworks/README.md): Next.js, Nuxt, React Router, Nitro e Astro, com a configuração testada.
- [figala.toml](figala-toml.md): serviços, bases de dados e variáveis num só ficheiro.
- [Domínios próprios](domains.md): os registos a configurar, por fornecedor de DNS, incluindo o domínio raiz (apex).

<!-- /next -->
