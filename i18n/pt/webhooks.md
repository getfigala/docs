---
description: Notificações da Figala por e-mail, webhook, Slack, Discord e Telegram: os eventos, o pedido de webhook assinado e como o verificar, novas tentativas durante 24 horas e como ligar cada canal.
nav: Notificações e webhooks
updated: 2026-12-23
source: webhooks.md
source_hash: 1c53cdead4126fec
translation: machine
---
# Notificações e webhooks

A Figala avisa quando algo precisa da sua atenção: uma implementação (deployment) falhou, um domínio ficou online, um limite está próximo, uma
cópia de segurança está a falhar. Cada evento pode ser enviado por e-mail, para o seu próprio endpoint como webhook assinado e para o Slack, o Discord ou
o Telegram. A escolha é feita por evento na página **Notifications** das definições da sua organização ou com a
[API](/docs/api).

## Canais

| Canal | Como ligar | O que chega |
|---|---|---|
| E-mail | sempre ativo | uma mensagem para cada proprietário e administrador com um endereço verificado |
| Webhook | um URL https seu | um `POST` JSON assinado por cada evento |
| Slack | um URL de webhook de entrada (`https://hooks.slack.com/services/…`) | uma mensagem curta com um link |
| Discord | um URL de webhook do canal (`https://discord.com/api/webhooks/…`) | uma mensagem curta com um link; as menções estão desativadas |
| Telegram | um link de utilização única para o bot da Figala, numa conversa privada ou num grupo | uma mensagem curta com um link |

Uma organização pode ter até 10 canais. Um novo canal do Slack, Discord ou Telegram recebe de imediato uma mensagem de teste.
Os destinos são armazenados de forma encriptada; o painel e a API mostram apenas o anfitrião e os últimos quatro caracteres.

## Eventos

