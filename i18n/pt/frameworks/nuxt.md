---
description: Implemente uma aplicação Nuxt na Figala: o figala.toml testado, a configuração em tempo de execução, uma base de dados, variáveis, limites e o que fazer quando falha.
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Implementar Nuxt na Figala

A Figala executa a sua aplicação Nuxt como servidor na UE, com uma base de dados PostgreSQL opcional, domínios
próprios e e-mail. Este guia foi verificado com o Nuxt 4.6 em 2026-11-19.

## Implementar

- **A partir da sua pasta:** `npx figala deploy` (a CLI empacota a pasta sem `.env*`, `.git` e `node_modules`, faz o build
  e aguarda até a aplicação estar online). Sem conta, a implementação é feita na mesma e é apresentado um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name` ou `connect_git`); cada push para o branch
  dá origem a uma implementação e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy nuxt --repo my-app`.

A Figala faz o build com o Railpack: deteta npm, pnpm, yarn ou bun a partir do lockfile e a versão do Node a partir de `engines.node`,
e executa `install`, `build` e `start` do `package.json`. A aplicação tem de escutar na porta indicada pela variável `PORT`.

## Configuração

Um `figala.toml` opcional na raiz do repositório descreve os serviços, a base de dados e as variáveis. O ficheiro
abaixo é a configuração testada do modelo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

O Nuxt faz o build com o preset `node-server` predefinido do Nitro; o servidor é `.output/server/index.mjs`. Lê `PORT` e escuta em todas as interfaces; `HOST` é opcional (uma aplicação Nuxt sem esta variável ficou online em 2026-11-19; o modelo define-a na mesma).

A verificação de estado (`health`) tem de responder com 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.

## Nuxt na Figala

- **Configuração em tempo de execução:** os valores de `runtimeConfig` podem ser substituídos durante a execução com variáveis `NUXT_*`
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`); uma variável `NUXT_PUBLIC_` também é passada ao build.
- **Uma base de dados:** adicione `[databases.db]` (`engine = "postgres"`) e leia `process.env.DATABASE_URL` nas rotas de servidor
  (`server/api/*`), por exemplo com o Drizzle; as migrações vão para `predeploy`.
- **O script `postinstall`** (`nuxt prepare`) é executado durante o build, como habitualmente.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto.
- Uma variável nova é um segredo (ocultado, nunca mais é mostrado), a menos que o nome tenha um prefixo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); as variáveis com prefixo público também estão disponíveis durante o build, pelo que alterar uma delas
  exige um novo build (o resultado indica-o).

## Limites

- **Pedidos:** o corpo de um pedido tem no máximo 100 MB e a resposta tem de começar no prazo de 125 segundos (o edge à frente da
  Figala). Use streaming para trabalho demorado ou execute-o como tarefa (`figala job run`).
- **Build:** cada build dispõe de 2 vCPU e 2 GiB de memória. Um build muito grande (um bundle de administração extenso, um monorepo) pode esgotá-la;
  a falha indica `build.oom`. Torne o build mais leve ou divida-o.
- **Sandbox:** as aplicações são executadas no gVisor. ICMP em bruto (ping) e Docker dentro da aplicação não estão disponíveis.
- **Memória:** a memória do plano é partilhada pelos serviços de um projeto (plano gratuito: 512 MB para uma aplicação). Defina o tamanho de um serviço em
  `figala.toml` (`size = "1gb"`).

## Quanto tempo demora

O modelo ficou online a partir de uma pasta em cerca de 5.5 minutos, com um build a frio (11-19).

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta em `localhost` em vez de `0.0.0.0`, falta o script `start`, o caminho da
  verificação de estado não existe ou falta uma variável necessária durante o build.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
