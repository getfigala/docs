---
description: Implementar (deploy) uma aplicação Express com PostgreSQL em servidores na UE: o figala.toml testado, migrações antes de cada versão, a definição do proxy, os limites e o que fazer quando falha.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Implementar (deploy) Express (Node.js) na Figala

A Figala executa a sua aplicação Express como um servidor Node de execução contínua na UE, com uma base de dados PostgreSQL gerida, domínios próprios
e e-mail. Este guia foi verificado com Express 5.3 e pg 8.23 em Node 24 em 2026-12-24. Os mesmos passos funcionam para Fastify,
Hono ou um servidor `node:http` simples.

O plano gratuito executa uma aplicação com o seu próprio PostgreSQL sem cartão; a aplicação adormece após 15 minutos sem pedidos e acorda
no pedido seguinte. O Pro custa 12 € por mês por projeto, sem IVA: sem adormecimento, um domínio próprio, restauro para qualquer segundo dos últimos 14 dias
([preços](https://figala.dev/pricing.md)).

## Implementar (deploy)

- **A partir da sua pasta:** `npx figala deploy`. A CLI empacota a pasta sem `.env*`, `.git` e os pacotes instalados, faz o build e
  espera até a aplicação estar online. Sem uma conta, implementa na mesma e apresenta um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name`, ou `connect_git`); cada push para o branch
  desencadeia uma implementação e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy express --repo my-app`.

A Figala faz o build com o Railpack: este deteta npm, pnpm, yarn ou bun a partir do lockfile, a versão do Node a partir de `engines.node`,
e executa `install`, `build` (se existir) e `start` do `package.json`.

## Configuração

Este `figala.toml` na raiz do repositório é o que executámos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` é executado uma vez por implementação com a nova imagem, antes de o tráfego mudar; se falhar, a versão antiga continua
  a servir. Coloque aqui a sua ferramenta de migração: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

A verificação de estado (`health`) tem de responder 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.
## Express na Figala

- **Escute na porta que a Figala lhe atribui**, em todas as interfaces:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Sem funções, sem arranque a frio no Pro:** o processo mantém-se ativo, pelo que WebSockets, server-sent events, temporizadores e caches em memória
  funcionam como na sua máquina. No plano gratuito, a aplicação adormece após 15 minutos sem pedidos.
- **TypeScript:** adicione um script `build` (`tsc`) e inicie o resultado (`node dist/server.js`).
- **Trabalho em segundo plano:** um segundo serviço com o seu próprio `start` (por exemplo, `node worker.js`) no mesmo `figala.toml` (a partir do plano
  Pro), ou um serviço `cron`.
- **O endereço do visitante** está no cabeçalho `cf-connecting-ip`; a primeira entrada de `x-forwarded-for` pode ser falsificada.
- **Os ficheiros carregados** não permanecem no disco da aplicação após uma implementação: utilize o [armazenamento de ficheiros](../storage.md) ou um volume.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto. Mais informações: [Variáveis e segredos](../variables.md).
- Uma nova variável é um segredo (ocultado, nunca mais apresentado), exceto se o seu nome tiver um prefixo público.

## Quanto tempo demora

A nossa aplicação de teste passou de `figala deploy` a um endereço online em 4 minutos e 26 segundos em 2026-12-24, no primeiro build Node do projeto.
Os builds posteriores reutilizam os pacotes instalados.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta em `localhost` ou numa porta fixa em vez de `PORT`, falta o script `start`, ou um pacote de que o
  servidor precisa está apenas em `devDependencies`.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
- Os números que todas as aplicações têm de respeitar (tamanho dos pedidos, memória do build, a sandbox): [Limites](../limits.md).
