---
description: Exportar um projeto Figala e mudar para outro fornecedor, para a sua própria infraestrutura ou sair com apagamento dos dados (Regulamento dos Dados da UE): o conteúdo e os formatos da exportação, os comandos de restauro, os passos da mudança, as restrições conhecidas e as interfaces abertas.
nav: Exportação e mudança
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Exportação e mudança

Tudo o que executa na Figala pode ser retirado, gratuitamente, em qualquer momento e sem aviso prévio. Esta página é o plano de saída
ao abrigo do Regulamento dos Dados da UE (Regulamento (UE) 2023/2854, artigos 25.º e 26.º): o procedimento, as ferramentas, os formatos, as
restrições conhecidas e como estimar o tempo. A parte contratual está nos [Termos de Mudança e Exportação](/legal/switching).

## Iniciar uma exportação

Uma exportação contém o projeto inteiro: todas as bases de dados, volumes e variáveis, as definições e o último código-fonte carregado.

| Onde | Como |
|---|---|
| Painel | as Definições do projeto, Exportar |
| CLI | `figala export --download ./export` (aguarda e depois guarda todas as partes na pasta) |
| API | `POST /v1/projects/{id}/export`, depois `GET /v1/exports/{id}` até `status` ser `ready` |
| MCP | `export_project` |

Apenas os proprietários e os administradores podem iniciar uma exportação, porque esta contém todos os segredos. As partes são montadas a partir de instantâneos
recentes e ficam disponíveis para transferência durante 7 dias. `GET /v1/exports/{id}` devolve um link assinado para cada parte concluída, válido durante uma hora;
cada pedido devolve novos links e fica registado no registo de auditoria.

## O que contém

| Caminho na exportação | Conteúdo | Formato e norma | Restauro |
|---|---|---|---|
| `figala.toml` | serviços, bases de dados, volumes, armazenamento de ficheiros, definições do e-mail da aplicação | TOML 1.0; o esquema está em [figala.toml](/docs/figala-toml) | lido por `figala deploy`, ou traduza-o para a configuração da sua nova plataforma |
| `variables.json` | as variáveis de todos os âmbitos, com os segredos | JSON (RFC 8259) | importe-o para o cofre de segredos da nova plataforma |
| `env/<service>.env` | as variáveis de execução resolvidas de cada serviço | dotenv (`KEY=value`, uma por linha) | `--env-file` no Docker, ou carregue-o com source |
| `databases/<name>.dump` | base de dados Postgres | dump do Postgres no formato custom | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | base de dados MariaDB | dump SQL, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | base de dados Valkey | ficheiro RDB (Valkey e Redis) | coloque-o no diretório de dados como `dump.rdb` antes de iniciar |
| `volumes/<name>.tar.gz` | um volume | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (como root, os proprietários e as permissões são mantidos) |
| `file-storage/<bucket>.json` | a lista de objetos de cada bucket | JSON | copie os objetos com a chave S3 do bucket (abaixo) |
| `source/` | o último código-fonte carregado de cada serviço | os ficheiros tal como foram carregados | faça o build na nova plataforma; o código do GitHub fica no seu repositório |
| `manifest.json`, `README.md` | as partes com os respetivos tamanhos, os passos acima | JSON, Markdown | |

Os objetos do armazenamento de ficheiros não são copiados para a exportação: ficam no bucket até a conta ser eliminada, e
você copia-os diretamente com qualquer ferramenta S3. Obtenha a chave do bucket com `GET /v1/buckets/{id}/credentials` e depois, por exemplo:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## O que mais pode levar

| Dados | Como |
|---|---|
| Imagem de contentor da versão em execução | mediante pedido, gratuitamente: escreva para support@figala.dev indicando o projeto e o serviço. Recebe um arquivo de imagem OCI (OCI Image Format Specification), que pode ser carregado com `docker load`, `podman load` ou `skopeo copy oci-archive:...` |
| Registos da aplicação, do build e da implementação | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (dentro do período de retenção do plano) |
| Histórico de implementações, utilização, domínios, membros e funções, definições de notificação, registo de auditoria | a API, em JSON ([API](/docs/api)) |
| Registo de entregas e lista de supressões do e-mail da aplicação | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Faturas | PDF, na página de Faturação |

Não são exportáveis, porque dizem respeito apenas ao funcionamento interno da plataforma: os registos e as métricas internos dos
componentes da própria plataforma, a configuração da nossa infraestrutura, as nossas regras de deteção de abusos e o nosso software. As chaves
privadas que assinam o e-mail da sua aplicação ficam connosco; o novo fornecedor cria as suas.

## Mudar ou sair

Utilize a opção de mudança do formulário de cancelamento (Faturação, Terminar contratos aqui), ou
`POST /v1/orgs/{org}/cancellations` com `switching`, ou escreva para legal@figala.dev. Funciona para toda a subscrição ou
para um único projeto.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | O que acontece |
|---|---|
| `provider` | mudar para outro fornecedor: o período de pré-aviso (o resto do ciclo pago, no máximo dois meses, também na faturação anual), depois a transição que escolheu (0-30 dias) ao preço habitual |
| `on_premises` | mudar para a sua própria infraestrutura: o mesmo que `provider` |
| `erase` | sair sem mudar: o contrato termina no fim do período de pré-aviso e os dados são apagados logo a seguir (podem ser restaurados mediante pedido durante 7 dias); `keep_data: true` mantém-nos disponíveis para transferência durante 76 dias, em vez disso |

