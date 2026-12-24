---
description: Dezassete plataformas de alojamento com um servidor MCP oficial, comparadas pelo que um agente consegue fazer com ele: implementar (deploy) uma pasta local, ler registos, reverter, criar Postgres e restaurá-lo para um momento exato.
nav: Alojamento com um servidor MCP
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# Alojamento de aplicações com um servidor MCP que implementa (deploy), lê registos e reverte

**Resposta curta.** Quase todas as plataformas de aplicações têm agora um servidor MCP oficial, pelo que um agente como Claude Code, Cursor ou
Codex consegue implementar (deploy) na maioria delas. Diferem no que acontece quando algo corre mal. Para voltar a uma versão
anterior, encontrámos uma ferramenta documentada na Vercel, na Pethost e na Figala. Para restaurar uma base de dados Postgres para um momento exato,
encontrámos uma na Railway, na Fly.io, na Sliplane e na Figala. Se o seu projeto é uma pasta sem repositório Git, considere a Netlify,
a Railway, a Heroku, a Koyeb, a Pethost, a Hostim.dev ou a Figala.

Esta página é escrita pela Figala. Os factos sobre as outras plataformas provêm da documentação, dos repositórios e dos pacotes
publicados de cada uma, lidos em 23 de dezembro de 2026 e listados em [Fontes](sources.md#hosting-with-an-mcp-server).

## A comparação

**Sim** significa que existe uma ferramenta ou uma declaração do fornecedor para esse efeito. **Em parte** significa que funciona com uma restrição, explicada
abaixo das tabelas. **Não documentado** significa que não encontrámos nenhuma declaração num sentido ou noutro: pode, ainda assim, funcionar.

### Implementação (deployment), registos e regresso a uma versão anterior

| Plataforma | Implementa uma pasta local | Registos de execução e de build | Volta a uma versão anterior |
|---|---|---|---|
| **Figala** | sim, o servidor local | ambos | sim, `rollback` |
| **Vercel** | em parte: conteúdo dos ficheiros, até 300 ficheiros e 4 MiB | ambos | sim, `request_rollback` |
| **Netlify** | sim | registos de pedidos | não documentado |
| **Render** | não documentado | ambos | não documentado |
| **Railway** | sim, o servidor local | ambos | não documentado |
| **Fly.io** | não documentado | ambos | em parte: implementar um commit ou uma imagem anterior |
| **Heroku** | sim, o servidor local | execução | não documentado |
| **Cloudflare** | não documentado | ambos | sim para Pages, através de uma ferramenta geral |
| **DigitalOcean** | não documentado | ambos | não documentado |
| **Northflank** | não documentado | sim, `diagnose` | não documentado |
| **Koyeb** | sim | ambos | não documentado |
| **Zeabur** | não documentado | ambos | não documentado |
| **Sliplane** | não documentado | execução | em parte: implementar uma etiqueta de imagem anterior |
| **Clever Cloud** | não | execução | em parte: implementar um commit anterior |
| **Pethost** | sim | ambos | sim, `DeployProject` com uma implementação anterior |
| **Nodion** | em parte: um push para o seu remoto Git | sim | não documentado |
| **Hostim.dev** | sim | ambos | não documentado |

### Base de dados e domínio

| Plataforma | Cria Postgres | Restaura Postgres para um momento exato | Adiciona um domínio próprio |
|---|---|---|---|
| **Figala** | sim | sim, para uma nova base de dados | sim |
| **Vercel** | não documentado | não documentado | sim |
| **Netlify** | em parte: apenas instruções | não documentado | não documentado |
| **Render** | sim | não documentado | não documentado |
| **Railway** | sim | sim, no plano Pro, se tiver sido ativado antes | sim, o servidor local |
| **Fly.io** | sim | sim, para um novo cluster | não, os certificados são só de leitura |
| **Heroku** | em parte: uma ferramenta geral de extras | não documentado | não documentado |
| **Cloudflare** | não documentado (D1 é SQLite) | não documentado para Postgres | sim |
| **DigitalOcean** | sim | não documentado | sim |
| **Northflank** | sim | não documentado | não documentado |
| **Koyeb** | não documentado | não documentado | não documentado |
| **Zeabur** | em parte: a partir de um modelo | não documentado | sim |
| **Sliplane** | sim | sim, para uma nova base de dados | sim |
| **Clever Cloud** | sim, através de uma ferramenta geral | não documentado | sim, através de uma ferramenta geral |
| **Pethost** | sim | não documentado; restaura snapshots | sim |
| **Nodion** | sim | não documentado | não documentado |
| **Hostim.dev** | sim | não | sim |

### Endereços

| Plataforma | Endereço ou comando do servidor |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp`, ou `figala mcp` no seu computador |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp`, ou `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com`, ou `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp`, ou `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | instalado a partir do seu repositório |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

Para a Scalingo, não encontrámos nenhum servidor MCP oficial na sua documentação nem na sua organização no GitHub.

Uma lista de ferramentas não é a plataforma inteira. A Render, por exemplo, tem reversões e recuperação para um momento exato no seu painel;
as tabelas indicam apenas o que fazem as ferramentas MCP documentadas. A Railway tem dois servidores com ferramentas diferentes. A Cloudflare, a Clever Cloud
e a Northflank têm também uma ferramenta geral que consegue aceder a uma parte maior da respetiva API do que as ferramentas com nome próprio.

## O que verificar antes de deixar um agente implementar (deploy)

1. **Consegue ver os seus ficheiros?** Um servidor remoto não consegue ler o seu computador. Ou o projeto está num repositório Git, ou
   precisa de um servidor local ou de uma CLI.
2. **Consegue ler por que razão uma implementação (deployment) falhou?** Sem o registo de build e o registo de execução, o agente adivinha.
3. **Consegue desfazer?** Procure uma reversão da aplicação e um restauro da base de dados. São duas coisas diferentes: voltar
   à versão anterior não recupera linhas eliminadas.
4. **Quem confirma um passo destrutivo?** O agente deve perguntar-lhe antes de uma reversão, de um restauro ou de uma eliminação.
5. **Quem pode gastar?** Com faturação baseada na utilização, um agente que adiciona serviços ou implementa em ciclo altera a sua fatura.
6. **Os segredos chegam ao modelo?** Tudo o que uma ferramenta devolve entra no contexto do modelo.

## Como funciona na Figala

As ferramentas são as mesmas nos dois servidores; a [referência MCP](../mcp.md) lista-as todas com os respetivos parâmetros.

| Passo | Ferramenta |
|---|---|
| Implementar (deploy) uma pasta, um repositório ou um modelo | `deploy` |
| Aguardar o resultado, ler a causa de uma falha | `deployment_status`, `explain_failure` |
| Ler o registo de execução ou um registo de build | `logs` |
| Voltar a uma implementação (deployment) anterior | `rollback` (a confirmação é sua) |
| Criar uma base de dados, consultá-la só em leitura | `add_database`, `query_database` |
| Restaurar para um momento exato, para uma nova base de dados ao lado da antiga | `restore_database` |
| Adicionar um domínio, configurar o e-mail da aplicação | `add_domain`, `mail_setup` |

- **Dinheiro:** nenhuma ferramenta da Figala pode pagar, mudar o plano ou eliminar um projeto. Em vez disso, o agente fornece-lhe um link. Um
  plano tem um preço fixo, pelo que um ciclo de implementações não altera a fatura.
- **Segredos:** nenhum resultado contém o valor de um segredo, uma palavra-passe ou um token.
- **Antes de ter uma conta:** o servidor local implementa primeiro a pasta e fornece-lhe um link para reivindicar a aplicação.
  [Implementar (deploy) antes de iniciar sessão](../claim.md).

Para experimentar, instale a CLI e adicione o servidor ao Claude Code:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Os outros clientes estão em [Ligar o seu agente](../agents.md). Depois, peça:

<!-- prompt -->

> Implementa (deploy) esta aplicação na Figala com uma base de dados Postgres e avisa-me quando estiver online.

<!-- /prompt -->

## Quando outra plataforma é mais adequada

- **A sua aplicação é um front end Next.js que precisa de uma rede edge ou de muitas regiões:** Vercel. A Figala funciona numa única região,
  Nuremberga.
- **Já utiliza a Railway, a Render ou a Fly.io:** os servidores destas plataformas abrangem implementações, registos e bases de dados. Um servidor MCP, por si só,
  não é razão para mudar.
- **Desenvolve sobre Workers:** Cloudflare.
- **Pretende um servidor inteiro para muitos projetos pequenos:** a Pethost vende-o a um preço fixo.

## Perguntas

### Um servidor MCP é melhor do que uma CLI para um agente?

Para um agente num terminal, os dois são quase equivalentes: consegue executar igualmente bem uma CLI com saída JSON. Um servidor MCP ajuda onde
não há terminal (claude.ai, ChatGPT) e descreve, por si próprio, as suas ferramentas ao modelo. A Figala tem ambos, com as mesmas
funções.

### O agente consegue reverter sozinho?

Na Figala, pode iniciar a reversão, e a confirmação é sua. O Claude Code pergunta-lhe em cada chamada; numa execução sem uma pessoa, recusa
o passo e nada muda.

### Que clientes funcionam?

Qualquer cliente que suporte MCP sobre HTTP ou stdio. Verificámos a Figala com Claude Code, Codex e claude.ai.
