---
description: Migrar um val do Val Town para a Figala antes de 10 de janeiro de 2027: obter o código, servir o handler HTTP com Deno ou Node, substituir std/sqlite, std/blob e std/email, transformar os vals cron em serviços cron.
nav: A partir do Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Migrar a partir do Val Town

O Val Town deixa de executar vals em 10 de janeiro de 2027; o código está só de leitura desde 10 de dezembro de 2026
([anúncio](https://blog.val.town/winding-down), 10 de novembro de 2026). Um val passa para a Figala como uma pequena aplicação Deno ou Node.
O handler fica como está; só a linha que o serve é nova.

## 1. Obter o código

Clone cada val com a CLI `vt` do Val Town (`deno install -grAf jsr:@valtown/vt` e, em seguida, `vt clone <val>`),
ou use a respetiva sincronização com o GitHub. As importações de `https://esm.town/v/…` são carregadas a partir do Val Town e deixam de funcionar com ele: copie esses ficheiros
para o projeto.

## 2. Servir o handler HTTP

O ficheiro HTTP de um val exporta uma função de `Request` para `Response` (uma aplicação Hono exporta
`app.fetch`). Adicione `main.ts` ao lado dele, e um `deno.json` com uma tarefa de arranque:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

As importações `npm:` e `jsr:` funcionam como no Val Town. Implemente (deploy) a pasta com `figala deploy` (ou com o carregamento no painel); o
build reconhece o `deno.json`. O próprio Val Town recomenda o Node a longo prazo: a equipa do Deno mantém o runtime até outubro de 2027 e depois
cessa o seu próprio desenvolvimento, enquanto o Deno continua a ser de código aberto ([anúncio](https://deno.com/blog/cloudflare)). O mesmo handler funciona em Node com
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Substituir a biblioteca padrão do Val Town

| No Val Town | Na Figala |
|---|---|
| `std/sqlite` (libSQL) | uma [base de dados Postgres](../databases.md), com o esquema reescrito para Postgres (um dump de SQLite não carrega no Postgres tal como está); ou o pacote `@libsql/client` com um ficheiro SQLite num [volume](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [armazenamento de ficheiros](../storage.md) com qualquer cliente S3 |
| `std/email` (envio) | [e-mail da aplicação](../email.md) por SMTP; a receção de e-mail num endereço (`@valtown.email`) não tem equivalente na Figala |
| Vals cron | um serviço `cron` em [`figala.toml`](../figala-toml.md): o horário é em UTC, como no Val Town; chame o handler a partir do comando e guarde `lastRunAt` por conta própria se o val o usava |
| Variáveis de ambiente | [variáveis](../variables.md) (`figala env set KEY=value`); `Deno.env.get` lê-as |

## 4. Mudar o endereço

Já não é possível apontar um endereço `*.val.run` para outro local (os redirecionamentos do Val Town podiam ser definidos até
10 de dezembro de 2026). Os webhooks e as ligações que o usam precisam do novo endereço; um domínio próprio é mudado como
se descreve em [Domínios próprios](../domains.md). No plano gratuito, a aplicação é suspensa após 15 minutos sem pedidos e é reativada com
o pedido seguinte.

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, na pasta do val clonado:

<!-- prompt -->

> Migre este val do Val Town para a Figala. Leia primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/val-town.md. Mantenha o
> handler, adicione o ficheiro que o serve e o figala.toml, implemente (deploy) e diga-me que endereços têm de mudar.

<!-- /prompt -->

## Fontes

Consultadas em 24 de dezembro de 2026:

- [O Val Town está a encerrar](https://blog.val.town/winding-down) (10 de novembro de 2026), com as datas
- [SQLite na biblioteca padrão do Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [O Deno junta-se à Cloudflare](https://deno.com/blog/cloudflare) (9 de outubro de 2026), sobre o futuro do runtime
