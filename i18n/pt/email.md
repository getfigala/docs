---
description: E-mail transacional a partir da sua aplicação na Figala: como ativá-lo, as variáveis SMTP, o seu domínio de envio com três CNAME e DMARC, os limites mensais, as devoluções e o registo.
nav: E-mail da aplicação
updated: 2026-12-23
source: email.md
source_hash: d0e09d7578c55a34
translation: machine
---
# E-mail da aplicação

A sua aplicação pode enviar e-mail transacional (confirmações de registo, reposições de palavra-passe, recibos, notificações) a partir do seu próprio
domínio por SMTP. A Figala recebe a mensagem, guarda-a até ser entregue e regista as devoluções e as queixas. Não
há caixas de correio, reencaminhamento nem newsletters: o e-mail da aplicação destina-se a mensagens que uma pessoa recebe porque fez
algo na sua aplicação.

## Ativar

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Ou `figala mail enable` e `figala mail domains add example.com`; com MCP: `mail_setup`. Cada serviço do projeto
recebe então a sua própria credencial SMTP através destas variáveis:

| Variável | Valor |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS desde o primeiro byte) |
| `SMTP_USER`, `SMTP_PASSWORD` | a credencial do serviço |
| `SMTP_FROM` | `noreply@<your domain>` quando um domínio de envio estiver ativo; antes disso, no plano gratuito `<name>@apps.figala.app`, num plano pago o remetente de teste |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Referencie-as em `figala.toml` como `${{mail.SMTP_URL}}`. A credencial só funciona a partir do ambiente desse mesmo
serviço; uma aplicação noutro local não a pode utilizar.

## O seu domínio de envio

O remetente (`From` e o envelope) tem de pertencer a um domínio de envio do projeto ou a um subdomínio deste. Adicione a raiz
(`example.com`); a Figala indica três registos `CNAME` e um registo `DMARC` se o domínio não tiver nenhum:

| Tipo | Nome | Aponta para |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | um nome sob `dk.figala.app` (indicado no resultado) |
| `CNAME` | `ahasend2._domainkey.example.com` | um nome sob `dk.figala.app` (indicado no resultado) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (as devoluções regressam aqui) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, apenas se ainda não tiver DMARC (torná-lo mais restritivo fica ao seu critério) |

O seu e-mail existente (MX, SPF do seu fornecedor de caixas de correio) não se altera. `figala mail domains status example.com` (ou
`mail_dns_status`) mostra cada registo com o que o DNS responde neste momento.

Até um domínio estar ativo:

- **No plano gratuito** não há domínio de envio próprio (um domínio próprio requer um plano pago). A aplicação envia a partir de
  `<name>@apps.figala.app`, em que `<name>` é o endereço figala.app do projeto, para qualquer destinatário. As respostas vão para o
  proprietário do projeto, a menos que a aplicação defina o seu próprio `Reply-To`.
- **Num plano pago** a aplicação pode enviar mensagens de teste a partir de `<project>@sandbox.figala.dev`, apenas para os endereços verificados
  da equipa do projeto (50 por dia por projeto).

## Limites

- **Por mês**, com o plano: gratuito 200 (no máximo 50 por dia), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  mensagens; mais em pacotes de 10,000 (não disponíveis no plano gratuito). Aos 80% recebe um aviso; aos 100% o servidor recusa novas mensagens (`550 [mail.quota]`) até ao mês
  seguinte ou até adquirir um pacote.
- **Nos primeiros 14 dias de um projeto novo**: no máximo 100 mensagens por dia num plano pago (o plano gratuito mantém-se em 50 por dia).
- **Um destinatário por mensagem**, no máximo 10 MB.
- **O envio em massa é recusado.** Se a mesma mensagem for enviada para muitos endereços diferentes no espaço de uma hora (20 para um projeto
  novo), o envio é interrompido para o projeto: é este o aspeto de um formulário de contacto comprometido.
- Uma recusa temporária é `451`: tente novamente mais tarde, como os clientes SMTP fazem por si próprios.

## Devoluções, queixas e o registo

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Uma devolução definitiva (hard bounce) ou uma queixa de spam coloca o endereço na lista de supressão do projeto: as mensagens para esse endereço são recusadas com
`550`, para que a sua reputação de remetente se mantenha limpa. Se o endereço voltar a funcionar, remova-o com
`figala mail suppressions remove <address>`. Com MCP: `mail_log`, `mail_suppressions`.

## SMTP de saída para outros fornecedores

Os servidores não permitem ligações de saída nas portas 25, 465 e 587 para a Internet. Para enviar através de outro
fornecedor (um serviço de newsletters, por exemplo), utilize a respetiva API HTTP.
