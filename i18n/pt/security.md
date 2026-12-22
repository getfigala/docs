---
description: Como comunicar uma vulnerabilidade de segurança na Figala, na CLI ou no servidor MCP, o que fazemos com a comunicação, que versões da CLI recebem correções e onde está o SBOM.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Segurança

Se encontrou uma vulnerabilidade na Figala, informe-nos primeiro e dê-nos tempo para a corrigir. Esta página explica como
fazê-lo e o que pode esperar de nós.

## Comunicar uma vulnerabilidade

Escreva para **support@figala.dev** com "Security" no assunto. Inclua:

- o que é afetado (figala.dev, o painel, a API, um endereço em `figala.app`, a CLI, o servidor MCP, o plugin para
  agentes) e a versão, se se tratar da CLI;
- os passos para a reproduzir e o que um atacante ganha com ela;
- se já informou mais alguém e quando tenciona publicar.

Por favor, não coloque os detalhes numa issue pública do GitHub.

| Nós | Prazo |
|---|---|
| confirmamos que a comunicação chegou | 2 dias úteis |
| dizemos-lhe se conseguimos reproduzi-la e qual consideramos ser a sua gravidade | 10 dias úteis |
| corrigimos um problema de gravidade crítica ou alta | o mais depressa possível, e indicamos-lhe a data |
| publicamos um aviso de segurança e atribuímos-lhe o crédito, se quiser | quando a correção estiver disponível; por omissão, no máximo 90 dias após a sua comunicação, mais cedo se a vulnerabilidade for explorada |

O mesmo endereço está indicado em [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## No âmbito

- figala.dev, o painel, a API (`/v1`), o servidor MCP remoto (`/mcp`), o início de sessão;
- o isolamento entre clientes: aceder à aplicação, à base de dados, aos ficheiros, aos registos ou à cache de build de
  outro cliente a partir do seu próprio projeto é, para nós, a classe de erro mais importante;
- a CLI `figala` e o respetivo servidor MCP, o plugin para agentes e as skills;
- as partes da plataforma numa aplicação em `figala.app`: o encaminhamento, o TLS, o proxy de reativação, as páginas de erro.

**Fora do âmbito:** o código das aplicações que os nossos clientes executam na Figala. Se uma aplicação em `figala.app` ou
num domínio próprio for vulnerável, informe o respetivo proprietário; se for usada para phishing ou malware, utilize o
[formulário de denúncia](https://figala.dev/report).

## Regras para testes

Não tomaremos medidas legais contra investigação feita de boa-fé que respeite estas regras:

- use apenas a sua própria Conta e os seus próprios projetos; o plano gratuito é suficiente para quase tudo;
- pare assim que vir dados que não são seus, não os guarde e diga-nos o que viu;
- sem negação de serviço, testes de carga, spam, engenharia social nem ataques físicos;
- sem análise automatizada de endereços em `figala.app` nem de domínios próprios: pertencem aos nossos clientes.

## A CLI: versões suportadas e atualizações

- As correções de segurança são disponibilizadas numa nova versão da CLI. A versão mais recente é gratuita para todos e
  funciona nos mesmos sistemas que as anteriores, por isso corrigimos a versão mais recente e não portamos as correções
  para versões anteriores.
- Disponibilizamos atualizações de segurança para a CLI durante, pelo menos, cinco anos: até, pelo menos, dezembro de 2031.
- A opção `--version` mostra a sua versão. Atualize com `npm install -g figala@latest`, `brew upgrade figala` ou o
  [script de instalação](https://figala.dev/install.sh).
- Os avisos de segurança são publicados no GitHub, em [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Lista de materiais de software

Cada versão da CLI inclui um SBOM no formato CycloneDX: `dist/figala.cdx.json` dentro do pacote npm, e
`figala.cdx.json` e `figala-binaries.cdx.json` junto da versão publicada no GitHub. As respetivas somas de verificação estão em `SHA256SUMS`, que
inclui uma atestação de proveniência de build.

## Como protegemos os seus dados

As medidas técnicas e organizativas estão enumeradas no Anexo 1 do
[Acordo de Tratamento de Dados](https://figala.dev/legal/dpa). A sandbox e os limites de rede das suas aplicações encontram-se na
[página de limites](limits.md).
