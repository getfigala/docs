---
description: Implementar (deploy) um serviço web em Go com PostgreSQL em servidores na UE: sem necessidade de Dockerfile, o figala.toml testado, migrações com o mesmo binário, limites e o que fazer quando falha.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Implementar (deploy) uma aplicação Go na Figala

A Figala compila o seu módulo Go num único binário estático e executa-o em servidores na UE, com uma base de dados PostgreSQL gerida,
domínios próprios e e-mail. Este guia foi verificado com Go 1.27, `net/http` e pgx 5.13 em 2026-12-24. As aplicações Gin, Echo, Chi e
Fiber arrancam da mesma forma.

O plano gratuito executa uma aplicação com o seu próprio PostgreSQL sem cartão; a aplicação é suspensa após 15 minutos sem pedidos e é reativada
com o pedido seguinte. O Pro custa 12 € por mês por projeto, sem IVA: sem suspensão, um domínio próprio, restauro para qualquer segundo dos últimos 14 dias
([preços](https://figala.dev/pricing.md)).

## Implementar (deploy)

- **A partir da sua pasta:** `npx figala deploy`. A CLI empacota a pasta sem `.env*`, `.git` e os pacotes instalados, faz o build e
  aguarda até a aplicação estar online. Sem conta, implementa na mesma e apresenta um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name` ou `connect_git`); cada push para o branch
  desencadeia uma implementação (deployment) e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe para pôr a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy go --repo my-app`.

A Figala faz o build com o Railpack: um `go.mod` na raiz identifica-a como aplicação Go e a respetiva linha `go` determina a versão. O binário
chama-se `out` e fica no diretório de trabalho. Com vários comandos em `cmd/`, indique qual deve ser compilado:
`figala env set RAILPACK_GO_BIN=server --build`.

## Configuração

Este `figala.toml` na raiz do repositório é o que executámos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "./out"
predeploy = "./out migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` é executado uma vez por implementação (deployment) com a nova imagem, antes da mudança do tráfego; se falhar, a versão antiga continua
  a servir. A toolchain do Go não está na imagem final, pelo que a migração é um modo do seu próprio binário e não `go run`.

A verificação de estado (`health`) tem de responder 2xx quando a aplicação estiver pronta; até lá, nenhum tráfego é encaminhado para a nova versão.
## Go na Figala

- **A porta e a base de dados** vêm do ambiente:

  ```go
  package main

  import (
  	"context"
  	"log"
  	"net/http"
  	"os"

  	"github.com/jackc/pgx/v5/pgxpool"
  )

  func main() {
  	ctx := context.Background()
  	pool, err := pgxpool.New(ctx, os.Getenv("DATABASE_URL"))
  	if err != nil {
  		log.Fatal(err)
  	}
  	if len(os.Args) > 1 && os.Args[1] == "migrate" {
  		if _, err := pool.Exec(ctx, "create table if not exists visits (id serial primary key)"); err != nil {
  			log.Fatal(err)
  		}
  		return
  	}
  	http.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
  		if err := pool.Ping(r.Context()); err != nil {
  			http.Error(w, "database error", http.StatusServiceUnavailable)
  		}
  	})
  	log.Fatal(http.ListenAndServe(":"+os.Getenv("PORT"), nil))
  }
  ```

- **As ferramentas de migração**, como goose ou golang-migrate, funcionam como biblioteca nesse modo, com os ficheiros SQL incorporados
  (`//go:embed`).
- **Os ficheiros junto ao binário** (modelos, ficheiros estáticos) são lidos a partir do diretório de trabalho; `embed` evita a questão.
- **Trabalho em segundo plano:** um segundo serviço com `start = "./out worker"` no mesmo `figala.toml` (a partir do plano Pro) ou um serviço
  `cron`.
- **WebSockets e server-sent events** funcionam; envie um heartbeat pelo menos a cada 30 segundos.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto. Mais informações: [Variáveis e segredos](../variables.md).
- Uma nova variável é um segredo (mascarado, nunca mais apresentado), a menos que o seu nome tenha um prefixo público.

## Quanto tempo demora

A nossa aplicação de teste passou de `figala deploy` a um endereço online em 4 minutos e 9 segundos em 2026-12-24, no primeiro build Go do projeto.
Os builds posteriores reutilizam os pacotes instalados.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: a aplicação escuta numa porta fixa em vez de `PORT`, o `go.sum` não foi incluído num commit ou o pacote main não está na raiz
  nem em `cmd/`.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
- Os números que todas as aplicações têm de respeitar (tamanho do pedido, memória de build, a sandbox): [Limites](../limits.md).
