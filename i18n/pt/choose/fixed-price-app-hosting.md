---
description: Alojamento de aplicações com um preço mensal fixo em vez de faturação com base na utilização: o que está incluído no preço, o que acontece acima do limite e que preços "fixos" têm, ainda assim, uma taxa de tráfego.
nav: Alojamento de aplicações a preço fixo
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# Alojamento de aplicações com um preço mensal fixo

**Resposta curta.** Figala, Pethost, Sliplane e Hostim.dev vendem alojamento de aplicações a um preço que não aumenta com o tráfego. Render
e DigitalOcean App Platform têm preços fixos por instância, com uma taxa de tráfego acima de uma quantidade incluída, pelo que a fatura pode aumentar.
Railway, Vercel, Fly.io, Northflank e Upsun faturam o que utiliza. Com um preço fixo, a pergunta a fazer é: o que acontece ao
atingir o limite?

Esta página é escrita pela Figala. Os factos sobre as outras plataformas provêm das respetivas páginas, consultadas em 23 de dezembro de 2026 e indicadas
em [Fontes](sources.md#fixed-price-app-hosting). Os preços são mensais, sem IVA.

## Preços que não aumentam

| Plataforma | Preço | O que obtém | Base de dados | No limite |
|---|---|---|---|---|
| **Figala** Pro | 12 € por projeto | até 3 serviços em 1 GB de memória e 2 vCPU, um domínio próprio, 2,500 e-mails, 25 GB de ficheiros, 500 GB de tráfego | Postgres, MariaDB ou Valkey incluído, Postgres com restauro para qualquer segundo de um período de 14 dias | a aplicação fica mais lenta ou reinicia; recebe um aviso aos 80%; sem taxa por excesso |
| **Figala** Studio | 39 € | o mesmo para vários projetos a partir de um conjunto de recursos partilhado, 4 com domínio próprio | incluída | o mesmo |
| **Pethost** Starter | 9.99 € | uma máquina com 2 vCPU, 3 GB de memória e 30 GB de disco, para qualquer número de projetos que caibam | na mesma máquina | acima de uma média diária de 100 Mbit/s, a máquina é abrandada para 100 Mbit/s; sem fatura adicional |
| **Sliplane** servidor Starter | 9 € | 1 vCPU, 1 GB de memória, 20 GB de disco, qualquer número de serviços | o seu próprio contentor; Postgres gerido a partir de 19 € | sem limite rígido de tráfego; menos de 1 TB é "claramente aceitável", um excesso prolongado é discutido consigo |
| **Hostim.dev** | a partir de 2.50 € por aplicação | 1 vCPU, 1 GB de memória | Postgres com 256 MB por 0 €, 1 GB por 1 € | o tráfego não é medido; os termos permitem a suspensão por utilização excessiva, sem indicar um número |
| **Coolify Cloud** | $5 por dois servidores | o painel de controlo; os servidores são fornecidos por si | no seu servidor | as regras do seu próprio servidor |

## Preço fixo, com uma taxa acima de uma quantidade incluída

| Plataforma | Preço | Tráfego incluído | Acima disso |
|---|---|---|---|
| **Render** | $7 por uma aplicação com 512 MB; Postgres a partir de $6 | 5 GB no Hobby, 25 GB no Pro | $0.15 por GB |
| **DigitalOcean App Platform** | $5 por uma aplicação com 512 MiB; uma base de dados de desenvolvimento por $7, uma gerida a partir de $15 | 50 GiB | $0.02 por GiB |
| **Dokploy Cloud** Hobby | $19.99 com um servidor | 2 TB | $0.03 por GB |

A **Heroku** está entre os dois casos: um dyno Basic custa $7 e um Postgres Essential-0 $5, e o tráfego tem um limite flexível de 2 TB
por aplicação; não encontrámos nenhuma taxa por GB. A **Hostinger** oferece aplicações web a partir de $3.99 por mês se pagar 48 meses adiantados, com renovação a
$16.99; a base de dados é MySQL.

## As três perguntas

1. **A fatura pode aumentar por si só?** Tráfego, minutos de build, armazenamento e e-mails são os itens habituais. Na Figala, nenhum deles
   a pode fazer aumentar: um plano maior ou um extra é sempre uma decisão sua, no checkout.
2. **O que faz a aplicação no limite?** Pode ficar mais lenta, reiniciar, responder com erros ou ser suspensa. É melhor
   conhecer cada um destes comportamentos antes do dia de maior movimento.
3. **O que fica fora do preço?** Some a base de dados, as respetivas cópias de segurança, um segundo serviço, o e-mail e o domínio próprio, e
   compare esse total. [Quanto custa alojar um pequeno SaaS](small-saas-hosting-cost.md) faz essa conta para uma carga de trabalho.

## Preço fixo e agentes de IA

Um agente que trabalha na sua aplicação implementa (deploy) com frequência e pode iniciar serviços por iniciativa própria. Com a faturação com base na utilização, cada passo custa
algo, e só o vê mais tarde. Com um preço fixo, o agente pode atingir um limite, não uma fatura maior. Na Figala, nenhuma ferramenta do
agente pode pagar ou alterar o plano: o agente fornece-lhe o link do checkout, e a decisão é sua.

## Quando a faturação com base na utilização é melhor

- **A sua aplicação é executada alguns minutos por dia:** paga por minutos. O plano gratuito da Figala é outra resposta: a aplicação fica suspensa quando ninguém
  a visita, e não custa nada.
- **A sua carga tem picos elevados:** as plataformas com faturação com base na utilização adicionam máquinas por si mesmas. Num plano fixo, compra a memória para o
  pico.
- **Precisa de mais do que uma região.** A Figala tem uma.

## Perguntas

### A Figala limita a velocidade do tráfego?

Não. Num plano pago, o tráfego mensal é um valor de referência: recebe um aviso aos 80% e, se o exceder de forma permanente, entramos em contacto consigo e
propomos um plano adequado. Não há custos adicionais nem abrandamento automático. No plano gratuito, é um limite rígido de 10 GB: acima
dele, a aplicação mostra uma página de aviso até ao fim do mês.

### O preço é por aplicação ou por conta?

No Free, Pro e Business, é por projeto: web, worker, tarefa cron, base de dados, ficheiros e e-mail em conjunto. O Studio e o Agency têm
um preço único para toda a organização.

### O IVA está incluído?

Não. Todos os preços nesta página são líquidos. Uma empresa na UE com um número de IVA válido paga o preço líquido na Figala; para um
particular, o checkout mostra o total com IVA antes da encomenda.
