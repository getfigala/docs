---
description: Todos os limites da Figala num só sítio, com franqueza: o edge, a sandbox, os builds, a memória, as bases de dados, os registos, o e-mail, os nomes e o que a Figala não faz.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Limites

O que a Figala não consegue fazer e os números dentro dos quais a sua aplicação tem de caber. Os limites que aumentam com o plano estão na
[página de preços](https://figala.dev/pricing.md); esta página indica os que se aplicam em todo o lado e o que fazer em relação a cada um.

## Pedidos (o edge)

Cada pedido passa pelo edge da Cloudflare e por um Cloudflare Tunnel até aos servidores em Nuremberga.

| O quê | Limite | O que fazer |
|---|---|---|
| Corpo do pedido | 100 MB | Carregue ficheiros grandes diretamente para o [armazenamento de ficheiros](storage.md#large-uploads) com um URL pré-assinado. |
| Tempo até ao primeiro byte da resposta | 125 segundos | Envie a resposta em streaming ou passe o trabalho para uma [tarefa pontual](cli.md#figala-job) ou um worker e consulte o resultado periodicamente. |
| SSE e WebSocket | permanecem abertos, mas envie um heartbeat pelo menos a cada 30 segundos | Uma ligação inativa é fechada pelo edge. |
| Cookies em `figala.app` | não estão isolados entre aplicações | `figala.app` ainda não está na Public Suffix List: nunca defina um cookie no próprio `figala.app` e use um domínio próprio para uma aplicação com início de sessão ou pagamentos. |
| O endereço do visitante | `CF-Connecting-IP` | A primeira entrada de `X-Forwarded-For` é escrita pelo visitante e pode ser falsificada. |

## A sandbox

As aplicações e os builds são executados sob gVisor, uma sandbox entre o seu código e o kernel do servidor.

- **Sem ICMP em bruto**: `ping` não funciona a partir de uma aplicação (uma verificação de disponibilidade por HTTP funciona).
- **Sem Docker dentro da aplicação**, sem contentores privilegiados, sem módulos do kernel.
- **As ligações de saída são apenas IPv4** e as portas 25, 465 e 587 estão fechadas para a internet: envie e-mails através do
  [e-mail da aplicação](email.md) ou da API HTTP de um fornecedor.
- **A memória é um limite rígido.** Acima dele, a aplicação é reiniciada (`deploy.oom`); a fatura nunca aumenta.
- **As imagens criadas para musl (Alpine) são mais lentas** sob gVisor do que as de glibc (Debian, Ubuntu): prefira uma imagem base glibc.

## Builds

| O quê | Limite |
|---|---|
| Máquina | 2 vCPU e 2 GiB de memória por build; um build que precise de mais falha com `build.oom` |
| Tempo | 15 minutos (`build.timeout`) |
| Envio (`figala deploy`) | 100 MB comprimido, 1 GB descomprimido, 100,000 ficheiros |
| Um envio aguarda | 24 horas pelo respetivo build |
| Minutos de build e builds em simultâneo | conforme o plano |

A cache de dependências torna o build seguinte mais rápido; o primeiro build de um projeto é feito sem cache.

## Serviços

- **A memória** é partilhada pelos serviços de um projeto, contabilizada como tamanho × instâncias, dentro do plano (gratuito 512 MB, Pro
  1 GB, Business 4 GB, por exemplo duas instâncias de 2 GB). Um serviço aceita `256mb`, `512mb`, `1gb`, `2gb` ou `4gb` (`size` em `figala.toml`).
- **0-10 instâncias** por serviço (`replicas`). Sem esta opção, é o plano que decide: no Business, no ambiente de produção,
  um serviço web, estático ou de imagem sem volume executa **2 instâncias em máquinas separadas**; tudo o resto executa 1
  (pré-visualizações, workers, tarefas cron, serviços com volume, todos os outros planos). `replicas = 1` executa uma. Um serviço com volume
  tem uma instância, e uma nova versão substitui-a com uma breve paragem.
- **Os agendamentos cron** têm cinco campos, em UTC.
- **Tarefas pontuais**: no máximo três em simultâneo por projeto, cada uma com a duração máxima de uma hora.
- **Uma região**: Nuremberga, Alemanha. Não existe uma segunda região nem funções no edge.

## Dados

- **Uma base de dados por ambiente** (Postgres; MariaDB e Valkey a partir do plano Pro). O restauro para um momento exato existe
  apenas para Postgres; com MariaDB é restaurado o último dump diário, com Valkey o último snapshot horário.
- **As bases de dados de pré-visualização** começam vazias e não têm cópias de segurança.
- **Cinco buckets** por projeto.
- **Os registos** são guardados durante 30 dias; o plano gratuito pode pesquisar o último dia. Acima do volume mensal de registos do plano, é guardada uma linha em cada dez
  até ao fim do mês; a aplicação continua a funcionar.

## E-mail

Apenas transacional: sem caixas de correio, sem reencaminhamento, sem newsletters nem envios em massa. Um destinatário por mensagem, no máximo
10 MB, e um número mensal conforme o plano. [E-mail da aplicação](email.md#limits).

## Nomes

- O nome de um projeto tem 3-24 caracteres, o de um serviço e o de uma base de dados 1-20: `[a-z0-9-]`, a começar por uma letra, sem
  `--`. Um nome fica ocupado em toda a Figala, pois faz parte do endereço.
- Nomes como `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` estão reservados; o mesmo acontece com todos os nomes de serviço que começam
  por `pg-`.

## Suporte

O suporte por e-mail é prestado através de `support@figala.dev`, a partir do endereço da sua conta Figala (é assim que o plano é
reconhecido). Os planos Pro, Studio e Agency recebem resposta no prazo de 1 dia útil e o Business no prazo de 4 horas úteis, com prioridade na
fila. O horário de expediente é de segunda a sexta-feira, 9:00-17:00, hora da Hungria (Europe/Budapest), exceto nos feriados nacionais húngaros;
um dia útil corresponde a 8 horas úteis. O plano gratuito não tem suporte por e-mail: ajudam a documentação e a explicação da falha
(`figala deploy` apresenta-a quando uma implementação falha; com MCP, `explain_failure`). A ajuda especializada paga está no painel, junto a uma implementação que falhou.

Na página de uma implementação que falhou, o painel também pode perguntar a um sistema de IA por que motivo falhou. Esta função está identificada como IA, e o
modelo de linguagem (Anthropic, nos Estados Unidos) recebe o final dos registos da implementação, as últimas 100 linhas com os segredos do seu
projeto removidos, e o diagnóstico baseado em regras. Responde na sua língua e pode estar errado. Uma resposta por
implementação, no máximo 10 por mês por organização sem subscrição e 50 com subscrição; a contagem é reposta no dia 1 de cada
mês (UTC). Os agentes usam o `explain_failure` baseado em regras, porque eles próprios são modelos de linguagem.

## O que a Figala não faz

GPUs e execução de modelos de IA, funções no edge, contentores Windows, caixas de correio e reencaminhamento de e-mail, gestão da sua zona DNS
e suporte telefónico 24/7. A Figala ainda não compra domínios por si.
