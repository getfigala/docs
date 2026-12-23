---
description: Como obter ajuda com a Figala: o endereço de suporte, os tempos de resposta por plano, o que incluir na mensagem e onde comunicar uma interrupção do serviço, um abuso ou uma vulnerabilidade.
updated: 2026-12-23
source: support.md
source_hash: de441f828532afeb
translation: machine
---
# Suporte

Escreva para **support@figala.dev**, em inglês ou húngaro.

| Plano | Primeira resposta |
|---|---|
| Gratuito | sem suporte pessoal: a documentação, os [códigos de erro](errors.md) e o seu agente |
| Pro, Studio, Agency | no prazo de 1 dia útil |
| Business | no prazo de 4 horas úteis, em primeiro lugar na fila |

O horário útil é de segunda a sexta-feira, das 9:00 às 17:00, hora da Hungria (Europe/Budapest), exceto nos feriados húngaros.
As perguntas sobre a sua conta, uma fatura, um cancelamento, um reembolso ou os seus dados pessoais são respondidas em todos os planos.

## Antes de escrever

- **Uma implementação (deployment) falhou:** `figala deployments` mostra o motivo, e [Códigos de erro](errors.md) indica o passo seguinte para cada um.
  O seu agente pode ler o mesmo motivo com a ferramenta `explain_failure`.
- **Algo parece estar em baixo:** consulte [status.getfigala.com](https://status.getfigala.com). Funciona fora da Figala, pelo que responde
  mesmo quando a Figala não responde.

## O que incluir na mensagem

- o projeto e o serviço, ou o endereço da aplicação;
- o ID da implementação (deployment) ou o código de erro, se existir;
- o que fez, o que esperava e o que aconteceu, com a hora e o seu fuso horário.

Nunca envie palavras-passe, tokens ou os valores de variáveis secretas. Não os pedimos.

## Outros endereços

| Para | Onde |
|---|---|
| Uma vulnerabilidade | [Segurança](security.md) |
| Phishing, malware ou conteúdo ilegal numa aplicação que é executada na Figala | o [formulário de denúncia](https://figala.dev/report) |
| Notificações legais | legal@figala.dev |
| Uma reclamação sobre a forma como os seus dados são tratados | o [formulário de reclamação sobre privacidade](https://figala.dev/privacy-complaint) |
