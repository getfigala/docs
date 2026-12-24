---
description: E-mail transacional a partir da sua aplicação na Figala: como ativá-lo, as variáveis SMTP, o seu domínio de envio com três CNAME e DMARC, os limites mensais, as devoluções e o registo.
nav: E-mail da aplicação
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# E-mail da aplicação

A sua aplicação pode enviar e-mail transacional (confirmações de registo, reposições de palavra-passe, recibos, notificações) a partir do seu próprio
domínio por SMTP. A Figala recebe a mensagem, guarda-a até ser entregue e regista as devoluções e as queixas. Não
há caixas de correio, nem reencaminhamento, nem newsletters: o e-mail da aplicação destina-se a mensagens que uma pessoa recebe porque fez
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
| `SMTP_FROM` | `noreply@<your domain>` quando um domínio de envio estiver ativo; antes disso, o endereço partilhado, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Referencie-as em `figala.toml` como `${{mail.SMTP_URL}}`. A credencial só funciona a partir do próprio ambiente
desse serviço; uma aplicação noutro local não a pode utilizar.

## O seu domínio de envio

O remetente (`From`, e o envelope) tem de pertencer a um domínio de envio do projeto ou a um subdomínio deste. Adicione a raiz
(`example.com`); a Figala fornece três registos `CNAME`, e um registo `DMARC` se o domínio não tiver nenhum:

| Tipo | Nome | Aponta para |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | um nome sob `dk.figala.app` (indicado no resultado do comando) |
| `CNAME` | `ahasend2._domainkey.example.com` | um nome sob `dk.figala.app` (indicado no resultado do comando) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (as devoluções regressam aqui) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, apenas se ainda não tiver DMARC (torná-lo mais restritivo fica ao seu critério) |

O resultado do comando indica o seu fornecedor de DNS, inclui uma ligação para a respetiva página de DNS e apresenta os nomes dos registos na forma que essa página pede
([Domínios próprios](domains.md) explica mais). Na Cloudflare, deixe estes registos `CNAME` em modo apenas DNS (nuvem cinzenta).

O seu e-mail existente (MX, SPF do seu fornecedor de caixas de correio) não muda. `figala mail domains status example.com` (ou
`mail_dns_status`) mostra cada registo com a resposta atual do DNS.

## Antes de o seu domínio estar ativo

A aplicação envia a partir do endereço partilhado `<name>@apps.figala.app`, em que `<name>` é o endereço figala.app do projeto, para qualquer
destinatário. As respostas vão para o proprietário do projeto, a menos que a aplicação defina o seu próprio `Reply-To`. As regras deste endereço são as mesmas
em todos os planos:

- no máximo **50 mensagens por dia e 200 por mês** por projeto;
- uma queixa de spam ou três devoluções em 30 dias fecham-no para o projeto, porque todas as aplicações no endereço partilham a sua
  reputação. Num plano pago, o seu próprio domínio continua a enviar; no plano gratuito, o envio para até analisarmos a situação.

No plano gratuito, este é o único remetente: um domínio de envio próprio requer um plano pago. Num plano pago, quando o seu domínio estiver
ativo, **volte a implementar (deploy)**: a implementação (deployment) coloca o novo endereço em `SMTP_FROM`. Até lá, a aplicação em execução pode continuar a enviar
a partir do endereço partilhado.

## Limites

- **Por mês**, com o plano: gratuito 200 (no máximo 50 por dia), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  mensagens; mais em pacotes de 10,000 (não disponíveis no plano gratuito). Aos 80% recebe um aviso; aos 100% o servidor recusa novas mensagens (`550 [mail.quota]`) até ao
  mês seguinte ou até à compra de um pacote. A partir do endereço partilhado, no máximo 200 destas.
- **Nos primeiros 14 dias de um projeto novo**: no máximo 100 mensagens por dia num plano pago (o plano gratuito mantém-se em 50 por dia). Depois disso,
  não há limite diário: conta o limite mensal, e no máximo um quarto deste é enviado numa hora (`451` acima desse valor).
- **Um destinatário por mensagem**, no máximo 10 MB.
- **O envio em massa é recusado.** Se a mesma mensagem for enviada para muitos endereços diferentes no espaço de uma hora (20 para um projeto
  novo), o envio para no projeto: é este o aspeto de um formulário de contacto comprometido.
- Uma recusa temporária é `451`: tente novamente mais tarde, como os clientes SMTP fazem automaticamente.

## Devoluções, queixas e o registo

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Uma devolução permanente ou uma queixa de spam coloca o endereço na lista de supressão do projeto: as mensagens para esse endereço são recusadas com
`550`, para que a sua reputação de remetente se mantenha limpa. Se o endereço voltar a funcionar, remova-o com
`figala mail suppressions remove <address>`. Com MCP: `mail_log`, `mail_suppressions`.

## SMTP de saída para outros fornecedores

Os servidores não permitem ligações de saída para a Internet nas portas 25, 465 e 587. Para enviar através de outro
fornecedor (um serviço de newsletters, por exemplo), utilize a respetiva API HTTP.