| Evento | Quando | E-mail por predefinição |
|---|---|---|
| `deployment.failed` | um build ou um arranque falhou, em qualquer ambiente | sim |
| `deployment.succeeded` | uma nova implementação está online em produção | não |
| `deployment.rolled_back` | uma reversão está online em produção | não |
| `deployment.created` | uma implementação foi colocada em fila | não |
| `preview.approval_required` | um pull request de um fork aguarda a sua aprovação | sim |
| `job.finished` | uma tarefa pontual terminou ou falhou | não |
| `service.crashed` | um serviço online em produção está sempre a reiniciar: 3 reinícios em 10 minutos ou 4 em 30; `data.restarts` tem a contagem e o intervalo, `data.exit` o último código de saída | sim |
| `service.oom` | um serviço online em produção ficou sem memória e foi reiniciado; `data.memory.limit_mb` é o seu limite, `data.memory.plan_limit_mb` a memória de aplicação do projeto segundo o seu plano, `data.memory.instances` o número de instâncias em que é executado (partilham essa memória) | sim |
| `service.down` | uma aplicação online de um projeto pago deixou de responder no seu endereço `figala.app` (três verificações seguidas a partir do exterior: sem ligação ou um 5xx); uma vez por indisponibilidade | sim |
| `service.recovered` | a aplicação volta a responder após uma indisponibilidade; `data.outage.down_minutes` é a duração | sim |
| `service.errors` | muitos pedidos a uma aplicação online de um projeto pago terminam com um erro do servidor: pelo menos 10 respostas com um 5xx em 5 minutos e pelo menos 20% do total; `data.errors` tem a contagem, o número de pedidos e a percentagem | sim |
| `domain.verified` | um domínio próprio está verificado e o seu certificado está a ser emitido | sim |
| `certificate.issued` | um domínio próprio está online através de HTTPS | sim |
| `domain.failed` | a configuração de um domínio próprio está bloqueada ou os seus registos desapareceram | sim |
| `domain.down` | um domínio próprio online deixou de responder (três verificações seguidas a partir do exterior: sem ligação ou um 5xx); uma vez por indisponibilidade | sim |
| `domain.recovered` | o domínio volta a responder após uma indisponibilidade; `data.domain.down_minutes` é a duração | sim |
| `certificate.expiring` | o certificado de um domínio próprio online expira dentro de 7 dias (a renovação está bloqueada) | sim |
| `mail.domain_verified` | um domínio de envio para o e-mail da aplicação está pronto | sim |
| `mail.domain_failed` | um domínio de envio não consegue enviar (registos desaparecidos, configuração expirada, em pausa) | sim |
| `mail.suspended` | o envio de e-mail da aplicação foi suspenso ou o endereço partilhado foi encerrado para o projeto (devoluções ou queixas acima do limiar) | sim |
| `quota.warning` | um limite está a 80% | sim |
| `quota.reached` | um limite foi atingido | sim |
| `project.plan_changed` | um projeto mudou para outro plano, por exemplo, de volta ao plano gratuito quando um contrato pago terminou | sim |
| `project.paused` | um projeto gratuito é colocado em pausa após 7 dias sem tráfego real | sempre |
| `project.deletion_warning` | um projeto gratuito em pausa será eliminado dentro de 30 ou de 7 dias; está a ser preparada uma exportação recente dos seus dados, que pode ser transferida na página do projeto durante 7 dias depois de concluída | sempre |
| `project.deleted` | um projeto gratuito em pausa foi eliminado após seis meses | sempre |
| `billing.payment_failed` | um pagamento falhou | sempre |
| `database.backup_failed` | a cópia de segurança contínua de uma base de dados está a falhar | sim |
| `database.restore_test_failed` | o teste de restauro mensal de uma base de dados falhou | sim |
| `database.restored` | um restauro terminou | não |
| `security.scan_findings` | a verificação antes da implementação (deploy) encontrou um segredo no código, uma vulnerabilidade crítica ou um `.env` incluído num commit | sempre |
| `maintenance.scheduled` | a Figala anunciou uma manutenção da plataforma: planeada com pelo menos 5 dias de antecedência, uma correção de segurança urgente com um aviso mais curto; `data.maintenance` tem o título, o tipo, o início, o fim e os componentes afetados | sempre |
| `maintenance.reminder` | a manutenção anunciada começa dentro de 24 horas | sempre |
| `maintenance.canceled` | a manutenção anunciada não se vai realizar; `data.maintenance.cancel_reason` indica o motivo | sempre |

`service.crashed`, `service.oom` e `service.errors` são enviados no máximo uma vez por hora por serviço, e cada um deles no máximo uma vez
por dia para a mesma implementação; não são enviados enquanto o serviço está a ser implementado, está suspenso por inatividade ou está parado. Uma falha durante uma implementação (deploy) chega como
`deployment.failed`.

A verificação de disponibilidade é um `GET /` por minuto a partir de uma máquina em Helsínquia, fora da plataforma. Uma aplicação com um domínio próprio online é
verificada nesse domínio (`domain.down`, `domain.recovered`), todas as outras aplicações de um projeto pago no seu endereço `figala.app`. Qualquer
resposta abaixo de 500 conta como disponível, incluindo uma página de início de sessão ou um 404. As aplicações de projetos gratuitos não são verificadas: os pedidos mantê-las-iam
ativas.