Durante a mudança:

- **A mudança está concluída:** `POST /v1/orgs/{org}/cancellations/{id}/completed`, ou o botão na página de Faturação. O
  contrato termina então o mais cedo possível: no fim do período de pré-aviso, ou cerca de uma hora depois, se este já tiver passado.
- **Não concluída:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. O contrato continua ao preço habitual até
  enviar um novo aviso de mudança; nada para e nada é apagado. Escreva para support@figala.dev sobre o que ficou bloqueado.
- **Mais tempo:** `POST /v1/orgs/{org}/cancellations/{id}/transition` com `ends_at`. Até uma hora antes do fim, a transição pode ser prolongada uma vez, até 12
  meses, e encurtada até ao fim do período de pré-aviso.
- Sem mensagem, a mudança é considerada concluída no fim da transição; perguntamos-lhe por e-mail sete dias antes.

Após o fim, os montantes já pagos relativos ao período posterior ao fim são reembolsados com uma nota de crédito. Um projeto que mudou de fornecedor
não regressa ao plano gratuito, a menos que defina `stay_free: true`; fica parado e os seus dados podem ser exportados durante 76 dias. Depois disso, os
dados são apagados; podem ser restaurados mediante pedido durante mais 7 dias e, depois, são apagados definitivamente, incluindo as cópias de segurança, e
confirmamo-lo por e-mail. As faturas são conservadas conforme exigido por lei.

## O procedimento

1. **Prepare o destino.** Crie os serviços, as bases de dados e os buckets na nova plataforma; o `figala.toml` lista o que precisa.
2. **Exportação de teste.** Faça uma exportação com antecedência: o `manifest.json` mostra o tamanho de cada parte e a exportação mostra quanto tempo demorou.
   Esta é a sua estimativa de tempo para a execução final.
3. **Configure primeiro o e-mail.** O e-mail da aplicação deixa de funcionar quando os registos do seu domínio deixarem de apontar para nós: configure o novo remetente antes
   de mover o domínio.
4. **Pare as escritas e faça a exportação final.** Uma exportação é um instantâneo: o que a sua aplicação escrever depois dela não está incluído. Coloque a aplicação em
   modo de manutenção ou reduza a escala para zero (`figala scale 0 --service <service>`) e depois exporte novamente.
5. **Restaure** com os comandos da tabela acima e copie o armazenamento de ficheiros.
6. **Mova os domínios.** Reduza o TTL do registo DNS um dia antes; os resolvedores podem usar o endereço antigo até o TTL antigo expirar.
7. **Informe-nos** de que a mudança está concluída.

## Estimar o tempo

O tempo corresponde sobretudo ao tamanho dos dados dividido pela velocidade do elo mais lento: a nossa exportação, a sua transferência e o
restauro no destino. O `manifest.json` da exportação indica o tamanho de cada parte, e uma exportação de teste indica a duração do
nosso lado (`started_at` e `finished_at` de `GET /v1/exports/{id}`). O tempo de restauro do Postgres depende dos índices; `pg_restore --jobs=<n>` restaura tabelas em paralelo. Para um
armazenamento de ficheiros grande, copiar os objetos diretamente do bucket com `rclone copy --transfers=<n>` é a forma mais rápida.

## Eliminar um projeto e restaurá-lo

Eliminar um projeto (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) para as suas aplicações de imediato e remove
os seus endereços públicos, os seus domínios próprios, os seus domínios de e-mail da aplicação e as suas credenciais SMTP. Os seus volumes, bases de dados,
armazenamento de ficheiros, variáveis, imagens e cópias de segurança são mantidos durante 7 dias, e o projeto pode ser restaurado:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

O projeto restaurado tem os dados que tinha no momento da eliminação, e as suas aplicações voltam a iniciar. Adicione novamente os seus domínios próprios
(`figala domains add <host>`; ficam reservados para a sua organização durante 30 dias), bem como os seus domínios de e-mail da aplicação e as
credenciais SMTP. Um projeto pago continua pago se o seu período pago não tiver terminado; caso contrário, regressa ao plano gratuito se couber nele,
ou fica parado até voltar a contratar um plano.

Após 7 dias, o projeto é eliminado definitivamente, incluindo as suas cópias de segurança. Para o apagar de imediato, sem os 7 dias:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`) ou, para um projeto já
eliminado, `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). O seu namespace, volumes e
bases de dados desaparecem em minutos, o armazenamento de ficheiros e as cópias de segurança no prazo de uma hora, as imagens no prazo de um dia. Esta ação não pode ser anulada.

Um serviço eliminado também pode ser restaurado durante 7 dias, com o seu volume e o seu endereço: `figala services deleted` e depois
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Interfaces e normas abertas

| Interface | Especificação |
|---|---|
| API REST | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | o protocolo frontend/backend do PostgreSQL, clientes padrão e `pg_dump` |
| MariaDB | o protocolo cliente/servidor do MariaDB, clientes padrão |
| Armazenamento de ficheiros | a API do Amazon S3 (o subconjunto suportado pelo Cloudflare R2) |
| E-mail da aplicação | SMTP (RFC 5321) com TLS |
| Imagens de contentor | as especificações OCI Image Format e OCI Distribution |
| Ficheiros de dados | JSON (RFC 8259), TOML 1.0, tar e gzip (RFC 1952), dotenv |

Todas são abertas e gratuitas, para si e para o fornecedor para o qual mudar.
