---
description: Como comunicar uma vulnerabilidade de segurança na Figala, na CLI ou no servidor MCP, o que fazemos com a comunicação, que versões da CLI recebem correções e onde está a SBOM.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Segurança

Se encontrou uma vulnerabilidade na Figala, informe-nos primeiro e dê-nos tempo para a corrigir. Esta página explica como o fazer e o que pode
esperar de nós.

## Comunicar uma vulnerabilidade

Escreva para **support@figala.dev** com "Security" no assunto. Inclua:

- o que é afetado (figala.dev, o painel, a API, um endereço em `figala.app`, a CLI, o servidor MCP, o plugin
  para agentes) e a versão, se for a CLI;
- os passos para a reproduzir e o que um atacante ganha com ela;
- se já informou mais alguém e quando planeia publicar.

Não coloque os detalhes numa issue pública do GitHub.

| Nós | No prazo de |
|---|---|
| confirmamos que a comunicação chegou | 2 dias úteis |
| dizemos-lhe se conseguimos reproduzir a vulnerabilidade e que gravidade lhe atribuímos | 10 dias úteis |
| corrigimos um problema de gravidade crítica ou alta | o mais depressa possível, e comunicamos-lhe a data |
| publicamos um aviso de segurança e atribuímos-lhe o crédito, se quiser | quando a correção for lançada; por predefinição, o mais tardar 90 dias após a sua comunicação, ou mais cedo se a vulnerabilidade estiver a ser explorada |

O mesmo endereço consta de [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## No âmbito

- figala.dev, o painel, a API (`/v1`), o servidor MCP remoto (`/mcp`), o início de sessão;
- o isolamento entre clientes: aceder à aplicação, à base de dados, aos ficheiros, aos logs ou à cache de build de outro cliente a partir do seu próprio
  projeto é, para nós, a classe de erros mais importante;
- a CLI `figala` e o respetivo servidor MCP, o plugin para agentes e as skills;
- as partes de uma aplicação em `figala.app` que pertencem à plataforma: o encaminhamento, o TLS, o proxy de ativação, as páginas de erro.

**Fora do âmbito:** o código das aplicações que os nossos clientes executam na Figala. Se uma aplicação em `figala.app` ou num domínio próprio for
vulnerável, informe o respetivo proprietário; se for usada para phishing ou malware, use o [formulário de denúncia](https://figala.dev/report).

## Regras para os testes

Não tomaremos medidas legais contra investigação feita de boa-fé que siga estas regras:

- use apenas a sua própria Conta e os seus próprios projetos; o plano gratuito é suficiente para quase tudo;
- pare assim que vir dados que não são seus, não os guarde e diga-nos o que viu;
- nada de negação de serviço, testes de carga, spam, engenharia social ou ataques físicos;
- nada de análises automatizadas de endereços em `figala.app` ou de domínios próprios: pertencem aos nossos clientes.

## A CLI: versões suportadas e atualizações

- As correções de segurança são distribuídas numa nova versão da CLI. A versão mais recente é gratuita para todos e funciona nos mesmos sistemas que
  as anteriores, pelo que corrigimos a versão mais recente e não fazemos backport.
- Damos suporte à CLI com atualizações de segurança durante, pelo menos, cinco anos: até, pelo menos, dezembro de 2031.
- A opção `--version` mostra a sua versão. Atualize com `npm install -g figala@latest`, `brew upgrade figala` ou o
  [script de instalação](https://figala.dev/install.sh).
- Os avisos de segurança são publicados no GitHub, em [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Lista de materiais de software

Cada versão da CLI tem uma SBOM em formato CycloneDX: `dist/figala.cdx.json` dentro do pacote npm, e
`figala.cdx.json` e `figala-binaries.cdx.json` com a versão no GitHub. As respetivas somas de verificação estão em `SHA256SUMS`, que
inclui um atestado de proveniência do build.

## Como protegemos os seus dados

As medidas técnicas e organizativas estão enumeradas no Anexo 1 do
[Acordo de Tratamento de Dados](https://figala.dev/legal/dpa). O que separa os clientes uns dos outros, e o que testamos, com a
data da última execução, está em [figala.dev/security](https://figala.dev/security). A empresa, todos os fornecedores que têm contacto com os seus
dados e o que ainda falta estão em [figala.dev/trust](https://figala.dev/trust). Os segredos têm uma página própria:
[Como são tratados os segredos](secrets.md). A sandbox e os limites de rede das suas aplicações estão na [página de limites](limits.md).
