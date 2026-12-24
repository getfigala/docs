---
description: O que a CLI da Figala e os servidores MCP enviam e o que não enviam. Sem telemetria, sem identificador de instalação, sem relatórios de falhas; os cabeçalhos exatos, o que sai da sua pasta numa implementação (deployment) e durante quanto tempo é conservado.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# O que a CLI envia

A CLI da Figala não tem telemetria. Não envia eventos de utilização, nem identificador de instalação, nem relatórios de falhas, e não verifica se há atualizações. Não há
nada para desativar.

Liga-se a `api.figala.dev` apenas quando um comando precisa da plataforma: `figala help` e `figala --version` não abrem nenhuma ligação
(medido com a versão 0.3.0 em 2026-12-24). Liga-se a outros destinos em dois casos: uma implementação (deployment) a partir de uma pasta carrega o pacote para o
endereço indicado pela API, e `figala db connect`, `figala db shell` e `figala run` abrem um túnel para a sua base de dados.

## Com cada pedido

- Um cabeçalho `User-Agent`: a versão da CLI, o sistema operativo e a versão do Node.js, por exemplo `figala-cli/0.3.0 (linux; node 24.22.2)`.
- O seu token, se tiver sessão iniciada, e a organização em que trabalha.

O registo de ligações (endereço IP, caminho, hora) é conservado durante 30 dias, para fins de segurança e resolução de problemas.

## Com uma implementação (deployment) a partir de uma pasta

- Os ficheiros da pasta, exceto os que `.gitignore` e `.figalaignore` excluem. `.git`, `node_modules`, `.figala` e todos os ficheiros `.env*`
  ficam sempre no seu computador.
- Sem conta ([implementar (deploy) antes de iniciar sessão](claim.md)), também a versão da CLI e o nome do agente que a executa, se o agente o
  indicar numa variável de ambiente (`claude-code`, `codex`, `cursor`); caso contrário, `figala-cli`. Juntamente com o seu endereço IP, estes dados servem para aplicar o
  limite diário e são eliminados após 30 dias.

## Os servidores MCP

- **Local** (`figala mcp`): é a própria CLI, pelo que tudo o que foi dito acima se aplica. Não envia a sua conversa nem os seus prompts; uma chamada de ferramenta
  envia apenas os seus próprios parâmetros.
- **Alojado** (`mcp.figala.dev`): recebe as chamadas de ferramentas que o seu agente faz, com os respetivos parâmetros, e o nome do cliente que
  autorizou. Não consegue ver o seu computador nem a conversa.

As alterações feitas por uma pessoa ou por um agente ficam no registo de auditoria da sua organização durante um ano: que pessoa ou token, o quê, quando e a partir de que
endereço IP.

## No seu computador

- `.figala/` no projeto: a que projeto pertence a pasta. Antes de iniciar sessão, também o token da aplicação temporária.
- O token de início de sessão no porta-chaves do sistema; sem porta-chaves, num ficheiro que só você pode ler.

O código-fonte da CLI e do servidor MCP local é público: [github.com/getfigala/cli](https://github.com/getfigala/cli). A lista completa
dos dados que tratamos está no [aviso de privacidade](https://figala.dev/legal/privacy).
