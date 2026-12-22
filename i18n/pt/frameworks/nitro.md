---
description: Implementar um servidor Nitro na Figala: o figala.toml testado, uma base de dados, variáveis, limites e o que fazer quando falha.
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Implementar Nitro na Figala

A Figala executa a sua aplicação Nitro como servidor na UE, com uma base de dados PostgreSQL opcional, domínios próprios
e e-mail. Este guia foi verificado com Nitro 2.13 em 2026-11-19.

## Implementar

- **A partir da sua pasta:** `npx figala deploy` (a CLI empacota a pasta sem `.env*`, `.git` e `node_modules`, faz o build
  e aguarda até a aplicação estar online). Sem conta, implementa na mesma e mostra um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name`, ou `connect_git`); cada push para o ramo
  é implementado e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy nitro --repo my-app`.

A Figala faz o build com Railpack: deteta npm, pnpm, yarn ou bun a partir do lockfile, a versão do Node a partir de `engines.node`,
e executa `install`, `build` e `start` a partir do `package.json`. A aplicação tem de escutar na porta indicada pela variável `PORT`.

## Configuração

Um `figala.toml` opcional na raiz do repositório descreve os serviços, a base de dados e as variáveis. O que se segue
é a configuração testada do modelo:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Sem preset, o Nitro faz o build para `node-server`; o servidor é `.output/server/index.mjs`. Lê `PORT` e escuta em todas as interfaces; `HOST` é opcional (medido em 2026-11-19).

A verificação de estado (`health`) tem de responder com 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.

## Nitro na Figala

- **Não é necessário nenhum preset da Figala:** a saída predefinida `node-server` é o que a Figala executa.
- **Armazenamento:** o `useStorage()` do Nitro com o driver de memória predefinido é por instância e perde-se ao reiniciar. Para dados que
  têm de persistir, use a base de dados do projeto (`DATABASE_URL`), o armazenamento de ficheiros (`[buckets.<name>]` no `figala.toml`, as variáveis
  `S3_*`) ou um serviço Valkey.
- **Tarefas agendadas:** prefira um serviço cron da Figala (`type = "cron"`, `schedule`, `command`) ao agendador em processo do Nitro
  quando é executada mais do que uma instância (no plano Business, um serviço web executa 2 por predefinição).

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto.
- Uma variável nova é um segredo (mascarado, nunca mais mostrado), a menos que o nome tenha um prefixo público (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); as variáveis com prefixo público também estão disponíveis durante o build, pelo que alterar uma delas
  exige um novo build (o resultado indica-o).

## Limites

- **Pedidos:** o corpo de um pedido tem no máximo 100 MB e a resposta tem de começar no prazo de 125 segundos (o edge à frente da
  Figala). Para trabalho demorado, use streaming ou execute-o como tarefa pontual (`figala job run`).
- **Build:** cada build dispõe de 2 vCPU e 2 GiB de memória. Um build muito grande (um bundle de administração grande, um monorepo) pode esgotá-los;
  a falha indica `build.oom`. Torne o build mais leve ou divida-o.
- **Sandbox:** as aplicações são executadas sob gVisor. ICMP em bruto (ping) e Docker dentro da aplicação não estão disponíveis.
- **Memória:** a memória do plano é partilhada pelos serviços de um projeto (plano gratuito: 512 MB para uma aplicação). Defina o tamanho de um serviço no
  `figala.toml` (`size = "1gb"`).

## Quanto tempo demora

O modelo ficou online a partir de uma pasta em cerca de 4,5 minutos num build a frio (11-19).

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta em `localhost` em vez de `0.0.0.0`, o script `start` está em falta, o
  caminho da verificação de estado não existe ou falta uma variável necessária durante o build.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
