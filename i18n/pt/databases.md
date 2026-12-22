---
description: Postgres, MariaDB e Valkey na Figala: criar uma base de dados, as variáveis que a aplicação recebe, cópias de segurança, restauro para um momento exato, túneis, consultas só de leitura e acesso público.
updated: 2026-11-20
source: databases.md
source_hash: c0ec5bb47fce182e
translation: machine
---
# Bases de dados

Cada ambiente de um projeto pode ter uma base de dados: **Postgres** (17 ou 18, por predefinição 18), **MariaDB** (12) ou
**Valkey** (9). O Postgres está incluído em todos os planos; o MariaDB e o Valkey estão incluídos nos planos Pro, Studio e Agency ([preços](https://figala.dev/pricing.md)).
A base de dados é executada junto da aplicação, no mesmo projeto, e o seu tamanho está incluído no plano.

## Criar uma base de dados

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Ou no `figala.toml`, onde é criada na próxima implementação:

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Com MCP: `add_database` e, em seguida, `database_status` com `wait_seconds: 50` até o estado ser `ready`.

## As variáveis que a aplicação recebe

Quando é criada uma base de dados, o ambiente recebe uma variável que aponta para ela, se ainda não tiver uma:
`DATABASE_URL` (Postgres, MariaDB) ou `REDIS_URL` (Valkey). É uma referência, `${{db.DATABASE_URL}}`, pelo que o valor é
sempre o atual. As outras chaves podem ser referenciadas da mesma forma:

| Motor | Chaves |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Todas são segredos: os seus valores nunca são devolvidos pela API, pela CLI nem por uma ferramenta MCP. O endereço fica dentro da
rede do projeto; a ligação usa TLS.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
```

## Migrações

Coloque o comando de migração em `predeploy`. É executado uma vez antes de a nova versão receber tráfego; se falhar, a versão
antiga continua em execução.

```toml
[services.web]
predeploy = "npx drizzle-kit migrate"
```

## Cópias de segurança e restauro

| Motor | Cópia de segurança | Restauro |
|---|---|---|
| Postgres | contínua (o write-ahead log a cada 60 segundos) e uma cópia base diária, em armazenamento de ficheiros na UE; no plano gratuito, uma cópia diária guardada durante 3 dias | para qualquer segundo dentro da janela do plano (Pro 14 dias, Business 30); no plano gratuito, para a última cópia diária |
| MariaDB | um dump diário | para o último dump (no máximo, perde-se um dia de dados) |
| Valkey | um snapshot de hora a hora | para o último snapshot (no máximo, uma hora) |

Um restauro nunca substitui a base de dados em execução. Cria uma nova base de dados ao lado dela; verifica-a e, em seguida, troca-a pela atual:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

As bases de dados de pré-visualização não têm cópias de segurança.

## Ligar a partir do seu computador

Não precisa de acesso público para aceder à base de dados: a CLI abre um túnel (um WebSocket para a plataforma) para uma porta
local.

```bash
figala db shell                     # psql (mariadb, valkey-cli), the password in its environment
figala db connect --port 5433       # a local port on 127.0.0.1 for any client
figala run -- npm run seed          # a local command with the app's variables, the database through a tunnel
```

## Consultas

```bash
figala db query "select count(*) from users"
figala db query "select * from orders where id = \$1" --param 42
```

Uma consulta é só de leitura, a menos que passe `--write` (requer administrador e pede confirmação antes). Por predefinição, devolve 200 linhas, no máximo 5000
(`--limit`), e é interrompida ao fim de 15 segundos. Com MCP é `query_database`, sempre só de leitura. Apenas Postgres.

## Apenas Postgres

- **Extensões** (`extensions` no `figala.toml`, ou `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. A `postgis`
  seleciona a imagem PostGIS, pelo que é escolhida no momento em que a base de dados é criada.
- **Pool de ligações:** `figala db pool on` coloca o PgBouncer (modo de transação) à frente; o `DATABASE_URL` passa então a apontar para
  ele, e o `DATABASE_URL_DIRECT` continua a apontar para a base de dados. Execute `figala redeploy` depois.
- **Acesso público:** `figala db public on --allow 203.0.113.0/24` abre `<db>--<project>.db.figala.app` aos
  endereços que indicar. Ligue-se com verificação completa do certificado: `figala db ca` guarda a CA da base de dados
  (`sslmode=verify-full`).
