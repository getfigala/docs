---
description: Implementar (deploy) uma pasta antes de ter uma conta Figala e assumir depois a aplicação com um link para reivindicar; os limites de uma implementação (deployment) antes de iniciar sessão.
nav: Implementar antes de iniciar sessão
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Implementar (deploy) antes de iniciar sessão

Pode implementar (deploy) uma pasta antes de ter uma conta. O build da aplicação é feito e esta fica em execução de imediato, mas só a pessoa que a reivindicar
a pode abrir. É assim que um agente lhe mostra primeiro uma aplicação online e só depois lhe pede que se registe.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

A ferramenta `deploy` do servidor MCP local devolve diretamente o link para reivindicar (`claim_url`).

## O que pode fazer antes de iniciar sessão

| Sim | Não |
|---|---|
| implementar a pasta, as vezes que quiser | um domínio próprio |
| definir variáveis | e-mail da aplicação |
| uma base de dados | um volume |
| ler os registos | tornar a aplicação pública |

Um `figala.toml` na pasta também se aplica aqui, dentro destes limites: as definições de um serviço, um Postgres e as
variáveis. O que tem de esperar até iniciar sessão (outros serviços, volumes, armazenamento de ficheiros, e-mail, domínios próprios) é omitido, e
`config.warnings` no resultado indica cada parte. A CLI faz isto a partir da versão 0.3.0; as versões anteriores ignoram o ficheiro antes de
iniciar sessão.

O endereço da aplicação funciona desde o início, mas todos, exceto quem a reivindica, veem uma página neutra até ela ser reivindicada.

## As regras

- **Uma hora.** Uma aplicação que ninguém reivindique é eliminada ao fim de uma hora.
- **Um link para reivindicar funciona durante 15 minutos.** Pedir um novo (`figala claim`) cancela o anterior, pelo que um agente
  o cria quando você estiver pronto para o abrir.
- **Quem aceitar o link fica com a aplicação.** Não o reencaminhe; um agente entrega-lho sem alterações e nunca o abre
  ele próprio.
- **Depois de reivindicada**, a aplicação é um projeto gratuito na sua organização pessoal, no endereço que escolher
  (`<name>.figala.app`); após uma breve verificação de conteúdo, qualquer pessoa a pode abrir. Não é necessário cartão. O acesso temporário
  do agente termina: para continuar, este inicia sessão (`figala login`).
- **Um limite diário** aplica-se por endereço de rede, e a plataforma pode recusar implementações antes de iniciar sessão quando está
  sobrecarregada (`sandbox.daily_limit`, `sandbox.no_capacity`). As implementações com sessão iniciada não têm esse limite.

## Para um agente

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

A API subjacente: `POST https://api.figala.dev/v1/sandbox/deployments` sem autenticação devolve a implementação
e um `agent_token` temporário; `PUT /v1/projects/{project_id}/config` com esse token aplica o texto de um
`figala.toml`; `POST /v1/sandbox/deployments/{id}/claim` devolve `claim_url`, `user_code`, `expires_in`
e `interval`. Consulte `GET /v1/sandbox/deployments/{id}` a cada `interval` segundos até `status` ser `claimed`. O guia completo
de início de sessão para agentes: `https://figala.dev/auth.md`.
