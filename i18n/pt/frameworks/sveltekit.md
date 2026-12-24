---
description: Implementar (deploy) uma aplicação SvelteKit com renderização no servidor em servidores na UE: adapter-node, o figala.toml testado, ações de formulário atrás do proxy, uma base de dados PostgreSQL, limites e o que fazer quando falha.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# Implementar SvelteKit na Figala

A Figala executa a sua aplicação SvelteKit como um servidor Node na UE, com uma base de dados PostgreSQL opcional, domínios próprios e e-mail.
Este guia foi verificado com SvelteKit 3.3 e adapter-node 6 em Node 24 em 2026-11-19.

O plano gratuito executa uma aplicação com o seu próprio PostgreSQL sem cartão; a aplicação é suspensa após 15 minutos sem pedidos e é reativada
no pedido seguinte. O Pro custa 12 € por mês por projeto, sem IVA: sem suspensão, um domínio próprio, restauro para qualquer segundo dos últimos 14 dias
([preços](https://figala.dev/pricing.md)).

## Implementar

- **A partir da sua pasta:** `npx figala deploy`. A CLI empacota a pasta sem `.env*`, `.git` e os pacotes instalados, faz o build e
  aguarda até a aplicação estar online. Sem uma conta, implementa na mesma e apresenta um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name`, ou `connect_git`); cada push para o ramo
  desencadeia uma implementação e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe para pôr a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy sveltekit --repo my-app`.

A Figala faz o build com o Railpack: este deteta npm, pnpm, yarn ou bun a partir do lockfile, a versão do Node a partir de `engines.node`,
e executa `install` e `build` do `package.json`.

## Configuração

Este `figala.toml` na raiz do repositório é o que o modelo utiliza:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

A verificação de estado (`health`) tem de responder com 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.
## SvelteKit na Figala

- **O adaptador:** `npm i -D @sveltejs/adapter-node` e, em seguida, passe-o ao plugin em `vite.config.ts` (SvelteKit 3; no
  SvelteKit 2, é colocado em `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  O `adapter-auto` não produz um servidor para a Figala, pelo que o build termina sem nada para iniciar.
- **Porta e endereço:** o servidor resultante do build lê `PORT` e escuta em `0.0.0.0` por predefinição; não é necessário definir nada.
- **Ações de formulário:** o adapter-node obtém o endereço a partir do cabeçalho `host` e assume `https`, o que está correto atrás do proxy
  da Figala. Se vir "Cross-site POST form submissions are forbidden", defina `ORIGIN` com o endereço completo da aplicação.
- **O caminho da verificação de estado:** uma rota que responde com 200, por exemplo `src/routes/health/+server.ts` com
  `export const GET = () => new Response("ok");`.
- **Uma base de dados:** adicione `[databases.db]` com `engine = "postgres"`, defina `DATABASE_URL = "${{db.DATABASE_URL}}"` em
  `[services.web.env]` e leia-a no servidor. As migrações são colocadas em `predeploy`.
- **Um site estático** (adapter-static) não precisa de servidor: implemente-o como um [serviço estático](../figala-toml.md).

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto. Mais informações: [Variáveis e segredos](../variables.md).
- Uma nova variável é um segredo (ocultado, nunca mais apresentado), exceto se o seu nome tiver um prefixo público.
- As variáveis `PUBLIC_` também são fornecidas ao build, pelo que alterar uma delas exige um novo build (o resultado indica-o).

## Quanto tempo demora

O modelo ficou online a partir de uma pasta em menos de 5 minutos com um build a frio (287 segundos, 2026-11-19); os builds posteriores reutilizam a cache.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: o adaptador ainda é o `adapter-auto`, falta o comando `start` ou o caminho da verificação de estado não existe.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
- Os números que todas as aplicações têm de respeitar (tamanho dos pedidos, memória do build, a sandbox): [Limites](../limits.md).
