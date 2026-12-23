---
description: Que plataformas de alojamento de aplicações conseguem enviar o e-mail da sua aplicação (links de início de sessão, recibos), quanto custa e quais bloqueiam as portas SMTP 25, 465 e 587.
nav: Alojamento que envia e-mail
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: 13ae849d9fe97449
translation: machine
---
# Alojamento de aplicações que consegue enviar e-mail

**Resposta curta.** A maioria das plataformas de aplicações não envia e-mail e várias bloqueiam as portas SMTP, pelo que a sua aplicação precisa de um segundo fornecedor com
uma API HTTP. O e-mail a partir da aplicação faz parte do plano na Figala e na Upsun. A Nodion e a Scaleway têm um serviço próprio com um preço por
mensagem, a Cloudflare inclui 3,000 mensagens no Workers Paid, a Heroku e a Clever Cloud disponibilizam-no como extra.

Esta página é escrita pela Figala. Os factos sobre as outras plataformas provêm das páginas das próprias, lidas em 23 de dezembro de 2026 e listadas
em [Fontes](sources.md#hosting-that-sends-email). Trata de e-mail **transacional**: um link de início de sessão, um recibo, uma notificação. As newsletters precisam de um
serviço de newsletters em todas as plataformas.

## O e-mail está incluído no plano?

| Plataforma | E-mail a partir da aplicação | Preço |
|---|---|---|
| **Figala** | em todos os planos, por SMTP, a partir do seu próprio domínio nos planos pagos | 200 mensagens por mês no Free, 2,500 no Pro, 5,000 no Business |
| **Upsun** | no plano, um relay através da SendGrid; sem garantia de entrega | incluído |
| **Nodion** | o seu próprio relay SMTP | 0.00025 € por mensagem entregue |
| **Scaleway** | o seu próprio serviço, um produto separado | 300 mensagens gratuitas, depois 0.25 € por 1,000 |
| **Cloudflare** | o seu próprio serviço com o Workers Paid, por API ou SMTP | 3,000 por mês incluídas, depois $0.35 por 1,000 |
| **Clever Cloud** | um extra (MailPace) | consoante o tamanho do extra |
| **Heroku** | extras de outras empresas | definido por cada empresa |
| **Scalingo**, **Hostim.dev** | não, e as próprias indicam-no | |
| **Pethost** | não incluído; indica as portas que funcionam com outro fornecedor | |

Quanto a Render, Railway, Vercel, Fly.io, Sliplane, Northflank e Zerops, não encontrámos na respetiva documentação nenhum serviço de e-mail
próprio.

## Que plataformas bloqueiam o SMTP

Se a sua framework envia por SMTP, verifique isto primeiro: a aplicação funciona no seu computador e, no servidor, a ligação excede o tempo
limite.

| Plataforma | Porta 25 | Porta 465 | Porta 587 |
|---|---|---|---|
| **Figala** | fechada | fechada para outros, aberta para o seu próprio `smtp.figala.app` | fechada |
| **DigitalOcean App Platform** | fechada | fechada | fechada |
| **Pethost** | fechada | fechada | fechada; 2525 e 2587 funcionam |
| **Railway** no Free, Trial e Hobby | fechada | fechada | fechada; aberta a partir do Pro |
| **Render** nos serviços web gratuitos | fechada | fechada | fechada; nos pagos, só a 25 está fechada |
| **Scaleway** Serverless Containers | fechada | fechada | não consta da lista de portas fechadas |
| **Zerops** | fechada | fechada | aberta |
| **Vercel**, **Upsun** | fechada | aberta | aberta |
| **Scalingo**, **Koyeb** | fechada | não documentada | a porta recomendada |
| **Heroku** | fechada no Common Runtime | não documentada | não documentada |

Quanto a Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev e Fly.io, não encontrámos nenhuma lista de portas fechadas.

As plataformas fecham estas portas porque uma única aplicação comprometida que envie spam arruína o endereço de todos os que estão no mesmo servidor.

## Enviar e-mail a partir da sua aplicação na Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Após a próxima implementação (deployment), todos os serviços têm `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` e
`SMTP_FROM`. Qualquer biblioteca que suporte SMTP funciona com estas variáveis:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Para o seu domínio próprio, adicione três registos `CNAME`; a Figala assina as mensagens com DKIM e trata das devoluções. A sua caixa de correio na Google
ou na Microsoft não muda. Até o domínio estar ativo, o plano gratuito envia a partir de um endereço em `apps.figala.app` e um plano
pago envia mensagens de teste para a sua equipa. Tudo o resto está em [E-mail da aplicação](../email.md).

O seu agente também o pode fazer:

<!-- prompt -->

> Ativa o e-mail para esta aplicação na Figala, envia a reposição da palavra-passe a partir de example.com e diz-me que registos DNS devo adicionar.

<!-- /prompt -->

## Quando é preferível um fornecedor de e-mail separado

- **Mais de cerca de 15,000 mensagens por mês,** ou um endereço IP dedicado.
- **Newsletters e marketing.** A Figala recusa o envio em massa: se uma mensagem for para muitos endereços, o envio para.
- **Receber e-mail.** A Figala não recebe mensagens para a sua aplicação.
- **As suas outras aplicações já enviam através do mesmo fornecedor.** Utilize a API HTTP desse fornecedor na Figala; passa pela porta 443, que está
  aberta.

## Perguntas

### Preciso de SPF, DKIM e DMARC?

Sim, em todas as plataformas. Sem eles, a mensagem vai parar à pasta de spam. Na Figala, os três registos `CNAME` contêm SPF e
DKIM, e mostramos um registo DMARC se o seu domínio não tiver nenhum.

### O que acontece acima do limite mensal?

Na Figala, recebe um aviso aos 80%. Aos 100%, o servidor recusa novas mensagens com um erro claro até ao mês seguinte ou até comprar um
pacote de 10,000. Não há nenhuma cobrança automática.

### Posso ver se uma mensagem chegou?

`figala mail log --recipient anna@example.org` mostra o que aconteceu a cada mensagem. Um endereço cuja mensagem foi devolvida entra numa
lista de supressão, para que o seu domínio mantenha a reputação.
