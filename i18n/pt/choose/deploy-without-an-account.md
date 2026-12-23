---
description: Que plataformas permitem, a si ou ao seu agente de IA, implementar (deploy) uma aplicação antes de alguém criar conta: o que pode ser implementado, durante quanto tempo fica online, os limites, o comando exato e como a aplicação passa a ser sua.
nav: Implementar sem conta
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Implementar (deploy) uma aplicação sem criar primeiro uma conta

**Resposta curta.** Cloudflare, Vercel, Netlify, Railway e Figala permitem colocar algo online antes de criar conta e dão-lhe
um link para assumir a sua posse. O que aceitam é diferente: a Cloudflare aceita Workers, a Vercel e a Netlify aceitam sites, a Railway
dá uma máquina Linux no browser ou por SSH, a Figala faz o build da pasta como contentor e acrescenta uma base de dados Postgres.
Tem cerca de uma hora para reivindicar; a Railway dá uma hora para construir e mais um dia para reivindicar.

Esta página é escrita pela Figala. Os factos sobre as outras plataformas vêm das páginas delas, lidas a 23 de dezembro de 2026 e indicadas
em [Fontes](sources.md#deploy-without-an-account).

## A tabela

| Plataforma | Comando | O que pode implementar |
|---|---|---|
| **Figala** | `npx figala deploy` | uma pasta com uma aplicação web em qualquer linguagem cujo build o Railpack ou o seu Dockerfile consiga fazer |
| **Cloudflare** | `npx wrangler deploy --temporary` | um Worker com ficheiros estáticos, KV, D1, Durable Objects, Hyperdrive, Queues; sites estáticos no browser |
| **Vercel** | `vercel deploy --temporary` | projetos estáticos e de frameworks, com o build feito no seu computador; sites estáticos no browser |
| **Netlify** | `netlify deploy --allow-anonymous` | um site a partir da CLI; no browser, os ficheiros tal como estão, sem build |
| **Railway** | `ssh railway.new` | uma máquina virtual Linux; no browser, sites e bases de dados |

O que lhe acontece até alguém a reivindicar:

| Plataforma | Fica online sem ser reivindicada | Base de dados sem conta | Quem a pode abrir antes da reivindicação |
|---|---|---|---|
| **Figala** | 1 hora | Postgres | apenas a pessoa que a reivindica |
| **Cloudflare** | 60 minutos | D1 (SQLite), 100 MB | não documentado |
| **Vercel** | 1 hora | não documentado | não documentado |
| **Netlify** | 1 hora | não documentado | protegida por palavra-passe até ser reivindicada |
| **Railway** | 60 minutos para construir, depois 24 horas para reivindicar | sim, no browser | apenas o endereço IP que a criou |

Para Render, Heroku, Fly.io, Zeabur, Pethost e Nodion, não encontrámos na respetiva documentação nenhuma forma de implementar sem conta.
Os guias destas plataformas começam com a criação de uma conta ou indicam uma conta como pré-requisito.

### Apenas uma base de dados ou um backend

| Serviço | O que obtém | Duração sem reivindicação | Comando |
|---|---|---|---|
| **Neon** | Postgres, 100 MB de armazenamento, 1 GB de transferência | 72 horas | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | 72 horas por predefinição | `npx create-db@latest` |
| **Convex** | um backend com a sua base de dados | para após 1 dia, é eliminado após 5 | o agente segue `convex.dev/auth.md` |
| **Appwrite Zero** | tabelas, funções e sites | uma janela de 60 minutos para construir, depois 24 horas para reivindicar | `npx appwrite-cli@latest zero` |

Também há serviços mais pequenos, entre eles OpenPouch (sites estáticos e algumas aplicações Node.js, normalmente 72 horas), here.now
(ficheiros estáticos, 24 horas) e ZeroDeploy (ficheiros estáticos, 72 horas).

## Como funciona na Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **O que é empacotado:** a pasta sem `.env*`, `.git` e `node_modules`, até 100 MB.
- **O que pode usar antes da reivindicação:** variáveis, uma base de dados Postgres, novas implementações (deployments), os logs. Um domínio próprio, o e-mail
  da aplicação e um volume ficam disponíveis depois.
- **Depois da reivindicação**, a aplicação é um projeto gratuito em `<name>.figala.app`. Não é pedido nenhum cartão. Se ninguém a reivindicar, é
  eliminada ao fim de uma hora, e a base de dados também.
- **Um agente faz o mesmo.** Dê-lhe esta frase:

<!-- prompt -->

> Leia https://figala.dev/agents.md e implemente (deploy) esta aplicação na Figala.

<!-- /prompt -->

Primeiro implementa a aplicação, depois dá-lhe o link para reivindicar. Nunca pede uma palavra-passe nem um token. Os detalhes estão em
[Implementar antes de iniciar sessão](../claim.md).

## A que deve prestar atenção

- **Quem abrir o link para reivindicar fica com a aplicação.** Não o envie a mais ninguém, em nenhuma plataforma.
- **Não coloque nela dados reais de clientes.** Uma implementação não reivindicada é temporária: os dados desaparecem com ela.
- **Há um limite por endereço IP** na Netlify, Railway, Appwrite e Figala, pelo que não funciona como passo de CI.
  A Vercel afirma o mesmo sobre o seu próprio comando. Em CI, use um token.
- **Verifique quem a pode ver.** Em algumas plataformas, o endereço é imediatamente público.

## Quando outra plataforma é mais adequada

- **Uma página estática para mostrar a alguém no espaço de um minuto:** Netlify Drop ou Vercel Drop, no browser, sem terminal.
- **Código escrito para Workers:** Cloudflare.
- **Apenas um Postgres para um teste no seu próprio computador:** Neon ou Prisma Postgres. Mantêm-no durante três dias.
- **Uma máquina para explorar:** a máquina virtual da Railway.

## Perguntas

### É mesmo gratuito?

Na Figala, a hora antes da reivindicação e o plano gratuito depois dela não custam nada. O plano gratuito não tem limite de tempo: a aplicação adormece
após 15 minutos sem visitantes e acorda no pedido seguinte. Os limites estão na
[página de preços](https://figala.dev/pricing.md).

### Posso implementar um projeto Docker Compose desta forma?

Converta-o primeiro: [Implementar a partir de um ficheiro Docker Compose](../docker-compose.md). Um projeto que precise de mais do que um serviço
web, uma tarefa cron e uma base de dados precisa de um plano pago.

### Porque é que as plataformas fazem isto?

Os agentes escrevem e executam código sozinhos, e é num formulário de registo que param. Com um link para reivindicar, a pessoa decide
no fim, com a aplicação em execução à sua frente.
