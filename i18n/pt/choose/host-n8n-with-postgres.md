---
description: Execute o seu próprio n8n com PostgreSQL, HTTPS, webhooks, e-mail e cópias de segurança: o que é necessário, quanto custa em várias plataformas e a configuração que o implementa na Figala.
nav: Alojar o n8n com Postgres
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# Alojar o n8n com PostgreSQL

**Resposta curta.** Um n8n autoalojado precisa de um contentor que nunca seja suspenso, cerca de 1 GB de memória, uma base de dados PostgreSQL, um endereço
HTTPS público para os webhooks e uma chave de encriptação fixa. Na Figala, o modelo do n8n configura tudo isto em cerca de dois minutos no
Pro, por 12 € por mês, e o Postgres pode voltar a qualquer segundo dos últimos 14 dias. Um servidor próprio ou uma plataforma que execute qualquer
contentor fica mais barato se você tratar das cópias de segurança. O n8n Cloud é a escolha certa se não quiser atualizar o n8n por si.

Esta página foi escrita pela Figala. Os factos sobre o n8n provêm da respetiva documentação e os preços das páginas dos próprios fornecedores,
consultadas a 23 de dezembro de 2026 e indicadas em [Fontes](sources.md#host-n8n-with-postgres).

## Porquê PostgreSQL

Por predefinição, o n8n usa SQLite: um ficheiro ao lado do programa. Também suporta PostgreSQL 16, 17 e 18. Com PostgreSQL

- os fluxos de trabalho, as credenciais e o histórico das execuções ficam numa base de dados com cópias de segurança reais,
- o contentor pode ser substituído ou atualizado sem os perder,
- pode passar mais tarde para o modo de fila com vários workers.

## O que o n8n precisa

| Necessidade | Motivo |
|---|---|
| Um contentor sempre ativo | um fluxo de trabalho com um agendamento ou um webhook não arranca numa aplicação suspensa |
| Cerca de 1 GB de memória | o editor e as execuções partilham um processo |
| PostgreSQL | ver acima |
| Uma `N8N_ENCRYPTION_KEY` fixa | o n8n encripta com ela as credenciais guardadas; com uma chave nova, não podem ser lidas |
| O endereço público em `N8N_WEBHOOK_URL` | caso contrário, o n8n mostra endereços de webhook a que ninguém consegue aceder |
| SMTP | convites e reposições de palavra-passe |
| Um pequeno volume para `/home/node/.n8n` | definições e ficheiros escritos pelos fluxos de trabalho |

## Quanto custa

Por mês, sem IVA, para um n8n e o respetivo PostgreSQL:

| Onde | Preço | Quem atualiza e faz as cópias de segurança |
|---|---|---|
| **Figala** Pro | 12 € | a Figala gere o Postgres e as respetivas cópias de segurança; você altera a versão do n8n |
| **Hostim.dev** | cerca de 3.50 € | cópias de segurança diárias da base de dados, 7 dias; você altera a versão do n8n |
| **Sliplane** servidor Starter | 9 € | o seu próprio contentor Postgres no mesmo servidor, sem cópias de segurança geridas; com Postgres gerido, 28 € |
| **Pethost** Starter | 9.99 € | snapshots todas as noites; a máquina tem espaço para mais aplicações |
| **n8n Cloud** Starter | 20 €, com faturação anual | o n8n faz tudo; 2,500 execuções por mês |

O n8n autoalojado não tem limite no número de execuções. Na Figala usa toda a memória do Pro, por isso planeie-o como um projeto à parte.

## Implementar (deploy) na Figala

O modelo está em [figala.dev/templates](https://figala.dev/templates). Com a CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Ou diga ao seu agente:

<!-- prompt -->

> Implementa o modelo do n8n na Figala com uma base de dados Postgres e dá-me o endereço.

<!-- /prompt -->

É necessário um plano pago, porque a aplicação nunca é suspensa e tem um volume; o comando fornece o link de pagamento. Este é o
conteúdo do modelo, caso prefira mantê-lo no seu próprio repositório:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

A chave de encriptação é gerada uma única vez e mantém-se igual em cada implementação (deployment). Quando medimos o modelo, o n8n respondeu no seu
endereço de verificação de estado 130 segundos após o arranque, com as tabelas criadas.

**O primeiro visitante torna-se o proprietário do n8n.** Por isso, o endereço permanece fechado a todos, exceto a si, até ter criado a
conta de proprietário e aberto o endereço.

## Mover um n8n existente

1. Defina a chave de encriptação antiga no novo n8n: `figala env set N8N_ENCRYPTION_KEY`, com o valor do `.env` antigo ou do
   ficheiro `config` na respetiva pasta `.n8n`. Sem ela, as credenciais guardadas não podem ser lidas.
2. Se o antigo usar PostgreSQL, copie a base de dados como descrito em [Migrar de outra plataforma](../migrate.md); os
   fluxos de trabalho, os utilizadores e as credenciais são copiados com ela.
3. Se usar SQLite, transfira os fluxos de trabalho no editor antigo, importe-os no novo e introduza novamente as credenciais.
4. Abra cada fluxo de trabalho que arranque com um webhook e altere o endereço no serviço que o chama.

Se tiver um ficheiro Compose, [o conversor](../docker-compose.md) escreve a configuração a partir dele.

## Quando a Figala não é o sítio certo

- **Precisa do modo de fila com vários workers.** Isso implica um n8n principal, workers e Valkey, mais do que a memória do Pro: conte com o
  Business, 49 €.
- **Disponibiliza o n8n aos seus clientes.** A licença do n8n permite a sua própria utilização interna, em qualquer alojamento.
- **Os seus fluxos de trabalho usam horas de tempo de processador todos os dias.** Um servidor próprio fica mais barato.

## Perguntas

### O n8n pode ser executado num plano gratuito?

Não de forma útil. No plano gratuito da Figala, a aplicação é suspensa após 15 minutos sem visitantes, e um agendamento dentro do n8n não a
reativa.

### Como atualizo o n8n?

Altere a versão em `image` e implemente. O n8n para por um momento, porque duas cópias não podem usar o mesmo volume. Antes de um grande
salto de versão, leia as notas do n8n sobre alterações incompatíveis; se algo correr mal, restaure a base de dados para o minuto anterior à atualização e
volte à versão anterior.

### O n8n consegue aceder à minha base de dados noutro fornecedor?

Sim, as ligações de saída estão abertas, exceto nas portas SMTP 25, 465 e 587.
