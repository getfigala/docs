---
description: Ligue o seu próprio domínio a uma aplicação Figala: os registos DNS, o domínio raiz (apex), a mudança de um domínio online sem tempo de inatividade e os passos por fornecedor de DNS (Cloudflare, INWX, Rackhost e outros).
nav: Domínios próprios
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Domínios próprios

Cada aplicação tem um endereço em `figala.app`. Para a servir no seu próprio domínio, adicione o domínio e configure dois
registos no seu fornecedor de DNS. A Figala emite o certificado e renova-o; você gere a sua zona DNS, nós apenas indicamos
o que deve configurar.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Com MCP: `add_domain` e depois `domain_status`. No `figala.toml`: `domains = ["www.example.com"]` no serviço.

## Os registos

| Tipo | Nome | Valor | Porquê |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (da saída do comando) | prova que o domínio é seu |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (o destino do projeto, da saída do comando) | envia o tráfego para a Figala |

A Figala verifica os registos a cada minuto com três resolvedores públicos e, depois, com menos frequência. Quando ambos
estão corretos, o certificado é emitido e o domínio fica online; com um fornecedor de DNS que publica rapidamente, demorou
3 minutos desde o CNAME até ao HTTPS (2026-11-06). Se algo estiver errado, `figala domains status` indica qual é o registo
e o que o DNS mostra em vez disso.

- Remova qualquer registo `A` ou `AAAA` antigo no mesmo nome. Um registo `CAA` tem de permitir um de `letsencrypt.org`,
  `pki.goog`, `ssl.com` ou `digicert.com`; caso contrário, não é possível emitir nenhum certificado, e o estado indica-o.
- Um registo TXT `_acme-challenge` que tenha ficado de um alojamento anterior pode bloquear o certificado; elimine-o.
- Os registos de e-mail (MX, SPF, DKIM, DMARC) não são alterados.

## O domínio raiz (example.com)

A raiz de uma zona não pode ter um CNAME, pelo que o domínio raiz (apex) depende do que o seu fornecedor de DNS oferece.
A Figala reconhece o fornecedor pelos servidores de nomes e indica os registos correspondentes.

| O seu fornecedor de DNS | Registos |
|---|---|
| tem ALIAS ou CNAME flattening (Cloudflare, INWX, Namecheap, Gandi) | um `ALIAS` (ou `CNAME` com flattening) para o mesmo destino, o TXT `_figala` e mais um TXT indicado na saída do comando |
| não tem | dois registos `A` para os endereços do edge da Figala: o modo `redirect` envia `example.com` para `www.example.com`, o modo `serve` serve a aplicação nesse domínio |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Os modos com registos `A` ainda não estão disponíveis. Até lá, use `www.example.com` como endereço principal ou transfira o
> DNS do domínio para um fornecedor com ALIAS (uma conta gratuita da Cloudflare serve); os registos de e-mail mantêm-se.

## Mudar um domínio online sem tempo de inatividade

Se o domínio estiver atualmente a servir um site noutro local, adicione-o com `--migration`. A Figala indica primeiro os
registos TXT e emite o certificado antes de você fazer a mudança; o CNAME (ou ALIAS) é a última coisa que altera, e o novo
alojamento responde com um certificado válido desde o primeiro pedido.

```bash
figala domains add www.example.com --migration
```

## Por fornecedor de DNS

### Cloudflare

- O `CNAME` pode passar pelo proxy (nuvem laranja). Nesse caso, a sua própria zona Cloudflare fica à frente do edge da
  Figala, e algumas definições da sua zona (cache, regras) aplicam-se antes das nossas.
- O domínio raiz funciona com CNAME flattening: adicione `example.com` como `CNAME`.
- Medido em 2026-11-06 (uma conta): online com HTTPS em 150 segundos.

### INWX

- O domínio raiz usa um registo `ALIAS`, juntamente com o registo TXT adicional indicado na saída do comando; sem esse TXT,
  o domínio não ficou online, com ele ficou em menos de 2 minutos (2026-11-06).
- Os registos MX e SPF na raiz mantêm-se ao lado do ALIAS.
- O «URL redirect» da INWX só responde em `http`: `https://example.com` não abriria, por isso a Figala não o utiliza.

### Rackhost

- Servidores de nomes `ns1-4.dns24.hu`. Adicione o `CNAME` e o `TXT` de um subdomínio no editor de DNS; medido em
  2026-11-06: online com HTTPS em 373 segundos.
- O domínio raiz: a Rackhost não tem ALIAS, por isso use `www` ou transfira o DNS (consulte a nota acima).

### Outros fornecedores

O `CNAME` e o `TXT` funcionam com todos os fornecedores. Alguns editores pedem o nome sem o domínio (`www` e
`_figala.www`); `figala domains status` mostra o que o DNS responde, para que possa verificar se o registo ficou no nome
correto.

## Limites

- Os domínios próprios estão incluídos num plano pago: Pro 1 (mais com o extra +1 domínio), Business 5; o plano gratuito
  não inclui nenhum, e a respetiva aplicação fica em `<name>.figala.app`. Um domínio, com o seu `www` e os restantes
  subdomínios, conta como um só.
- Um domínio pertence a um único projeto. Após a remoção, fica reservado durante 30 dias para a sua organização, para que
  mais ninguém o possa reivindicar entretanto.
- Não é possível adicionar um domínio durante uma implementação feita antes de iniciar sessão: reivindique primeiro a
  aplicação ([Implementar antes de iniciar sessão](claim.md)).
