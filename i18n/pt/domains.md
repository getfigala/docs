---
description: Ligue o seu próprio domínio a uma aplicação na Figala: os registos DNS, como defini-los no seu fornecedor de DNS, o domínio raiz (apex), a mudança de um domínio online sem interrupção e os passos por fornecedor de DNS (Cloudflare, INWX, Rackhost e outros).
nav: Domínios próprios
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Domínios próprios

Cada aplicação tem um endereço em `figala.app`. Para a servir no seu próprio domínio, adicione o domínio e defina dois registos no seu
fornecedor de DNS. A Figala emite o certificado e renova-o; a zona DNS é gerida por si, nós apenas indicamos o que
definir.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

O resultado indica o nome do seu fornecedor de DNS e inclui uma ligação para a respetiva página de DNS. Com MCP: `add_domain`, depois `domain_status`. Em `figala.toml`: `domains = ["www.example.com"]` no serviço.

## Os registos

| Tipo | Nome | Valor | Motivo |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (do resultado) | prova que o domínio é seu |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (o destino do projeto, do resultado) | envia o tráfego para a Figala |

A Figala verifica os registos a cada minuto com três resolvedores públicos e, depois, com menos frequência. Quando ambos estão corretos, o
certificado é emitido e o domínio fica online; com um fornecedor de DNS que publica rapidamente, demorou 3 minutos desde o
CNAME até ao HTTPS (2026-11-06). Se algo estiver errado, `figala domains status` indica qual é o registo e o que o DNS mostra
em vez dele.

- Remova um registo `A` ou `AAAA` antigo com o mesmo nome. Um registo `CAA` tem de permitir um destes: `letsencrypt.org`,
  `pki.goog`, `ssl.com` ou `digicert.com`; caso contrário, não é possível emitir um certificado, e o estado indica-o.
- Um registo TXT `_acme-challenge` deixado por um alojamento anterior pode bloquear o certificado; elimine-o.
- Os registos de e-mail (MX, SPF, DKIM, DMARC) não são alterados.

## Definir os registos no seu fornecedor

A Figala consulta os servidores de nomes do domínio e reconhece 35 fornecedores de DNS a partir deles. A página do domínio no painel,
`figala domains add` e `add_domain` indicam então:

- o nome do fornecedor e uma ligação para a página onde os seus clientes editam os registos DNS;
- os nomes dos registos tal como os editores de DNS os pedem, sem o domínio (`www` e `_figala.www`; `@` é o próprio
  domínio);
- as particularidades desse fornecedor, por exemplo, o facto de exigir um ponto no fim do valor de um `CNAME`.

### Com um clique

O [Domain Connect](https://www.domainconnect.org/) é uma norma aberta suportada pela Cloudflare, GoDaddy, IONOS, Vercel e outros
fornecedores. Quando o fornecedor aprovou o modelo da Figala, um botão leva-o à página do próprio fornecedor. Aí,
inicia sessão, vê os registos e aprova-os. A Figala nunca vê a sua palavra-passe, não obtém acesso à sua zona DNS e
não pode alterar nada nela posteriormente. A ligação é assinada, e o fornecedor verifica a assinatura com a chave pública que está no
DNS da própria Figala.

> [!NOTE]
> Os modelos da Figala estão prontos, mas ainda não estão ativos em nenhum fornecedor (24 de dezembro de 2026): cada fornecedor analisa-os primeiro.
> Até um fornecedor os ter, aparecem em alternativa a ligação para a sua página de DNS e os registos. A Figala consulta o fornecedor de cada vez,
> pelo que o botão aparece por si só assim que o modelo estiver ativo nesse fornecedor.

A opção de um clique destina-se a subdomínios, incluindo `www`. O domínio raiz (apex) e uma mudança com `--migration` exigem os passos abaixo.

## O domínio raiz (apex) (example.com)

A raiz de uma zona não pode ter um CNAME, pelo que o domínio raiz (apex) depende do que o seu fornecedor de DNS oferece. A Figala reconhece o
fornecedor a partir dos servidores de nomes e indica os registos correspondentes.

| O seu fornecedor de DNS | Registos |
|---|---|
| tem ALIAS ou CNAME flattening (Cloudflare, INWX, Namecheap, Gandi) | um `ALIAS` (ou um `CNAME` com flattening) para o mesmo destino, o TXT `_figala` e mais um TXT indicado no resultado |
| não tem | dois registos `A` para os endereços do edge da Figala: o modo `redirect` envia `example.com` para `www.example.com`, o modo `serve` serve a aplicação nesse domínio |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Os modos com registos `A` ainda não estão disponíveis. Até estarem, use `www.example.com` como endereço principal ou mude o
> DNS do domínio para um fornecedor com ALIAS (uma conta gratuita da Cloudflare serve); os registos de e-mail ficam como estão.

## Mudar um domínio online sem interrupção

Se o domínio serve atualmente um site noutro local, adicione-o com `--migration`. A Figala indica primeiro os registos TXT e emite o
certificado antes da mudança; o CNAME (ou ALIAS) é alterado em último lugar, e o novo alojamento responde com um certificado válido
desde o primeiro pedido.

```bash
figala domains add www.example.com --migration
```

## Por fornecedor de DNS

### Cloudflare

- O `CNAME` pode passar pelo proxy (nuvem laranja). Nesse caso, a sua própria zona da Cloudflare fica à frente do edge da Figala, e algumas
  definições da sua zona (cache, regras) aplicam-se antes das nossas.
- O domínio raiz (apex) funciona com CNAME flattening: adicione `example.com` como `CNAME`.
- Medido em 2026-11-06 (uma conta): online com HTTPS em 150 segundos.

### INWX

- O domínio raiz (apex) usa um registo `ALIAS`, juntamente com o registo TXT adicional indicado no resultado; sem esse TXT, o
  domínio não ficou online; com ele, ficou em menos de 2 minutos (2026-11-06).
- Os registos MX e SPF no apex mantêm-se ao lado do ALIAS.
- O "URL redirect" da INWX só responde em `http`: `https://example.com` não abriria, pelo que a Figala não o usa.

### Rackhost

- Servidores de nomes `ns1-4.dns24.hu`. Adicione o `CNAME` e o `TXT` para um subdomínio no editor de DNS; medido em
  2026-11-06: online com HTTPS em 373 segundos.
- O domínio raiz (apex): a Rackhost não tem ALIAS, por isso use `www` ou mude o DNS (consulte a nota acima).

### Outros fornecedores

O `CNAME` e o `TXT` funcionam com todos os fornecedores. A maioria dos editores pede o nome sem o domínio (`www` e
`_figala.www`), e o resultado indica-o dessa forma; `figala domains status` mostra o que o DNS responde, para que possa ver se
o registo ficou no nome certo.

## Limites

- Os domínios próprios estão incluídos nos planos pagos: Pro 1 (mais com o extra de +1 domínio), Business 5; o plano gratuito não inclui nenhum,
  e a sua aplicação fica em `<name>.figala.app`. Um domínio conta como um só, juntamente com o seu `www` e os seus outros subdomínios.
- Um domínio pertence a um projeto. Após a remoção, fica reservado durante 30 dias para a sua organização, para que mais ninguém
  o possa reivindicar entretanto.
- Não é possível adicionar um domínio numa implementação (deployment) feita antes de iniciar sessão: reivindique primeiro a aplicação ([Implementar (deploy) antes de iniciar sessão](claim.md)).