O e-mail não pode ser desativado para `billing.payment_failed`, `security.scan_findings`, os eventos de projetos gratuitos
(`project.paused`, `project.deletion_warning`, `project.deleted`) e a manutenção da plataforma (`maintenance.*`; o estado
em tempo real e todos os incidentes estão em https://status.getfigala.com). Um novo canal de webhook, Slack, Discord ou Telegram recebe
as implementações falhadas e online, as indisponibilidades, os erros do servidor, as falhas e os reinícios por falta de memória em produção, as pré-visualizações que aguardam aprovação,
os domínios, os eventos de projetos gratuitos, as cópias de segurança e os testes de restauro que falham, as deteções de segurança e a manutenção da plataforma; pode alterar isto por
evento.

## O pedido de webhook

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: Figala-Webhooks/1 (+https://figala.dev/docs/webhooks)
Figala-Event: deployment.failed
Figala-Event-Id: evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB
Figala-Delivery: 01JD7Q2X6B8N4P2R7S5T3V9W1X
Figala-Signature: t=1763812345,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd

{"id":"evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB","type":"deployment.failed","created_at":"2026-11-22T10:12:25.000Z",
 "org":{"id":"…","slug":"acme"},"project":{"id":"…","name":"shop"},
 "data":{"deployment":{"id":"…","status":"failed","trigger":"build","reason":"build.step_failed: …"},
         "service":{"id":"…","name":"web"},"environment":{"id":"…","name":"production","kind":"production"}}}
```

- `id` é igual em todas as novas tentativas do mesmo evento: processe cada `id` uma única vez.
- `ping` é o evento de teste (a partir de **Send test** na página ou de `POST /v1/webhooks/{id}/test`).
- Responda com qualquer `2xx` no prazo de 10 segundos. Os redirecionamentos não são seguidos.

## Verificar a assinatura

O segredo de assinatura (`fgl_whsec_…`) é mostrado uma única vez, quando cria o webhook ou roda o seu segredo. A assinatura é
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Calcule-a sobre o corpo em bruto, antes de analisar o JSON, e rejeite um
`t` com mais de 5 minutos de diferença em relação ao seu relógio.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyFigala(header, rawBody, secret, toleranceSeconds = 300) {
  const parts = Object.groupBy(header.split(","), (p) => p.slice(0, p.indexOf("=")));
  const t = Number(parts.t?.[0]?.slice(2));
  if (!Number.isInteger(t) || Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest();
  return (parts.v1 ?? []).some((p) => {
    const got = Buffer.from(p.slice(3), "hex");
    return got.length === expected.length && timingSafeEqual(got, expected);
  });
}
```

Após uma rotação do segredo, cada pedido inclui dois valores `v1` durante 24 horas, um com o segredo novo e outro com o
anterior, para que possa fazer a mudança sem perder nenhum evento.

## Novas tentativas

Uma entrega que não recebe um `2xx` é repetida cerca de 1 minuto, 5 minutos, 30 minutos, 2 horas, 6 horas, 12 horas
e 24 horas após o evento (8 tentativas). Um `429` com `Retry-After` é respeitado. Após 10 entregas falhadas seguidas,
o canal é desativado e os proprietários recebem um e-mail; volte a ativá-lo na página. Os canais do Slack e do Discord são
desativados de imediato quando o destino deixa de existir (o canal foi arquivado ou o webhook eliminado), os do Telegram quando o bot
foi bloqueado ou removido do grupo. As últimas 50 entregas de um canal, com o código de resposta, estão na página
e em `GET /v1/notification-channels/{id}/deliveries`; uma entrega falhada pode ser enviada novamente.

## Endereços de webhook

O URL tem de começar por `https://`, não conter nome de utilizador nem palavra-passe, usar a porta 443 ou 1024-65535 e resolver apenas para endereços
públicos. Isto é verificado quando adiciona o webhook e novamente antes de cada pedido, e o pedido é enviado para o
endereço que foi verificado.

## Ligar o Slack, o Discord ou o Telegram

- **Slack:** no Slack, crie um webhook de entrada para o canal (uma aplicação com Incoming Webhooks ativado), copie o seu
  URL e cole-o na página, em **Slack**.
- **Discord:** nas definições do canal, **Integrations**, **Webhooks**, crie um webhook, copie o seu URL e cole-o em
  **Discord**.
- **Telegram:** escolha **Connect** em **Telegram**. O link abre o bot da Figala; prima **Start** (ou escolha um grupo ao qual
  adicionar o bot). O link é válido durante 30 minutos e funciona uma única vez.
