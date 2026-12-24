---
description: Mover uma aplicação Next.js ou outra da Vercel para a Figala: o que muda no código, as variáveis de ambiente, a base de dados Postgres, as tarefas cron, o domínio e o que é diferente num servidor de execução contínua.
nav: Da Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Migrar da Vercel

Na Vercel, as suas rotas correm como funções; na Figala, a aplicação é um único servidor Node de execução contínua. A maioria das aplicações Next.js muda sem alterações ao código. O que
exige trabalho é o que foi construído sobre os serviços próprios da Vercel.

A aplicação antiga continua a servir os seus utilizadores até ao último passo, pelo que pode parar em qualquer altura. Esta página é escrita pela Figala; o que
diz sobre a Vercel foi lido na documentação da própria Vercel em 24 de dezembro de 2026 ([fontes](#sources)).

## 1. Verificar o código

Inicie um [relatório de compatibilidade](../migrate.md#the-compatibility-report): este lê o repositório e lista cada um destes pontos com os ficheiros.

| Na Vercel | Na Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | o servidor da própria framework; consulte os [guias das frameworks](../frameworks/README.md) |
| `export const runtime = "edge"` | elimine a linha: a rota corre em Node |
| funções `api/` sem uma framework | rotas de um pequeno servidor (Express, Hono) |
| `crons` em `vercel.json` | um serviço com `type = "cron"`, `schedule` (UTC em ambos) e um `command`; a Vercel chama um caminho, a Figala executa um comando |
| `redirects`, `rewrites`, `headers` em `vercel.json` | os da própria framework (`next.config`) |
| `maxDuration` | não é necessário: o primeiro byte tem de chegar no prazo de 125 segundos, uma tarefa pode correr durante uma hora |
| `@vercel/postgres` | o pacote `pg` com `DATABASE_URL` |
| `@vercel/kv` | Valkey com `REDIS_URL` |
| `@vercel/blob` | [armazenamento de ficheiros](../storage.md) com qualquer cliente S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | remova-os ou implemente (deploy) o modelo Umami |
| `VERCEL_URL`, `VERCEL_ENV` | uma variável sua |
| implementações (deployments) de pré-visualização | [pré-visualizações](../previews.md) por pull request, a partir do plano Pro |

`figala.toml` para uma aplicação Next.js com uma tarefa diária:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Em seguida, `npx figala deploy`. O [guia de Next.js](../frameworks/nextjs.md) contém os detalhes: imagens, cache, saída standalone.

## 2. Mover as variáveis

```bash
vercel env pull .env --environment=production
```

A Vercel não devolve o valor de um **segredo**: nesse lugar, o ficheiro tem um marcador de posição. Obtenha esses valores na respetiva origem (Stripe, o seu
fornecedor de e-mail) ou crie novos, o que é uma boa altura para fazer a sua rotação. Remova também `DATABASE_URL` ou `POSTGRES_URL` se a base de dados mudar. Em seguida:

```bash
figala env push .env
```

Cada valor é guardado como segredo; com um agente, é `set_env`. Os valores `NEXT_PUBLIC_*` são incorporados no código do navegador: precisam de um build, e `figala deploy` faz um. Elimine o ficheiro `.env` quando terminar.

## 3. Copiar a base de dados Postgres

A Vercel não tem um Postgres próprio desde dezembro de 2024: a sua base de dados está na Neon, na Supabase ou noutro fornecedor do Marketplace. Pode deixá-la
lá e mover apenas a variável. Se a quiser junto da aplicação, utilize o endereço **direto** do fornecedor, não o endereço com pooling:

A Figala copia a base de dados por si e compara o número de linhas de cada tabela em ambos os lados. No painel, é a página
**Migração**; com a API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` é o do relatório de compatibilidade ([como iniciar um](../migrate.md#the-compatibility-report)). A cadeia de ligação é
guardada de forma encriptada e eliminada quando a cópia termina.

A cópia é um instantâneo: as linhas escritas na base de dados antiga depois dela não são transferidas. Coloque a aplicação antiga em modo só de leitura ou de manutenção
para a cópia final, ou copie uma vez para testar e outra vez imediatamente antes da mudança, para uma base de dados nova. Se a base de dados antiga utilizar extensões
(`pgvector`, `postgis`), liste-as primeiro em `figala.toml` ([Bases de dados](../databases.md#postgres-only)).

## 4. Verificar e, depois, mudar o domínio

A aplicação corre primeiro em `<project>.figala.app`. Quando tudo funcionar aí:

```bash
figala domains add www.example.com --migration
```

`--migration` prepara o certificado antes de o tráfego mudar ([mover um domínio online](../domains.md#moving-a-live-domain-without-downtime)). No seu fornecedor de DNS, substitua o `CNAME` da Vercel, ou o respetivo registo `A` no caso de um domínio raiz (apex), pelo que a Figala apresentar. Se os servidores de nomes do domínio forem os
da Vercel, mova primeiro a zona para um fornecedor de DNS: a Figala não gere zonas DNS.

Mantenha a aplicação antiga durante alguns dias. Para voltar atrás, aponte novamente o registo para o endereço antigo.

## O que é diferente

- **Um servidor, não funções.** A memória mantém-se entre pedidos, os WebSockets funcionam e não há arranque a frio num plano pago. Um processo com
  fugas de memória também se nota: ao atingir o limite, reinicia.
- **Sem rede edge para o seu código.** Os pedidos chegam através do edge da Cloudflare; o código corre num único local, Nuremberga, na Alemanha.
- **Um preço fixo por projeto, não por utilizador.** O Pro custa 12 € por mês sem IVA, com a base de dados incluída.
  [Figala vs. Vercel](https://figala.dev/compare/vercel) calcula três cargas de trabalho linha a linha, também nos casos em que a Vercel é mais barata.
- **O plano gratuito permite a utilização comercial.** O plano Hobby da Vercel destina-se a utilização pessoal e não comercial.

## Dois meses de crédito

Com a sua última fatura da Vercel, recebe dois meses de mensalidades da Figala como crédito, uma vez por organização: [como
enviá-la](../migrate.md#migration-credit).

## Com um agente de IA

Cole isto no Claude Code, Codex, Cursor ou noutro agente, no repositório da aplicação:

<!-- prompt -->

> Mova esta aplicação da Vercel para a Figala. Leia primeiro https://figala.dev/agents.md e https://figala.dev/docs/migrate/vercel.md. Escreva o
> figala.toml, faça a implementação (deploy) e avise-me antes de copiar a base de dados ou alterar o DNS.

<!-- /prompt -->

## Fontes

Lidas em 24 de dezembro de 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Variáveis de ambiente sensíveis](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres na Vercel](https://vercel.com/docs/postgres)
- [Tarefas cron](https://vercel.com/docs/cron-jobs)
- [Duração das funções](https://vercel.com/docs/functions/configuring-functions/duration)
- [Variáveis de ambiente do sistema](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Adicionar um domínio](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Termos de Serviço: o plano Hobby](https://vercel.com/legal/terms)
