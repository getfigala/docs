---
description: O Figala Sites é WordPress que o seu agente de IA cria e gere: criar um site, a ferramenta WordPress, plugins, a cache no edge, e-mail, cópias de segurança e anulação de alterações, e os limites.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

O Figala Sites é WordPress que o seu agente de IA cria e gere por si. Descreve o site que pretende; o agente instala o
WordPress, escolhe um tema, cria as páginas e o menu, adiciona os plugins e mantém-no em funcionamento, através do servidor
MCP da Figala. Antes de cada alteração, faz uma cópia de segurança, e basta um pedido para anular a alteração.

É a sua própria instalação de WordPress, no plano Pro ou num pool Studio ou Agency. A atualização do WordPress, dos temas e
dos plugins é da sua responsabilidade; as versões menores do WordPress e as atualizações de plugins e temas são instaladas automaticamente.

## Criar um site

Peça ao seu agente:

<!-- prompt -->

> Crie um site WordPress na Figala para uma pequena padaria em Viena: uma página inicial, uma página de menu com preços,
> o horário de funcionamento e um formulário de contacto.

<!-- /prompt -->

Ou crie-o por si:

```bash
figala templates deploy wordpress
```

O que obtém, em cerca de 85 segundos:

- **WordPress** a partir da imagem oficial, com os ficheiros carregados, os temas e os plugins num volume;
- **MariaDB**, com uma cópia de segurança diária;
- **um cron real**: as tarefas agendadas do WordPress são executadas a cada 5 minutos, mesmo sem visitantes;
- **e-mail** através do [e-mail da aplicação](email.md): as redefinições de palavra-passe e as mensagens dos formulários são enviadas a partir do seu domínio;
- **a cache no edge** para visitantes que não iniciaram sessão (abaixo);
- **privado até estar configurado**: até o instalador ser executado, só os membros da sua organização podem abrir o endereço.
  Depois, torne-o público com `figala protection off` (ou peça ao agente).

## A ferramenta WordPress

O agente trabalha com o WP-CLI, a linha de comandos oficial do WordPress, através de uma ferramenta MCP, `wordpress`, ou da CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Cada chamada é executada numa tarefa pontual com os ficheiros e a base de dados do próprio site, como o utilizador do servidor web. Todos os comandos
do WP-CLI funcionam, incluindo os comandos próprios dos plugins, exceto os que poderiam executar código arbitrário ou ler segredos: `eval`, `eval-file`,
`shell`, `db`, `config`, `cli`, `package`, `server`, e `--exec`, `--require`. Os hashes de palavras-passe e os tokens de sessão
não são mostrados.

Os **plugins** do wordpress.org são primeiro verificados no diretório de plugins: um plugin encerrado ou desconhecido não é
instalado, e um plugin sem atualizações há dois anos gera um aviso. Um plugin a partir de um URL ou de um ZIP requer a sua
confirmação (`--yes` na CLI).

## Cópias de segurança e anulação

Antes de cada comando que altera o site, a ferramenta faz uma cópia de segurança (as tabelas da base de dados, os plugins e os temas; são
mantidas as dez mais recentes). Se algo correu mal:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

Um restauro faz primeiro uma cópia de segurança do estado atual, pelo que também pode ser anulado. O agente pergunta-lhe antes de restaurar. Os ficheiros carregados
estão no volume e não fazem parte destas cópias de segurança; o volume tem a sua própria cópia de segurança de hora a hora.

## A cache no edge

As páginas para visitantes que não iniciaram sessão são guardadas em cache no edge da Cloudflare, perto do visitante:

| Medido em 2026-11-19 | Do edge | Do servidor |
|---|---|---|
| Página inicial | 72-112 ms | 252 ms |
| Um artigo | 23-25 ms | 126-135 ms |

Para utilizadores com sessão iniciada, a administração, o carrinho e a finalização da compra, as páginas vêm sempre do servidor. Quando um artigo, uma página ou um menu é
guardado, as páginas do site são eliminadas do edge; a nova versão apareceu no prazo de 4 segundos. No seu domínio próprio, a
cache funciona da mesma forma. As tentativas repetidas em `wp-login.php` e `xmlrpc.php` são abrandadas no edge.

## Predefinições de segurança

- O XML-RPC está desligado e o editor de ficheiros na administração está desativado.
- O WP-CLI, as cópias de segurança e o plugin da Figala ficam em `wp-content/figala`, que o servidor web não disponibiliza.
- As atualizações de plugins e temas são instaladas automaticamente.

## Limites

- Uma página que não está em cache (utilizadores com sessão iniciada, o carrinho de uma loja) vem do próprio WordPress, com 512 MB de memória e 10
  workers do servidor web: 126-257 ms para um site pequeno, mais com plugins pesados. Uma cache de objetos tornou um site pequeno mais lento na nossa medição (147 → 194 ms), por isso
  não está configurada.
- Um pedido pode demorar no máximo 125 segundos e um carregamento pode ter no máximo 100 MB.
- Ainda não é possível experimentar primeiro uma alteração grande numa cópia do site; a cópia de segurança feita antes de cada alteração serve de rede
  de segurança.
