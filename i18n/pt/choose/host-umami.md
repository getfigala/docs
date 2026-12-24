---
description: Executar o seu próprio Umami, para estatísticas web, em servidores na UE: o que precisa, quanto custa em comparação com o Umami Cloud e o PikaPods, a configuração que o implementa na Figala e o que o plano gratuito faz com ele.
nav: Alojar o Umami
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Alojar o Umami num servidor europeu

**Resposta curta.** O Umami é uma ferramenta de estatísticas web sem cookies, sob a licença MIT. A sua própria cópia precisa de um contentor com cerca de
512 MB de memória e de uma base de dados PostgreSQL. Na Figala, o modelo inicia ambos em servidores na Alemanha em cerca de dois minutos. O
plano gratuito é suficiente para experimentar e para um site com poucos visitantes; para um site de que depende, escolha o Pro, 12 € por mês, em que o Umami
nunca adormece e tem o seu próprio domínio. O Umami Cloud é a escolha certa se não quiser atualizar o Umami por si, e o PikaPods é
mais barato se tratar das cópias de segurança.

Esta página foi escrita pela Figala. Os factos sobre o Umami provêm da sua documentação e do seu código-fonte, e os preços das
páginas dos próprios fornecedores, consultadas em 24 de dezembro de 2026 e listadas em [Fontes](sources.md#host-umami).

## O que o Umami precisa

| Necessidade | Porquê |
|---|---|
| Um contentor com cerca de 512 MB de memória | o script de rastreio, o endereço de recolha e o painel são um único programa |
| PostgreSQL 12.14 ou posterior | o Umami 3 suporta apenas PostgreSQL |
| Um `APP_SECRET` fixo | assina os inícios de sessão, e os números de sessão anónimos são criados com ele; o Umami não arranca sem ele |
| `TWO_FACTOR_ENCRYPTION_KEY` | apenas para iniciar sessão com um segundo fator |
| Um endereço HTTPS público | todas as páginas do seu site carregam o script a partir dele e enviam-lhe as visitas |

Não precisa de volume nem de serviço de e-mail.

## Quanto custa

Por mês, sem IVA, para um Umami e a respetiva base de dados:

| Onde | Preço | O que convém saber |
|---|---|---|
| **Figala** Free | 0 € | adormece sem visitantes ([o que isso significa](#what-the-free-plan-does-with-it)); base de dados de 500 MB, uma cópia de segurança diária conservada durante 3 dias |
| **Figala** Pro | 12 € | nunca adormece, o seu próprio domínio; o Postgres pode recuar a qualquer segundo dos últimos 14 dias |
| **Umami Cloud** Hobby | $0 | 1 site, 100,000 eventos por mês, dados conservados durante 6 meses |
| **Umami Cloud** Pro | $20 | 20 sites, 1 milhão de eventos por mês, dados conservados durante 2 anos |
| **PikaPods** | a partir de $2.75 | atualizações incluídas; as cópias de segurança noturnas vão para um armazenamento S3 fornecido por si |
| **Sliplane** servidor Starter | 9 € | o seu próprio contentor Postgres no mesmo servidor, sem cópias de segurança geridas |

O Umami Cloud e o PikaPods oferecem ambos uma região na UE e outra nos EUA. Um Umami próprio não tem limite para o número de sites nem para o tempo
durante o qual conserva os dados; o limite é o tamanho da base de dados.

## Implementá-lo (deploy) na Figala

O modelo está em [figala.dev/templates/umami](https://figala.dev/templates/umami). Com a CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Ou diga ao seu agente:

<!-- prompt -->

> Implementa o modelo Umami na Figala com uma base de dados Postgres e dá-me o endereço.

<!-- /prompt -->

É isto que o modelo contém, caso prefira mantê-lo no seu próprio repositório:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

Os dois segredos são gerados uma única vez e mantêm-se iguais em todas as implementações (deployments). Quando medimos o modelo, o Umami ficou online ao fim de
98 segundos, com as tabelas criadas.

Depois:

1. Abra o endereço. **Até o abrir a toda a gente, só a sua organização na Figala o pode ver:** um Umami novo tem os
   conhecidos dados de acesso `admin` / `umami` e pede uma nova palavra-passe no primeiro início de sessão.
2. Torne o endereço público na página do projeto ou com `figala protection off`. Só depois disso é que os visitantes do seu site podem carregar o
   script.
3. No Umami, adicione o seu site e copie o respetivo código de rastreio para o `<head>` das suas páginas:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

O `defer` é importante: a sua página nunca espera pelas estatísticas.

## O que o plano gratuito faz com ele

No plano gratuito, uma aplicação adormece após 15 minutos sem visitantes, e a sua base de dados também. Para as estatísticas, isto significa:

- **A primeira visita após um período sem atividade acorda o Umami.** O pedido do script espera até o Umami responder, no máximo 60 segundos.
  A sua página não espera por ele, mas um visitante que saia antes disso não é contado.
- **Os motores de busca e os bots não o acordam.** O Umami também não os conta.
- **Um site que tem sempre visitantes mantém o Umami acordado.** Todas as aplicações gratuitas de uma conta partilham 750 horas ativas por mês, um pouco
  mais do que uma aplicação precisa para um mês inteiro.
- **Após 7 dias sem qualquer visitante, o projeto é colocado em pausa.** Pode iniciá-lo novamente no painel; os dados mantêm-se.
- 10 GB de tráfego por mês.

Se a falta de uma visita for um problema, use o Pro.

## Privacidade

O Umami não define cookies no navegador. Na Figala, é executado em Nuremberga, na Alemanha, e as cópias de segurança diárias ficam em armazenamento de ficheiros na UE.
Todos os pedidos passam pela rede da Cloudflare, uma empresa americana, tal como acontece com todas as aplicações na Figala;
a página [Confiança](https://figala.dev/trust) lista as empresas envolvidas. A própria documentação do Umami diz que o cumprimento do
RGPD depende da forma como o configura e utiliza, e que a necessidade de um aviso de cookies depende do resto do seu site.

O Umami lê o endereço e o país do visitante nos cabeçalhos que a Cloudflare acrescenta, pelo que não é necessário configurar nada para as
estatísticas por país.

## Mover um Umami existente

A partir de um servidor seu, se este executar o Umami 2 ou 3 em PostgreSQL:

1. Defina o segredo antigo no novo Umami, `figala env set APP_SECRET`, para que as sessões iniciadas continuem válidas e
   os visitantes já vistos não sejam contados como novos. Se o antigo nunca teve um `APP_SECRET`, o valor é o `DATABASE_URL` antigo.
2. Copie a base de dados. `--clean --if-exists` substitui as tabelas vazias que o novo Umami criou:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Reinicie o Umami com `figala restart`. No arranque, ele atualiza as tabelas de uma versão mais antiga.
4. Altere o endereço do script no seu site. Com o seu próprio domínio no Pro, pode manter o endereço antigo e mudar apenas o
   registo DNS.

O Umami 1 e o MySQL precisam de um passo prévio; a documentação do Umami descreve ambos os casos. A partir do Umami Cloud, pode descarregar cada site
em ficheiros CSV, mas a documentação do Umami descreve uma importação apenas para o Umami Cloud, pelo que, no seu próprio Umami, a contagem recomeça do início.

## Quando a Figala não é o lugar certo

- **Quer que outra pessoa atualize o Umami.** O Umami Cloud e o PikaPods fazem-no por si. Na Figala, é você que altera a versão.
- **Procura o preço mais baixo e tem o seu próprio armazenamento para cópias de segurança.** O PikaPods é mais barato.
- **Nenhuma empresa americana pode estar envolvida.** Na Figala, o tráfego passa pela Cloudflare.

## Perguntas

### Porque é que alguns visitantes não aparecem?

Os bloqueadores de anúncios bloqueiam `script.js` e `/api/send` em muitos endereços. O Umami pode usar outros nomes: defina `TRACKER_SCRIPT_NAME` e
`COLLECT_API_ENDPOINT`, implemente e altere o código de rastreio. Um endereço no seu próprio domínio também ajuda.

### Como atualizo o Umami?

Altere a versão em `image` e implemente. O Umami atualiza as suas tabelas no arranque. Leia primeiro as notas da nova versão; se
algo correr mal, restaure a base de dados para o minuto anterior à atualização e volte à versão anterior.

### Um assistente de IA pode ler as minhas estatísticas?

O Umami tem um servidor MCP oficial, apenas de leitura, para clientes como Claude, ChatGPT e Cursor.

### A base de dados cresce sem fim?

Sim, o Umami conserva tudo até que o elimine. `figala db shell` abre a base de dados, caso queira eliminar eventos antigos.
