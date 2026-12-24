---
description: Treze plataformas de alojamento de aplicações que funcionam na Europa, comparadas pela empresa responsável, pelo proprietário dos servidores, pelas cópias de segurança do Postgres, pelas tarefas em segundo plano e pelo preço de entrada com uma base de dados.
nav: Alojamento de aplicações na Europa
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Plataformas europeias de alojamento de aplicações, comparadas

**Resposta curta.** Para uma aplicação com uma base de dados que tem de permanecer na UE, considere a Scalingo e a Clever Cloud (França), a Sliplane
e a Nodion (Alemanha), a Upsun e a Scaleway (França), a Zerops (República Checa) e a Figala (uma empresa britânica com servidores na
Alemanha). Se os servidores não puderem pertencer a uma empresa americana, verifique primeiro a Scalingo, a Clever Cloud em Paris, a Sliplane e a
Hostim.dev, e peça-lhes a lista completa de subcontratantes ulteriores. A plataforma partilhada da Northflank funciona na Google Cloud e no
Azure, e a Figala utiliza a Cloudflare, uma empresa americana, no edge da rede.

Esta página é escrita pela Figala. Os factos sobre as outras plataformas provêm das respetivas páginas, lidas em 23 de dezembro de 2026 e indicadas
em [Fontes](sources.md#european-app-hosting). "Não documentado" significa que não encontrámos nenhuma declaração, não significa "não".

## Quem a gere e em servidores de quem

| Plataforma | Empresa | Onde funcionam a sua aplicação e a base de dados | De quem são os servidores | Acordo de tratamento de dados |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Reino Unido | Nuremberga, Alemanha | netcup (Alemanha); Cloudflare (EUA) no edge da rede e para armazenar ficheiros e cópias de segurança na sua jurisdição da UE | [público](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, França | França | 3DS Outscale (França) | público |
| **Clever Cloud** | Clever Cloud SAS, França | Paris e outras regiões, também fora da Europa | próprios em Paris; noutros locais, OVHcloud, Scaleway, Ionos e outros | público |
| **Sliplane** | Sliplane GmbH, Alemanha | Alemanha, Finlândia, também EUA e Singapura | Hetzner na Europa | público |
| **Nodion** | Nodion GmbH, Alemanha | Frankfurt, também EUA e Singapura | Leaseweb | no painel de controlo |
| **Hostim.dev** | HOSTIM.DEV UG, Alemanha | Falkenstein, Alemanha | Hetzner | público |
| **Pethost** | um empresário em nome individual registado na Polónia | na UE, o local não é indicado | indicado a pedido | não documentado |
| **Scaleway** (Serverless Containers) | Scaleway SAS, França | Paris, Amesterdão, Varsóvia, Milão | próprios | público |
| **Upsun** | Platform.sh SAS, França | escolhido por projeto | AWS, Google Cloud, Azure, IBM Cloud ou OVHcloud | público |
| **Northflank** | Northflank Ltd, Reino Unido | várias regiões europeias | Google Cloud; Azure para o plano gratuito; é possível utilizar a sua própria conta de cloud | não documentado |
| **Zerops** | Zerops s.r.o., República Checa | Praga, também EUA | vshosting em Praga | público |
| **Ploi Cloud** | Ploi Cloud B.V., Países Baixos | Amesterdão, Frankfurt, Londres, também EUA | UpCloud (Finlândia) | não verificado |
| **Deploio** | Nine Internet Solutions AG, Suíça | Suíça | próprios | não verificado |

## Base de dados, tarefas, e-mail e preço

O preço corresponde a uma aplicação que nunca é suspensa, com 512 MB a 1 GB de memória, e ao Postgres gerido mais pequeno que não seja uma base de dados
de teste gratuita, por mês, sem IVA. Exceto para a Figala, a Pethost e as linhas com um preço único, trata-se da nossa própria soma dos preços indicados.

| Plataforma | Cópias de segurança do Postgres | Worker e cron | E-mail a partir da aplicação | Aplicação e Postgres |
|---|---|---|---|---|
| **Figala** Pro | para qualquer segundo dos últimos 14 dias, incluídas | sim, ambos | 2,500 por mês incluídos | 12 €, com um domínio próprio |
| **Scalingo** | diárias e para um momento exato (7 dias no Starter), incluídas | sim; os contentores do agendador são cobrados | não incluído | 21.60 € |
| **Clever Cloud** | diárias, conservadas durante 7 dias; para um momento exato através do suporte | sim; sem workers em aplicações Docker | extra pago (MailPace) | cerca de 10.90 € |
| **Sliplane** | para um momento exato, 7 dias, incluídas | workers como serviços; cron não documentado | não documentado | 28 € |
| **Nodion** | opcionais, 20% do preço da base de dados por 7 dias | sim, ambos | relay próprio, 0.00025 € por mensagem | 5 €, com base na utilização; 5.60 € com cópias de segurança de 7 dias |
| **Hostim.dev** | diárias, conservadas durante 7 dias; sem restauro para um momento exato | sim | não incluído | 3.50 € |
| **Pethost** | todas as noites, conservadas durante 14 dias | qualquer coisa em Docker; cron da plataforma não documentado | não incluído | 9.99 € por uma máquina partilhada pelas aplicações e bases de dados |
| **Scaleway** | diárias, conservadas durante 7 dias | acionadores cron | produto separado, 300 por mês gratuitos | cerca de 26.60 € mais armazenamento |
| **Upsun** | diárias, conservadas durante 2 dias por predefinição | sim, ambos | incluído, através do SendGrid | a partir de 9 € por projeto mais os recursos |
| **Northflank** | agendamentos horários, diários ou semanais | sim, ambos | não documentado | cerca de $25 |
| **Zerops** | diárias, semanais e mensais | cron incluído | apenas a porta 587 | com base na utilização; $3.60 por 1 GB de memória e uma CPU partilhada |
| **Ploi Cloud** | automatizadas, período de conservação não documentado | um worker é uma aplicação paga separada | não verificado | 30.66 € |
| **Deploio** | diárias | sim, ambos | não verificado | 23 CHF |

Os preços de entrada escondem diferenças. A Sliplane também permite executar o seu próprio contentor Postgres no servidor que paga, sem
custo adicional e sem cópias de segurança geridas. A Hostim.dev e a Nodion são as mais baratas para uma aplicação pequena; a Pethost, para muitas aplicações pequenas.

## O que pode significar "na UE"

Há três perguntas distintas, e uma plataforma pode responder-lhes de forma diferente:

1. **Onde são armazenados os dados?** A região da aplicação, da base de dados e das cópias de segurança. Todas as plataformas acima têm uma localização na
   Europa; em algumas, é necessário escolhê-la ao criar o projeto.
2. **Que empresa os trata?** Uma empresa fora da UE precisa de uma base jurídica para a transferência. A UE tem decisões
   de adequação para o Reino Unido e a Suíça.
3. **A quem pertence a infraestrutura subjacente?** Um proprietário americano pode receber uma ordem de uma autoridade americana mesmo que o
   servidor esteja em Frankfurt. Se isso é importante, a decisão é sua ou do seu cliente.

Para os seus registos do RGPD, precisa do acordo de tratamento de dados e da lista de subcontratantes ulteriores. Os da Figala são públicos:
[acordo](https://figala.dev/legal/dpa), [subcontratantes ulteriores](https://figala.dev/legal/subprocessors).

## Quando escolher cada uma

- **Nenhuma empresa americana no percurso dos seus dados:** consulte a Scalingo, ou a Clever Cloud para a sua região de Paris. A Figala não é adequada:
  a Cloudflare está à frente das aplicações e armazena as cópias de segurança.
- **Um ambiente certificado para o setor público francês:** a Scalingo tem uma região SecNumCloud a pedido.
- **O preço mais baixo para uma aplicação pequena:** Hostim.dev ou Nodion.
- **Muitos projetos pequenos por um só preço:** Pethost, um servidor da Sliplane ou os planos Studio e Agency da Figala.
- **Um preço fixo com base de dados, restauro, e-mail e domínio incluídos, operado pelo seu agente de IA:** Figala.
- **Várias regiões, ou uma região fora da Europa:** Clever Cloud, Northflank ou Upsun.

## Perguntas

### A Figala é uma empresa da UE?

Não. A Figala Tech Ltd está registada no Reino Unido. As aplicações, as bases de dados e os builds são executados em Nuremberga, na Alemanha, e as
cópias de segurança são armazenadas na UE.

### Qual delas tem um plano gratuito?

A Figala tem um, sem limite de tempo e sem cartão; a aplicação é suspensa quando ninguém a visita. A Northflank tem uma sandbox gratuita
que pede um cartão. A Scalingo tem um período de teste de 30 dias, a Upsun de 15 dias, a Hostim.dev e a Ploi Cloud de 5 dias.

### Como posso mudar da Heroku, Render, Railway ou Vercel?

[Migrar de outra plataforma](../migrate.md) contém os passos, e o [conversor de Docker Compose](../docker-compose.md)
escreve a configuração a partir do seu ficheiro.
