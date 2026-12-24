---
description: Implementar (deploy) uma aplicação Laravel com PostgreSQL em servidores na UE: o figala.toml testado com FrankenPHP, uma chave da aplicação gerada, migrações antes de cada versão, HTTPS atrás do proxy, filas, ficheiros, e-mail, limites e o que fazer quando falha.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Implementar (deploy) Laravel na Figala

A Figala executa a sua aplicação Laravel com FrankenPHP em servidores na UE, com uma base de dados PostgreSQL gerida, domínios próprios e
e-mail. Este guia foi verificado com uma nova aplicação Laravel 13 em PHP 8.3 e Node 24 em 2026-12-24.

O plano gratuito executa uma aplicação com o seu próprio PostgreSQL sem cartão; a aplicação adormece após 15 minutos sem pedidos e acorda com
o pedido seguinte. O Pro custa €12 por mês por projeto, sem IVA: sem adormecimento, um domínio próprio, restauro para qualquer segundo dos últimos 14 dias
([preços](https://figala.dev/pricing.md)).

## Implementar (deploy)

- **A partir da sua pasta:** `npx figala deploy`. A CLI empacota a pasta sem `.env*`, `.git` e os pacotes instalados, faz o build e
  aguarda até a aplicação estar online. Sem uma conta, implementa na mesma e mostra um link para reivindicar a aplicação.
- **A partir do GitHub:** ligue o repositório (`figala git connect owner/name`, ou `connect_git`); cada push para o branch
  desencadeia uma implementação (deployment) e, com o plano Pro, cada pull request recebe uma pré-visualização com o seu próprio endereço.
- **Com o seu agente de IA:** peça-lhe que coloque a aplicação online na Figala e indique-lhe `https://figala.dev/agents.md`.
- **A partir do modelo:** `figala templates deploy laravel --repo my-app`.

A Figala faz o build com o Railpack: um `composer.json` com um ficheiro `artisan` identifica-a como aplicação Laravel. O build executa `composer install` e, quando
existe um `package.json`, `npm install` e `npm run build` para o Vite. A raiz web é `public`. A versão do PHP vem do `composer.json`:
`^8.3` dá PHP 8.3, `^8.4` dá 8.4.

## Configuração

Este `figala.toml` na raiz do repositório é o que executámos:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
# A new database may still restart in its first minutes: the migration retries twice.
predeploy = "php artisan migrate --force || { sleep 20; php artisan migrate --force; } || { sleep 40; php artisan migrate --force; }"
health = "/up"

[services.web.env]
APP_ENV = "production"
APP_DEBUG = "false"
APP_SECRET = { generate = "secret" }
APP_URL = "${{web.PUBLIC_URL}}"
LOG_CHANNEL = "stderr"
DB_CONNECTION = "pgsql"
DB_URL = "${{db.DATABASE_URL}}"
RAILPACK_SKIP_MIGRATIONS = "true"

[databases.db]
engine = "postgres"
```

É acompanhado por três pequenas alterações na aplicação:

1. **A extensão do PostgreSQL**, na parte `require` do `composer.json`: `"ext-pdo_pgsql": "*"`. O Railpack instala as extensões do PHP que o
   `composer.json` indica.
2. **A chave da aplicação** a partir do segredo gerado, em `config/app.php`. É criada na primeira implementação e mantém-se igual depois disso. Se
   já tiver uma `APP_KEY`, defina-a antes com `figala env set APP_KEY=...`, e é essa que prevalece:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS atrás do proxy**, em `bootstrap/app.php`; sem isto, o Laravel escreve links `http://`:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Só o proxy da Figala e os serviços do próprio projeto conseguem aceder à aplicação, pelo que confiar neles é seguro neste caso.

O que fazem as linhas do `figala.toml`:

- `predeploy` é executado uma vez por implementação com a nova imagem, antes de o tráfego mudar; se uma migração falhar, a versão antiga continua
  a servir.
- `RAILPACK_SKIP_MIGRATIONS` desativa a segunda migração que o script de arranque do Railpack executaria em cada arranque. O script continua a criar a ligação
  do disco público, a limpar a cache e a guardar em cache a configuração, as rotas e as vistas com as variáveis da aplicação em execução.
- `APP_URL` é o endereço `figala.app` da aplicação. Depois de ligar o seu domínio próprio, defina-a com esse domínio: `APP_URL = "https://www.example.com"`.
- `/up` é a rota de verificação de estado do próprio Laravel.

A verificação de estado (`health`) tem de responder com 2xx quando a aplicação está pronta; até lá, nenhum tráfego é mudado para a nova versão.

## Laravel na Figala

- **As sessões, a cache e a fila** usam a base de dados numa nova aplicação Laravel, pelo que funcionam sem mais nada.
- **Comandos Artisan:** `figala run -- php artisan tinker` é executado na sua máquina com as variáveis do serviço e acede à base de dados através de
  um túnel.
- **O worker da fila** (a partir do plano Pro) é um segundo serviço no mesmo `figala.toml`, com `type = "worker"`, os mesmos valores de `[env]` e
  `start = "php artisan queue:work --max-time=3600"`.
- **O agendador** é um serviço cron: `type = "cron"`, `schedule = "*/5 * * * *"` e `command = "php artisan schedule:run"`. Os agendamentos estão em UTC.
- **Os ficheiros carregados** não permanecem no disco da aplicação após uma implementação: use o [armazenamento de ficheiros](../storage.md) com o disco `s3` do Laravel
  (`league/flysystem-aws-s3-v3`), ou um volume.
- **E-mail:** ative o [e-mail da aplicação](../email.md) e defina `MAIL_MAILER = "smtp"` e `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Variáveis de ambiente

- Defina-as com `figala env set KEY=value` ou `set_env` (MCP); as referências do tipo `${{db.DATABASE_URL}}` apontam para os
  recursos do projeto. Mais informações: [Variáveis e segredos](../variables.md).
- Uma nova variável é um segredo (mascarado, nunca mais é mostrado), a menos que o seu nome tenha um prefixo público. As variáveis `VITE_` são públicas e são fornecidas
  ao build.

## Quanto tempo demora

A nossa aplicação de teste passou de `figala deploy` a um endereço online em 7 minutos e 39 segundos em 2026-12-24, como primeiro build de um projeto novo: o PHP com
as suas extensões, o Node, os pacotes do Composer e do npm e o build do Vite partem todos de um armazenamento de build vazio. A mesma aplicação,
implementada novamente sem alterações, demorou 1 minuto.

## Quando falha

- `figala deploy --json` devolve a causa e uma correção; um agente chama `explain_failure`.
- As causas mais comuns: `could not find driver` significa que falta `ext-pdo_pgsql` no `composer.json`; `No application encryption key`
  significa que nem `APP_KEY` nem `APP_SECRET` está definida; um `composer.lock` criado com uma versão do PHP mais recente do que a indicada no `composer.json` impede
  o `composer install`.
- Registos: `figala logs --since 1h` (a aplicação) e `figala logs --build` (o último build).
- Os números que todas as aplicações têm de respeitar (tamanho do pedido, memória do build, a sandbox): [Limites](../limits.md).
