---
description: Implementar uma aplicação React Router (modo framework) na Figala: o figala.toml testado, uma base de dados, variáveis, limites e o que fazer quando falha.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# Implementar o React Router (modo framework) na Figala

A Figala executa a sua aplicação React Router como um servidor na UE, com uma base de dados PostgreSQL opcional, domínios
próprios e e-mail. Este guia foi verificado com o React Router 8.5 em 2026-11-19.

## Implementar

- **A partir da sua pasta:** `npx figala deploy` (a CLI empacota a pasta sem `.env*`, `.git` e `node_modules`, faz o build
  e aguarda até a aplicação estar online). Sem conta, implementa na mesma e mostra um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name`, ou `connect_git`); cada push para o branch
  desencadeia uma implementação e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe para colocar a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy react-router --repo my-app`.

A Figala faz o build com o Railpack: deteta npm, pnpm, yarn ou bun a partir do lockfile, a versão do Node a partir de `engines.node`,
e executa `install`, `build` e `start` a partir do `package.json`. A aplicação tem de escutar na porta indicada pela variável `PORT`.

## Configuração

Um `figala.toml` opcional na raiz do repositório descreve os serviços, a base de dados e as variáveis. O ficheiro
abaixo é a configuração testada do modelo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (o script `start` predefinido) serve as rotas renderizadas no servidor e os recursos do cliente; lê `PORT` e `HOST`.

A verificação de estado (`health`) tem de responder 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.

## React Router na Figala

- **Renderização no servidor:** mantenha `ssr: true` em `react-router.config.ts`; os loaders e as actions são executados na Figala.
- **Uma rota de verificação de estado:** uma rota de recurso sem interface (`app/routes/health.ts`, que exporta um `loader` que devolve JSON) é uma
  boa verificação de estado; adicione-a a `app/routes.ts`.
- **Uma base de dados:** adicione `[databases.db]` e leia `process.env.DATABASE_URL` nos loaders e nas actions (módulos exclusivos do servidor).

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências no estilo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto.
- Uma nova variável é um segredo (mascarada, nunca mais mostrada), a menos que o nome tenha um prefixo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); as variáveis com prefixo público também estão disponíveis durante o build, pelo que alterar uma delas
  exige um novo build (o resultado indica-o).

## Limites

- **Pedidos:** cada corpo de pedido tem no máximo 100 MB, e a resposta tem de começar no prazo de 125 segundos (o edge à frente da
  Figala). Use streaming para trabalho demorado, ou execute-o como uma tarefa pontual (`figala job run`).
- **Build:** cada build dispõe de 2 vCPU e 2 GiB de memória. Um build muito grande (um bundle de administração extenso, um monorepo) pode ficar sem memória;
  a falha indica `build.oom`. Torne o build mais leve ou divida-o.
- **Sandbox:** as aplicações são executadas sob gVisor. ICMP em bruto (ping) e Docker dentro da aplicação não estão disponíveis.
- **Memória:** a memória do plano é partilhada pelos serviços de um projeto (plano gratuito: 512 MB para uma aplicação). Defina o tamanho de um serviço em
  `figala.toml` (`size = "1gb"`).

## Quanto tempo demora

O modelo ficou online a partir de uma pasta em cerca de 4 minutos, com um build a frio (11-19).

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta em `localhost` em vez de `0.0.0.0`, o script `start` não existe, o
  caminho da verificação de estado não existe, ou falta uma variável necessária durante o build.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
