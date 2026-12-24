---
description: Postgres, MariaDB e Valkey na Figala: criar uma base de dados, as variáveis que a aplicação recebe, cópias de segurança, restauro para um momento exato, túneis, consultas só de leitura e acesso público.
updated: 2026-12-24
source: databases.md
source_hash: 8aaa4fd5d23410f5
translation: machine
---
# Bases de dados

Cada ambiente de um projeto pode ter uma base de dados: **Postgres** (17 ou 18, a predefinição é 18), **MariaDB** (12) ou
**Valkey** (9). O Postgres está em todos os planos; o MariaDB e o Valkey estão no Pro, Studio e Agency ([preços](https://figala.dev/pricing.md)).
A base de dados é executada ao lado da aplicação, no mesmo projeto, e o seu tamanho é definido pelo plano.

## Criar uma base de dados

```bash
figala db create                     # Postgres 18, named db
figala db create --engine valkey     # or mariadb
figala redeploy                      # the app picks up the new variable
```

Ou em `figala.toml`, caso em que é criada na próxima implementação (deployment):

```toml
[databases.db]
engine = "postgres"
version = 18
extensions = ["pgvector"]
```

Com MCP: `add_database`, depois `database_status` com `wait_seconds: 50` até estar `ready`.

## As variáveis que a aplicação recebe

Quando uma base de dados é criada, o ambiente recebe uma variável que aponta para ela, se ainda não tiver nenhuma:
`DATABASE_URL` (Postgres, MariaDB) ou `REDIS_URL` (Valkey). É uma referência, `${{db.DATABASE_URL}}`, pelo que o valor é
sempre o atual. As outras chaves podem ser referenciadas da mesma forma:

| Motor | Chaves |
|---|---|
| Postgres | `DATABASE_URL`, `DATABASE_URL_DIRECT`, `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` |
| MariaDB | `DATABASE_URL`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` |
| Valkey | `REDIS_URL`, `VALKEY_URL`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |

Todas elas são [segredos](secrets.md): a listagem das variáveis não mostra os seus valores e nenhuma ferramenta MCP os devolve. O
endereço está dentro da rede do projeto; a ligação é TLS.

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
| Postgres | contínua (o write-ahead log a cada 60 segundos) e uma cópia de segurança base diária, em armazenamento de ficheiros na UE; no plano gratuito, uma cópia de segurança diária conservada durante 3 dias | para qualquer segundo dentro da janela do plano (Pro 14 dias, Business 30); no plano gratuito, para a última cópia de segurança diária |
| MariaDB | um dump diário | para o último dump (no máximo, um dia de dados perdidos) |
| Valkey | um snapshot de hora a hora | para o último snapshot (no máximo, uma hora) |

Um restauro nunca substitui os dados da base de dados em execução. Cria uma nova ao lado dela; você verifica-a e depois coloca-a no lugar da antiga:

```bash
figala db backups                              # what can be restored, from when
figala db restore --to 2026-11-19T09:30:00Z    # into a new database; the old one keeps running
figala db restores                             # its state, and the actual time it reached
figala db swap <restore id>                    # asks first; the address and DATABASE_URL stay the same
```

As bases de dados de pré-visualização não têm cópias de segurança.

## Ligar a partir do seu computador

Não precisa de acesso público para chegar à base de dados: a CLI abre um túnel (um WebSocket para a plataforma) para uma porta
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

Uma consulta é só de leitura, a menos que passe `--write` (administrador, pede confirmação primeiro). Devolve 200 linhas por predefinição, no máximo 5000
(`--limit`), e para ao fim de 15 segundos. Com MCP é `query_database`, sempre só de leitura. Apenas Postgres.

## Apenas Postgres

- **Extensões** (`extensions` em `figala.toml`, ou `--extension`): `pgvector`, `postgis`, `postgis_topology`,
  `postgis_raster`, `fuzzystrmatch`, `address_standardizer`, `pg_trgm`, `citext`, `uuid-ossp`, `pgcrypto`, `hstore`,
  `btree_gin`, `btree_gist`, `unaccent`, `ltree`, `tablefunc`, `intarray`, `cube`, `earthdistance`, `bloom`. `postgis`
  seleciona a imagem PostGIS, pelo que é escolhida quando a base de dados é criada.
- **Pooler de ligações:** `figala db pool on` coloca o PgBouncer (modo de transação) à frente; `DATABASE_URL` passa então a apontar para
  ele, e `DATABASE_URL_DIRECT` continua a apontar para a base de dados. Execute `figala redeploy` a seguir.
- **Acesso público:** `figala db public on --allow 203.0.113.0/24` abre `<db>--<project>.db.figala.app` aos
  endereços que indicar. Ligue-se com verificação completa do certificado: `figala db ca` guarda a CA da base de dados
  (`sslmode=verify-full`).
