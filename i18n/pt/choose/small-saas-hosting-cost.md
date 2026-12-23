---
description: Um pequeno SaaS (web, worker, tarefa cron de hora a hora, Postgres com restauro para um momento exato, ficheiros, 2,000 e-mails) com o preço calculado em sete plataformas de alojamento, item a item, e ainda os planos Postgres mais baratos com restauro para um momento exato.
nav: Quanto custa um pequeno SaaS
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Quanto custa alojar um pequeno SaaS

**Resposta curta.** Para um serviço web, um worker, uma tarefa cron de hora a hora, Postgres com restauro para um momento exato, alguns ficheiros e 2,000
e-mails por mês, contamos 12 € no Figala Pro, 15 € num servidor próprio com Coolify, 20 a 31 € no Railway, 43 € no Fly.io, 48 €
no Render, 60 € no Heroku e 75 a 143 € no Vercel com Neon. A base de dados com restauro é normalmente o item mais caro. O e-mail está
incluído no Figala e é pago à parte nos restantes.

Esta página é escrita pelo Figala. O cálculo usa as listas de preços públicas dos fornecedores, consultadas em 22 de dezembro de 2026 e indicadas
em [Fontes](sources.md#what-a-small-saas-costs). Voltamos a consultá-las todos os meses.

## A carga de trabalho

| Componente | Dimensão |
|---|---|
| Serviço web, sempre ativo | 0.5 vCPU, 512 MB |
| Worker, sempre ativo | 0.25 vCPU, 256 MB |
| Tarefa cron | um minuto a cada hora |
| Postgres | 2 GB, cópias de segurança diárias e restauro para um momento exato |
| Ficheiros | 5 GB |
| Tráfego | 50 GB de saída |
| E-mail | 2,000 mensagens |
| Equipa | duas pessoas |
| Região | na UE |

## A fatura, por mês, sem IVA

| Plataforma | Total | Na moeda do fornecedor | O item mais caro | Janela de restauro | E-mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | o plano; está tudo incluído nele | qualquer segundo de 14 dias | incluído, 2,500 |
| **Coolify Cloud** com um servidor Hetzner | **14.67 €** | $5 + 9.99 € | o servidor; as atualizações, as cópias de segurança e os incidentes ficam a seu cargo | apenas dumps agendados | à parte |
| **Railway** Pro | **20.02 a 31.38 €** | $21.40 a $33.54 | web e base de dados; depende da ocupação do processador | cerca de 4 semanas | à parte |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, com uma máquina de reserva (standby) | 10 dias | à parte |
| **Render** Pro | **47.94 €** | $51.25 | o espaço de trabalho para duas pessoas, $25 | 7 dias | à parte |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | até 4 dias | à parte |
| **Vercel** Pro com Neon | **75.20 a 142.95 €** | $80.39 a $152.81 | dois lugares de utilizador e o tempo de processador | 7 dias | à parte |

Conversão à taxa do Banco Central Europeu de 22 de dezembro de 2026: 1 € = $1.069. E-mail **à parte** significa um segundo fornecedor:
o Resend, por exemplo, é gratuito até 100 e-mails por dia e custa $20 por mês acima disso.

Cada item, com o pressuposto em que se baseia, está nas nossas páginas de comparação: [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) e
[Coolify](https://figala.dev/compare/coolify). Mostram também um projeto pessoal e uma agência com dez sites, e em que casos a outra
plataforma fica em vantagem.

## Como o total pode baixar

- **Sem restauro para um momento exato.** Apenas com cópias de segurança diárias, o Heroku custa $23.12, e o Fly.io muito menos com um Postgres gerido
  por si numa máquina. Nesse caso, pode perder até um dia de dados.
- **Sozinho.** O espaço de trabalho do Render para uma pessoa não tem mensalidade: o total é então de cerca de $29, com menos tráfego incluído e
  uma janela de restauro de 3 dias.
- **Num servidor próprio.** O servidor é barato; o preço é o seu tempo. Conte com as atualizações, com a cópia de segurança que tem de testar e com
  quem está acordado quando o disco fica cheio.
- **Num plano gratuito.** Para um teste ou um projeto secundário. O do Figala tem um serviço web, uma tarefa cron e um Postgres com cópias de segurança
  diárias por 0 €, mas não tem worker separado nem domínio próprio, e a aplicação adormece quando ninguém a visita.

## Como o total pode subir

- **Tráfego.** 50 GB é pouco. As plataformas com preço baseado na utilização e as que têm um volume de tráfego incluído faturam cada GB acima disso. Consulte
  [Alojamento de aplicações a preço fixo](fixed-price-app-hosting.md).
- **Mais memória.** Nos planos fixos, passa-se para um plano maior; nos baseados na utilização, a fatura acompanha a memória.
- **Um segundo ambiente.** Uma cópia de staging duplica a web, o worker e a base de dados na maioria das plataformas.
- **Pessoas.** Algumas plataformas cobram por utilizador.

## Postgres com restauro para um momento exato: os planos mais pequenos

Uma cópia de segurança diária devolve a noite passada. O restauro para um momento exato devolve o minuto anterior ao `DELETE` errado. Estes são os
planos mais pequenos em que o encontrámos documentado:

| Base de dados | Plano mais pequeno que o inclui | Preço por mês | Até quando recua |
|---|---|---|---|
| **Neon** | Free | $0 | 6 horas |
| **Nodion** | 256 MB com a opção de cópia de segurança | 1.80 € | 7 dias |
| **PlanetScale Postgres** | PS-5, um nó | $5 | 2 dias |
| **Render** | 256 MB num espaço de trabalho Hobby | $6 | 3 dias |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 dias |
| **Crunchy Bridge** | Hobby-0 | $9 e armazenamento | 10 dias |
| **UpCloud** | Developer, 1 GB | 9 € | 3 dias |
| **Figala** Pro | 512 MB, no plano com a aplicação | 12 € | 14 dias |
| **DigitalOcean** | um nó, 1 GB | $15 | 7 dias |
| **Sliplane** | PG Starter | 19 € | 7 dias |
| **Ubicloud** | hobby-1 | $19.54 | 7 dias |
| **Fly.io** | Managed Postgres Basic | $38 e armazenamento | 10 dias |
| **Heroku** | Standard-0 | $50 | até 4 dias |
| **Aiven** | Startup | $75 | 2 dias |
| **Supabase** | Pro com o extra | $125 | 7 dias |

O Railway conserva cerca de quatro semanas sem uma taxa separada, mas fatura o armazenamento utilizado; está desativado por predefinição. O Hostim.dev indica
que não o tem. Quanto a Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio e Ploi Cloud, não encontrámos nada sobre o assunto na respetiva
documentação.

Faça mais três perguntas: o restauro é colocado **ao lado** da base de dados em execução ou por cima dela, quanto tempo demora e se
já alguém o experimentou. No Figala, é colocado numa nova base de dados ao lado da antiga; comparam-se as duas e só depois se faz a troca. Uma vez por mês,
restauramos a cópia de segurança de cada Postgres pago num cluster temporário e contamos as suas tabelas e linhas, e o resultado fica na
página da base de dados. [Bases de dados](../databases.md)

## Perguntas

### Porque é que a base de dados é tão cara?

Um Postgres gerido é uma máquina própria, muitas vezes com uma máquina de reserva (standby), e alguém cuida das cópias de segurança. No Figala Pro, a
base de dados tem 512 MB de memória e não tem standby; um standby numa segunda máquina está incluído no Business, 49 €.

### 12 € são suficientes quando a aplicação cresce?

O Pro tem 1 GB de memória e 2 vCPU para a aplicação, 5 GB de base de dados e 500 GB de tráfego. Acima disso, o passo seguinte é o Business
ou um extra. A aplicação não gera uma fatura por si só: atinge um limite, você recebe um aviso e decide.

### Posso verificar os números?

Sim. As [fontes](sources.md#what-a-small-saas-costs) são públicas e os pressupostos estão nas páginas de comparação. Se encontrar um erro, escreva para support@figala.dev e
corrigimo-lo.
