---
description: Implementar um site Astro com renderização no servidor na Figala: o adaptador Node, HOST, o figala.toml testado, os limites e o que fazer quando falha.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Implementar Astro (renderização no servidor) na Figala

A Figala executa a sua aplicação Astro como servidor na UE, com uma base de dados PostgreSQL opcional, domínios
próprios e e-mail. Este guia foi verificado com o Astro 7.4 em 2026-11-19.

## Implementar

- **A partir da sua pasta:** `npx figala deploy` (a CLI empacota a pasta sem `.env*`, `.git` e `node_modules`, faz o build
  e aguarda até a aplicação estar online). Sem conta, implementa na mesma e mostra um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name`, ou `connect_git`); cada push para o ramo
  é implementado e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy astro --repo my-app`.

A Figala faz o build com o Railpack: deteta npm, pnpm, yarn ou bun a partir do lockfile, a versão do Node a partir de `engines.node`,
e executa `install`, `build` e `start` a partir de `package.json`. A aplicação tem de escutar na porta indicada pela variável `PORT`.

## Configuração

Um `figala.toml` opcional na raiz do repositório descreve os serviços, a base de dados e as variáveis. O ficheiro
abaixo é a configuração testada do modelo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Com `output: 'server'` e `@astrojs/node` no modo `standalone`, o servidor é `dist/server/entry.mjs`; lê `PORT` e `HOST`. Defina `HOST = "0.0.0.0"` (caso contrário, o servidor standalone escuta no host definido em `astro.config.mjs`, que por predefinição não é acessível a partir do exterior do contentor).

A verificação de estado (`health`) tem de responder com 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.

## Astro na Figala

- **O adaptador:** `@astrojs/node` com `mode: 'standalone'` (ver `astro.config.mjs`); este guia aborda a renderização
  no servidor.
- **Variáveis:** as variáveis `PUBLIC_` são passadas ao build; as restantes são lidas em tempo de execução no servidor
  (`import.meta.env` / `process.env` no código do servidor).
- **Uma base de dados:** adicione `[databases.db]` e leia `process.env.DATABASE_URL` nos endpoints do servidor e nas server islands.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências no estilo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto.
- Uma nova variável é um segredo (mascarado e nunca mais mostrado), a menos que o seu nome tenha um prefixo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); as variáveis com prefixo público também estão disponíveis durante o build, pelo que alterar uma
  delas exige um novo build (o resultado indica-o).

## Limites

- **Pedidos:** cada corpo de pedido tem no máximo 100 MB, e a resposta tem de começar no prazo de 125 segundos (o edge à frente da
  Figala). Para trabalho demorado, envie a resposta em streaming ou execute-o como tarefa (`figala job run`).
- **Build:** cada build recebe 2 vCPU e 2 GiB de memória. Um build muito grande (um bundle de administração grande, um monorepo) pode esgotar a memória;
  a falha indica `build.oom`. Torne o build mais leve ou divida-o.
- **Isolamento (sandbox):** as aplicações são executadas sob gVisor. ICMP em bruto (ping) e Docker dentro da aplicação não estão disponíveis.
- **Memória:** a memória do plano é partilhada pelos serviços de um projeto (plano gratuito: 512 MB para uma aplicação). Defina o tamanho de um serviço em
  `figala.toml` (`size = "1gb"`).

## Quanto tempo demora

O modelo ficou online a partir de uma pasta em cerca de 4.5 minutos, num build a frio (11-19).

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta em `localhost` em vez de `0.0.0.0`, o script `start` não existe, o
  caminho da verificação de estado não existe, ou falta uma variável necessária durante o build.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
