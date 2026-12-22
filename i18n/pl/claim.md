---
description: Wdróż folder, zanim założysz konto Figala, a potem przejmij aplikację za pomocą linku do przejęcia; limity wdrożenia przed zalogowaniem.
nav: Wdrożenie przed zalogowaniem
updated: 2026-11-20
source: claim.md
source_hash: 54eeb118d927e7ed
translation: machine
---
# Wdrożenie przed zalogowaniem

Możesz wdrożyć folder, zanim będziesz mieć konto. Aplikacja od razu się buduje i uruchamia, ale otworzyć ją może tylko osoba, która ją przejmie.
W ten sposób agent najpierw pokazuje ci działającą aplikację, a o rejestrację prosi potem.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

Narzędzie `deploy` lokalnego serwera MCP zwraca link do przejęcia (`claim_url`) bezpośrednio.

## Co możesz zrobić przed zalogowaniem

| Tak | Nie |
|---|---|
| wdrażać folder, raz za razem | własna domena |
| ustawiać zmienne | e-mail aplikacji |
| baza danych | wolumin |
| czytać logi | udostępnienie aplikacji publicznie |

Adres aplikacji działa od początku, ale dopóki aplikacja nie zostanie przejęta, wszyscy poza osobą przejmującą widzą neutralną stronę.

## Zasady

- **Jedna godzina.** Aplikacja, której nikt nie przejmie, jest usuwana po jednej godzinie.
- **Link do przejęcia działa przez 15 minut.** Poproszenie o nowy (`figala claim`) unieważnia poprzedni, dlatego agent
  tworzy go wtedy, gdy możesz go od razu otworzyć.
- **Aplikację dostaje ten, kto zaakceptuje link.** Nie przekazuj go dalej; agent przekazuje ci go bez zmian i nigdy sam
  go nie otwiera.
- **Po przejęciu** aplikacja jest darmowym projektem w twojej osobistej organizacji, pod wybranym przez ciebie adresem
  (`<name>.figala.app`); po krótkiej kontroli treści każdy może ją otworzyć. Karta nie jest potrzebna. Tymczasowy
  dostęp agenta wygasa: aby kontynuować, agent się loguje (`figala login`).
- **Dzienny limit** obowiązuje dla każdego adresu sieciowego, a przy dużym obciążeniu platforma może odmówić wdrożeń przed
  zalogowaniem (`sandbox.daily_limit`, `sandbox.no_capacity`). Wdrożenia po zalogowaniu nie mają takiego limitu.

## Dla agenta

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

API, które za tym stoi: `POST https://api.figala.dev/v1/sandbox/deployments` bez uwierzytelnienia zwraca wdrożenie
i tymczasowy `agent_token`; `POST /v1/sandbox/deployments/{id}/claim` zwraca `claim_url`, `user_code`, `expires_in`
i `interval`. Odpytuj `GET /v1/sandbox/deployments/{id}` co `interval` sekund, aż `status` przyjmie wartość `claimed`. Pełny
przewodnik logowania dla agentów: `https://figala.dev/auth.md`.
