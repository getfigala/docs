---
description: Mover uma aplicação do Deno Deploy para a Figala antes do encerramento em abril de 2027: Deno.serve tal como está, Deno KV para Postgres com um script de cópia testado, Deno.cron como serviço cron, variáveis, uma base de dados Prisma Postgres e o domínio.
nav: Do Deno Deploy
updated: 2026-12-24
source: migrate/deno-deploy.md
source_hash: d6631c9b8429bac1
translation: machine
---
# Migrar do Deno Deploy

O Deno Deploy encerra em abril de 2027: a 9 de outubro de 2026, a equipa do Deno anunciou que se vai juntar à Cloudflare e que o Deno Deploy
continua a funcionar durante mais seis meses. Os clientes pagantes recebem ajuda da equipa para mudar para o Cloudflare Workers. Se preferir manter um processo
de servidor e `Deno.serve`, este é o caminho para a Figala: a aplicação é executada num contentor com o mesmo runtime do Deno.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer altura. Esta página foi escrita pela Figala; o que diz
sobre o Deno Deploy foi lido na documentação do próprio Deno a 24 de dezembro de 2026 ([fontes](#sources)). No mesmo dia, implementámos (deploy) a aplicação de exemplo desta página com a respetiva base de dados
e executámos o comando da sua tarefa noturna no contentor.

## 1. Escrever o figala.toml

O código que responde aos pedidos fica como está. Uma chamada `Deno.serve(handler)` escuta na porta 8000, por isso indique essa porta à Figala. As definições
vêm da chave `deploy` do seu `deno.json` ou da configuração da aplicação no painel:

| No Deno Deploy | Em `figala.toml` |
|---|---|
| Ponto de entrada | `start`, com as permissões escritas por extenso |
| Argumentos | no fim de `start` |
| Comando de instalação, comando de build | `build`; omita-o quando o detetado estiver correto |
| Comando de pré-implementação (pre-deploy) | `predeploy` |
| Diretório da aplicação | `root` |
| `Deno.cron()` | um serviço com `type = "cron"` |
| Prisma Postgres | `[databases.db]` com `engine = "postgres"` |
| Deno KV | uma tabela na mesma base de dados Postgres ([passo 3](#3-replace-deno-kv)) |
| Segredos, variáveis de ambiente | `figala env set KEY=value` |
| Timelines (produção, branch, pré-visualização) | o ambiente de produção e [pré-visualizações](../previews.md) nos pull requests (plano Pro e superiores) |

Um exemplo completo, uma aplicação com uma base de dados, uma migração e uma tarefa noturna:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "deno run --allow-net --allow-env main.ts"
predeploy = "deno run --allow-net --allow-env migrate.ts"
port = 8000
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "0 3 * * *"
command = "deno run --allow-net --allow-env cleanup.ts"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Depois, `npx figala deploy`. No Deno Deploy, o runtime tem um conjunto fixo de flags; aqui o comando é seu, por isso conceda o que a aplicação precisa
(`--allow-read` para ficheiros, por exemplo) e nada mais.

## 2. Mover as variáveis

Copie os valores simples da secção **Environment Variables** da aplicação para um ficheiro `.env`. O Deno Deploy não volta a mostrar um segredo
depois de este ser criado: obtenha esses valores na sua origem ou crie novos. Deixe de fora `DATABASE_URL` e os valores `PG*`, que vêm da
base de dados do próprio projeto na Figala. Em seguida:

```bash
figala env push .env
```

Todos os valores são guardados como segredos; com um agente, é `set_env`. `Deno.env.get` lê-os como antes. O código que lê `DENO_DEPLOY`,
`DENO_DEPLOYMENT_ID` ou `DENO_TIMELINE` precisa de um valor definido por si. Elimine o ficheiro `.env` quando terminar.

## 3. Substituir o Deno KV

Ignore este passo se a aplicação não chamar `Deno.openKv`. As entradas vão para uma tabela Postgres, e um pequeno módulo dá ao código as
chamadas que este já utiliza: `get`, `set` com `expireIn`, `delete` e `list` por prefixo.

`migrate.ts`, o comando de pré-implementação (pre-deploy), cria a tabela:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
await sql`
  create table if not exists kv (
    key text collate "C" primary key,
    value jsonb not null,
    expires_at timestamptz
  )`;
await sql.end();
```

`kv.ts` substitui a linha `const kv = await Deno.openKv()`; importe `kv` a partir dele:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
type Key = (string | number | boolean)[];
const live = sql`(expires_at is null or expires_at > now())`;

export const kv = {
  async get<T>(key: Key) {
    const [row] = await sql`select value from kv where key = ${JSON.stringify(key)} and ${live}`;
    return { key, value: (row?.value ?? null) as T | null };
  },
  async set(key: Key, value: unknown, options?: { expireIn?: number }) {
    const expires = options?.expireIn ? new Date(Date.now() + options.expireIn) : null;
    await sql`
      insert into kv values (${JSON.stringify(key)}, ${sql.json(value as never)}, ${expires})
      on conflict (key) do update set value = excluded.value, expires_at = excluded.expires_at`;
  },
  async delete(key: Key) {
    await sql`delete from kv where key = ${JSON.stringify(key)}`;
  },
  async *list<T>({ prefix }: { prefix: Key }) {
    const start = JSON.stringify(prefix).slice(0, -1) + (prefix.length ? "," : "");
    for (const row of await sql`select key, value from kv where starts_with(key, ${start}) and ${live} order by key`) {
      yield { key: JSON.parse(row.key) as Key, value: row.value as T };
    }
  },
};
```

Ambos importam `postgres`, por isso adicione-o a `deno.json`: `"imports": { "postgres": "npm:postgres@^3" }`.

O que não abrange: uma transação `atomic()` passa a ser uma transação SQL (`sql.begin`), um contador passa a ser uma única instrução `update`, e
`watch` e as filas precisam de uma conceção própria. `list` ordena as chaves como texto, pelo que o número 10 aparece antes do 9.

As linhas expiradas ficam ocultas para o código, e a tarefa noturna do exemplo elimina-as. `cleanup.ts`:

```ts
import postgres from "postgres";

const sql = postgres(Deno.env.get("DATABASE_URL")!);
const { count } = await sql`delete from kv where expires_at < now()`;
console.log(`${count} expired entries deleted`);
await sql.end();
```

### Copiar as entradas

Implemente a aplicação uma vez, para que a tabela exista. Depois, execute este script no seu computador. `kv-to-postgres.ts`:

```ts
// Copies every entry of a Deno KV database into the kv table.
import postgres from "npm:postgres@3";

const kv = await Deno.openKv(Deno.env.get("KV_URL"));
const sql = postgres(Deno.env.get("DATABASE_URL")!);

// JSON has no bigint, no counter and no bytes: numbers become strings, bytes become base64.
const plain = (x: unknown) =>
  JSON.stringify(x, (_, v) =>
    typeof v === "bigint" ? v.toString()
    : v instanceof Deno.KvU64 ? v.value.toString()
    : v instanceof Uint8Array ? v.toBase64()
    : v);

let copied = 0;
for await (const { key, value } of kv.list({ prefix: [] })) {
  await sql`
    insert into kv (key, value) values (${plain(key)}, ${plain(value)}::text::jsonb)
    on conflict (key) do update set value = excluded.value`;
  copied++;
}
const [{ rows }] = await sql`select count(*)::int as rows from kv`;
console.log(`${copied} entries copied, ${rows} rows in Postgres`);
await sql.end();
kv.close();
```

```bash
export KV_URL="https://api.deno.com/v2/databases/<Database ID>/connect"
read -rs DENO_KV_ACCESS_TOKEN && export DENO_KV_ACCESS_TOKEN
figala run -- deno run -A --unstable-kv kv-to-postgres.ts
```

O token de acesso é criado nas definições da organização no Deno Deploy; `read` mantém-no fora do histórico da shell. `figala run`
fornece ao script o `DATABASE_URL` da aplicação através de um túnel; não é necessário abrir nada à Internet. O script mostra quantas entradas copiou, e pode executá-lo
novamente: uma entrada que já exista é substituída. O Deno KV não indica quando uma entrada expira, pelo que as entradas copiadas permanecem até que as defina de novo ou as elimine.

Executámos o script numa base de dados Deno KV local com 305 entradas (cadeias de caracteres, números, datas, contadores, bytes); o endereço acima é o que
o Deno documenta para as suas bases de dados alojadas.

## 4. Copiar a base de dados Postgres

Na página da base de dados no Deno Deploy, copie a cadeia de ligação (`DATABASE_URL`) da base de dados de produção. Depois, no seu computador:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` executa o `psql` do seu computador na base de dados da Figala através de um túnel; não é necessário abrir nada à
Internet. Depois, compare o número de linhas das tabelas mais importantes: `figala db query "select count(*) from users"`.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois dela não são transferidas. Copie uma vez para testar e novamente logo antes da mudança, para uma
base de dados nova.

## 5. Transformar Deno.cron num serviço cron

`Deno.cron()` precisa de um processo em execução. No plano gratuito, a aplicação fica suspensa quando ninguém a visita, pelo que um agendamento dentro da aplicação não seria acionado. Mova o
corpo do handler para um ficheiro próprio e atribua-lhe um serviço, como `cleanup` no exemplo. O agendamento é em UTC, com os mesmos cinco campos. `backoffSchedule` não tem
equivalente: uma execução falhada só é repetida na hora agendada seguinte, por isso, se for importante, repita a tentativa dentro do script. Uma execução pode demorar até uma hora.

O plano gratuito tem uma tarefa cron. Se houver mais tarefas, estas partilham um script ou precisam do plano Pro.

## 6. Verificar e, em seguida, mudar o domínio

A aplicação é executada primeiro em `<project>.figala.app`. Quando tudo funcionar nesse endereço:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego ser movido ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, substitua os
registos do Deno Deploy pelos que a Figala apresenta e elimine o registo `_acme-challenge` antigo. As ligações para um endereço `*.deno.net` precisam do novo endereço.

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **O próprio runtime do Deno.** A equipa do Deno prometeu um ano de versões mensais com correções de erros e atualizações de segurança a partir de outubro de 2026; depois
  disso, deixa de o desenvolver, e o runtime continua a ser open source. Se quiser deixá-lo mais tarde, uma aplicação Hono é executada em Node com `@hono/node-server`, no
  mesmo serviço.
- **Uma região**, Nuremberga, na Alemanha. Os dados são armazenados aí; o Deno KV mantém a sua cópia primária no Norte da Virgínia.
- **Um preço fixo por projeto.** O Pro custa 12 € por mês, sem IVA, para até 3 serviços em 1 GB de memória, com a base de dados incluída
  ([preços](https://figala.dev/pricing.md)).
- **O plano gratuito** executa um serviço web, uma tarefa cron e uma base de dados Postgres sem cartão, também para uso comercial; a aplicação fica suspensa após 15
  minutos sem pedidos.
- **O e-mail** faz parte da plataforma: [e-mail da aplicação](../email.md) por SMTP.

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Move esta aplicação do Deno Deploy para a Figala. Lê primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/deno-deploy.md. Escreve
> o figala.toml, substitui o Deno KV e o Deno.cron se a aplicação os utilizar, implementa (deploy) e avisa-me antes de copiares dados ou alterares o DNS.

<!-- /prompt -->

## Fontes

Lidas a 24 de dezembro de 2026:

- [O Deno junta-se à Cloudflare](https://deno.com/blog/cloudflare) (9 de outubro de 2026) e o aviso na [documentação do Deno Deploy](https://docs.deno.com/deploy/)
- [Builds e configuração da aplicação](https://docs.deno.com/deploy/reference/builds/)
- [Variáveis de ambiente e contextos](https://docs.deno.com/deploy/reference/env_vars_and_contexts/)
- [Deno KV](https://docs.deno.com/deploy/reference/deno_kv/), com as regiões e o acesso a partir do exterior
- [Bases de dados](https://docs.deno.com/deploy/reference/databases/)
- [Cron](https://docs.deno.com/deploy/reference/cron/)
- [Domínios](https://docs.deno.com/deploy/reference/domains/)
