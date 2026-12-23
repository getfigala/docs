---
description: Alojar por conta própria uma aplicação criada com o Lovable: o que o Lovable permite levar, o que muda entre as aplicações mais antigas em React e Vite e as mais recentes em TanStack Start, e o que acontece ao Supabase.
nav: Alojar uma aplicação Lovable
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Alojar por conta própria uma aplicação criada com o Lovable

**Resposta curta.** O código e os dados de uma aplicação Lovable são seus, e o Lovable documenta como executá-los noutro local. Primeiro, sincronize o projeto
com o GitHub. Uma aplicação mais antiga em React e Vite é uma pasta de ficheiros estáticos, que qualquer alojamento estático serve; uma aplicação mais recente em TanStack Start
precisa de um alojamento que execute Node. A questão que dá trabalho é o backend: manter o Supabase, ou mover as tabelas para um Postgres simples
e colocar um pequeno servidor à frente. Um agente consegue fazer qualquer uma das opções a partir de uma frase.

Esta página foi escrita pela Figala. Os factos sobre o Lovable provêm da respetiva documentação, lida em 23 de dezembro de 2026 e indicada
em [Fontes](sources.md#host-a-lovable-app).

## Que tipo de aplicação tem

| | Aplicações mais antigas | Aplicações mais recentes |
|---|---|---|
| Framework | React com Vite | TanStack Start |
| O build produz | ficheiros estáticos em `dist/` | um servidor e ficheiros estáticos |
| Pode ser executada em | qualquer alojamento estático ou CDN | um alojamento que execute um servidor Node ou um contentor |
| Como distinguir | `package.json` tem `vite` e não tem `@tanstack/react-start` | `package.json` tem `@tanstack/react-start` |

## Duas formas de mudar

**Apenas a aplicação.** O Supabase, ou o backend integrado do Lovable, fica onde está. Muda o alojamento, o domínio e as implementações (deployments).
É rápido: o build precisa das mesmas variáveis `VITE_` que antes.

**A aplicação e os dados.** As tabelas passam para um Postgres controlado por si, e a aplicação lê-as através do seu próprio servidor. Dá mais trabalho,
porque em muitas aplicações Lovable o browser comunica diretamente com o Supabase. As partes a substituir são:

| Na aplicação Lovable | Sem o Supabase |
|---|---|
| `supabase.from("todos").select()` no browser | uma rota do seu servidor que executa a consulta |
| Segurança ao nível da linha (row-level security) como única proteção | uma verificação, nessa rota, do utilizador com sessão iniciada |
| Supabase Auth | uma biblioteca de autenticação na sua aplicação, por exemplo, Better Auth |
| Supabase Storage | armazenamento de ficheiros com um cliente S3 |
| Funções edge | rotas do servidor |
| `supabase/migrations` | o mesmo SQL, sem as partes `auth.` e `storage.` |

Se a sua aplicação usa Auth, Storage, Realtime e funções edge em conjunto, continuar com o Supabase dá menos trabalho, e é um bom
produto. Mova os dados se as tabelas forem aquilo de que precisa, ou se tudo tiver de estar num único fornecedor na UE.

## Quanto custa

| | Preço por mês |
|---|---|
| **Figala** Free | 0 €: a aplicação e um Postgres com cópias de segurança diárias em `<name>.figala.app`; fica suspensa quando ninguém a visita |
| **Figala** Pro | 12 € sem IVA: domínio próprio, sempre ativa, Postgres com restauro para qualquer segundo de 14 dias, e-mail a partir da aplicação |
| **Um alojamento estático** para uma aplicação mais antiga | muitas vezes gratuito; o backend é separado |

## Deixar um agente fazer a mudança

Clone o repositório com o qual o Lovable sincroniza, abra-o no Claude Code, Cursor ou Codex e dê ao agente um destes pedidos:

<!-- prompt -->

> Leia https://figala.dev/agents.md e coloque esta aplicação online na Figala. Mantenha o Supabase como está.

<!-- /prompt -->

<!-- prompt -->

> Leia https://figala.dev/agents.md e coloque esta aplicação online na Figala. Mova as tabelas do Supabase para uma base de dados Postgres
> da Figala e diga-me o que mais usava o Supabase.

<!-- /prompt -->

Medimos o segundo pedido quatro vezes com o Claude Code, numa pequena aplicação de tarefas (React, Vite, uma tabela em `supabase/migrations`).
Todas as execuções terminaram com a aplicação online e a tabela no Postgres da Figala. Demorou entre 8 e 14 minutos, e o único passo para uma
pessoa foi o link para iniciar sessão. O agente escreveu um pequeno servidor Node para os ficheiros e as consultas, e reescreveu a migração.
Uma aplicação com início de sessão e carregamento de ficheiros demora mais, e é necessário testá-la.

## Manualmente

1. No Lovable, ligue o projeto ao GitHub e clone o repositório.
2. Execute-o no seu computador: `npm ci`, `npm run build`. Se isto falhar, falha em qualquer alojamento.
3. Implemente (deploy) a pasta: `npx figala deploy`. Experimentámos ambos os tipos em 23 de dezembro de 2026 sem qualquer configuração: a aplicação Vite foi
   compilada e servida como site estático, e a nova aplicação TanStack Start foi executada no seu próprio servidor Node.
4. Defina as variáveis de que o build precisa, `figala env set VITE_SUPABASE_URL=…`, e implemente novamente: uma variável `VITE_` é
   escrita nos ficheiros no momento do build.
5. Para trazer os dados, copie a base de dados Postgres como descrito em [Migrar de outra plataforma](../migrate.md).
6. No Supabase, adicione o novo endereço aos endereços de redirecionamento permitidos; caso contrário, o início de sessão volta ao endereço antigo.
7. Quando tudo funcionar, mude [o domínio](../domains.md).

## Ainda é possível editá-la no Lovable?

Sim, se mudou apenas a aplicação: o Lovable continua a sincronizar com o GitHub, e a Figala implementa cada push do repositório ligado.
Se substituiu o Supabase, continue com um agente de programação. O Lovable escreveria código novo para o seu próprio backend.

## Perguntas

### A `VITE_SUPABASE_ANON_KEY` é um segredo?

Não, destina-se a estar no browser. O que protege os dados é a segurança ao nível da linha em todas as tabelas. A chave `service_role` é
um segredo e nunca pode estar numa variável `VITE_`.

### Também funciona para o Bolt e o v0?

Os mesmos passos funcionam para um projeto com um `package.json`. O relatório de migração da Figala procura o cliente do Supabase em projetos Lovable
e Bolt, e os pacotes próprios da Vercel noutros projetos.

### Os meus utilizadores têm de se registar novamente?

Se mantiver o Supabase Auth, não. Se o substituir, planeie a mudança: os hashes das palavras-passe só podem ser movidos se a nova biblioteca aceitar o
mesmo formato.
