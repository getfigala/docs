---
description: Implementar (deploy) uma aplicação Next.js na Figala com PostgreSQL e Drizzle: o figala.toml testado, as migrações, as variáveis, os limites e o que fazer quando falha.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Implementar Next.js na Figala

A Figala executa a sua aplicação Next.js como um servidor na UE, com uma base de dados PostgreSQL opcional, domínios
próprios e e-mail. Este guia foi verificado com o Next.js 16.4 em 2026-11-19.

## Implementar

- **A partir da sua pasta:** `npx figala deploy` (o CLI empacota a pasta sem `.env*`, `.git` e `node_modules`, faz o build
  e aguarda até a aplicação estar online). Sem conta, a implementação é feita na mesma e é apresentado um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name`, ou `connect_git`); cada push para o branch
  é implementado e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy nextjs --repo my-app` cria o seu repositório a partir do modelo Next.js + Drizzle.

A Figala faz o build com Railpack: deteta npm, pnpm, yarn ou bun a partir do lockfile, a versão do Node a partir de `engines.node`,
e executa `install`, `build` e `start` a partir do `package.json`. A aplicação tem de escutar na variável `PORT`.

## Configuração

Um `figala.toml` opcional na raiz do repositório descreve os serviços, a base de dados e as variáveis. O que
se segue é a configuração testada do modelo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`next start` (o script `start` predefinido) escuta em `PORT`; não é necessário `output: "standalone"`.

A verificação de estado (`health`) tem de responder 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.

## Next.js na Figala

- **Server Actions e implementações (deployments):** a Figala define `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` uma vez por serviço (a mesma em
  todos os builds) e `NEXT_DEPLOYMENT_ID` por build, para que as Server Actions continuem a funcionar entre implementações e instâncias.
- **Renderização dinâmica:** o Next.js 16 renderiza estaticamente por predefinição. Uma página que lê a base de dados no momento do pedido tem de
  optar explicitamente por isso, por exemplo com `await connection()` de `next/server` antes da consulta; caso contrário, o build lê a
  base de dados uma única vez.
- **Imagens:** `next/image` otimiza no servidor (com sharp); as imagens otimizadas contam para a memória e o
  armazenamento temporário da aplicação.
- **ISR com mais de uma instância:** a cache predefinida é por instância. Com `replicas > 1` (no plano Business a predefinição
  é 2), use uma cache partilhada (um serviço Valkey e um cache handler) ou defina `replicas = 1`.
- **Migrações:** coloque-as em `predeploy` (`npm run db:migrate` com Drizzle, `npx prisma migrate deploy` com Prisma):
  são executadas uma vez por implementação, com a nova imagem, antes de o tráfego mudar; se falharem, a versão antiga continua
  a servir.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto.
- Uma nova variável é um segredo (mascarado, nunca mais mostrado), a menos que o nome tenha um prefixo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); as variáveis com prefixo público também estão disponíveis durante o build, pelo que alterar uma delas
  exige um novo build (o resultado indica-o).

## Limites

- **Pedidos:** o corpo de um pedido tem no máximo 100 MB, e a resposta tem de começar no prazo de 125 segundos (o edge à frente da
  Figala). Use streaming para trabalho demorado ou execute-o como tarefa pontual (`figala job run`).
- **Build:** cada build recebe 2 vCPU e 2 GiB de memória. Um build muito grande (um bundle de administração extenso, um monorepo) pode esgotá-la;
  a falha indica `build.oom`. Torne o build mais leve ou divida-o.
- **Sandbox:** as aplicações correm sob gVisor. ICMP em bruto (ping) e Docker dentro da aplicação não estão disponíveis.
- **Memória:** a memória do plano é partilhada pelos serviços de um projeto (plano gratuito: 512 MB para uma aplicação). Defina o tamanho de um serviço em
  `figala.toml` (`size = "1gb"`).

## Quanto tempo demora

O modelo (Next.js 16 + Drizzle + PostgreSQL) ficou online a partir de uma pasta em 6 minutos num build a frio (11-19); os builds seguintes reutilizam a cache.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta em `localhost` em vez de `0.0.0.0`, o script `start` não existe, o
  caminho da verificação de estado não existe ou falta uma variável necessária durante o build.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
