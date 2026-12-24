---
description: Como a Figala armazena segredos. Encriptação de variáveis, quem pode ler um valor, onde é ocultado e onde não é, builds, pré-visualizações, agentes, rotação após uma fuga, exportação e eliminação.
nav: Como são tratados os segredos
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Como são tratados os segredos

Um segredo é um valor de que a sua aplicação precisa e que mais ninguém deve ver: uma chave de API, uma palavra-passe, uma chave de assinatura. Na Figala, é uma
[variável](variables.md), e cada nova variável é um segredo, a menos que o seu nome tenha um prefixo público. Esta página indica onde o
valor é armazenado, quem o pode ler e o que fazer quando há uma fuga.

## Onde é armazenado um valor

| Local | Como |
|---|---|
| A base de dados da plataforma | Encriptado com AES-256-GCM. Cada valor tem a sua própria chave de dados, e essa chave é protegida por uma chave mestra (encriptação de envelope). O valor encriptado está associado à sua linha: se for copiado para outra, não pode ser desencriptado |
| Cópias de segurança dessa base de dados | Os mesmos valores encriptados. A chave mestra não está na base de dados nem nas respetivas cópias de segurança |
| O cluster | Enquanto a aplicação está em execução, as suas variáveis estão num Secret do Kubernetes no namespace próprio do projeto, e o cluster armazena os Secrets encriptados |
| A sua aplicação | Variáveis de ambiente do processo, em texto simples, como qualquer aplicação espera |
| Implementações (deployments) anteriores | Cada implementação (deployment) guarda uma cópia encriptada dos valores com que foi executada, para que uma reversão inicie a aplicação tal como estava |

A chave mestra é detida pela Figala. Não existe uma chave gerida pelo cliente: no caso de dados que a Figala não deva conseguir ler, encripte-os
no browser ou do seu lado, com uma chave que nunca armazene aqui.
[Quem gere a Figala](https://figala.dev/trust) explica o que isso significa.

## Quem pode ler um valor

| Quem | O que obtém |
|---|---|
| Listagem de variáveis: o painel, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | Os nomes. O valor de um segredo é `null` para todos, incluindo os proprietários |
| `figala run`, `figala db connect` | Os valores, para um único comando ou ligação local. Requer um proprietário ou administrador, ou um token com o âmbito `admin`, e cada utilização fica no registo de auditoria |
| `figala export` | Os valores, em `variables.json` e `env/`. Só os proprietários e os administradores a podem iniciar, e cada transferência fica no registo de auditoria |
| O seu agente através de MCP | Nunca um valor. Nenhuma ferramenta devolve um valor, pelo que este não pode ir parar a uma conversa |
| A sua aplicação | As suas próprias variáveis. Outro projeto não consegue aceder-lhes |
| O pessoal da Figala | A administração interna não tem nenhuma vista dos valores |

As alterações ficam no registo de auditoria com os nomes das variáveis, sem os valores.

## Onde os valores são ocultados e onde não são

Os valores de segredos conhecidos são substituídos por `[redacted]`:

- no registo de build,
- no registo de uma migração e de uma tarefa pontual (`figala job`),
- no excerto enviado para a explicação por IA de uma implementação (deployment) falhada. Aí, os formatos de chave comuns, as palavras-passe dentro de URLs e os
  endereços de e-mail também são removidos, mesmo que nunca tenham sido definidos como variável.

**O registo de execução não é ocultado.** O que a sua aplicação escreve durante a execução é armazenado tal como está. Não escreva tokens, cabeçalhos
de pedidos completos nem o ambiente.

Os valores com menos de 4 caracteres não são ocultados em lado nenhum: ocultá-los tornaria o registo ilegível.

## Segredos num build

- Um build recebe apenas as variáveis marcadas para o momento do build (`--build`) e as que têm um prefixo público.
- O valor chega ao build como um ficheiro de segredo montado, pelo que não é escrito numa camada da imagem. Um passo de build
  seu pode, ainda assim, copiá-lo para um ficheiro: não o faça.
- `NEXT_PUBLIC_`, `VITE_` e os outros [prefixos públicos](variables.md#public-prefixes-and-build-time) destinam-se a valores que o
  browser recebe. Tudo o que tenha um nome desses é público.

## Pré-visualizações

Uma pré-visualização recebe as variáveis da organização, do projeto e do seu próprio ambiente, nunca as de produção. Uma pré-visualização
de um pull request proveniente de um fork não recebe segredos da organização nem do projeto, e o seu build só é feito depois de um proprietário ou
administrador a aprovar ([Pré-visualizações](previews.md)).

## Definir um segredo em segurança

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Para um valor que ninguém precisa de conhecer, deixe que a Figala o crie. Em `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Não faça commit de segredos: `figala deploy` exclui os ficheiros `.env` do carregamento.

## Quando há uma fuga de um segredo

1. **Crie a nova chave** no serviço que a emitiu.
2. **Defina-a:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Volte a implementar (deploy):** `figala redeploy`. Até lá, as instâncias em execução mantêm o valor antigo.
4. **Revogue a chave antiga** no serviço que a emitiu. É este passo que põe fim à utilização indevida. Uma reversão para uma implementação (deployment) mais antiga repõe
   o valor com que essa implementação (deployment) foi executada, pelo que uma chave antiga já não pode funcionar.
5. **Consulte o registo de auditoria** no painel e procure `variables.reveal` e `variables.update`.

O que pode ser substituído na Figala:

| Credencial | Como |
|---|---|
| Token de API (`fgl_…`) | Revogue-o no painel e crie um novo. Os tokens expiram ao fim de 365 dias, no máximo, e só é armazenado um hash dos mesmos |
| Credencial SMTP | `figala mail smtp revoke <id>` e, em seguida, `figala mail smtp create` |
| Chaves de um bucket | `POST /v1/buckets/{id}/keys`, ou a página do bucket no painel |
| Um segredo gerado | `figala env set SESSION_SECRET --stdin` com um novo valor |
| Palavra-passe de uma base de dados | Ainda não disponível. O acesso a partir da Internet está desativado por predefinição, e `figala db public off` fecha-o de imediato; dentro do cluster, nenhum outro projeto consegue aceder à base de dados |

## Exportação e eliminação

Uma exportação contém todos os segredos, porque o projeto é seu; as suas partes são encriptadas em repouso e transferidas através de links
que funcionam durante uma hora ([Exportação e mudança](export.md)).

Quando um projeto é eliminado, as suas variáveis são mantidas encriptadas durante 7 dias, para que possa ser restaurado, e são depois eliminadas
permanentemente.

## Comunicar um problema

Se um segredo aparecer onde esta página diz que não pode aparecer, informe-nos: [Segurança](security.md).
