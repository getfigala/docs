---
description: Wdróż folder, zanim założysz konto Figala, a potem przejmij aplikację za pomocą linku do przejęcia; limity wdrożenia przed zalogowaniem się.
nav: Wdrożenie przed zalogowaniem się
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Wdrożenie przed zalogowaniem się

Możesz wdrożyć folder, zanim założysz konto. Build i uruchomienie aplikacji następują od razu, ale otworzyć ją może tylko
osoba, która ją przejmie. W ten sposób agent najpierw pokazuje ci działającą aplikację, a dopiero potem prosi o rejestrację.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

Narzędzie `deploy` lokalnego serwera MCP zwraca link do przejęcia (`claim_url`) bezpośrednio.

## Co możesz zrobić przed zalogowaniem się

| Tak | Nie |
|---|---|
| wdrażać folder dowolną liczbę razy | własna domena |
| ustawiać zmienne | e-mail aplikacji |
| baza danych | wolumin |
| czytać logi | publiczne udostępnienie aplikacji |

Plik `figala.toml` w folderze działa także tutaj, w ramach tych limitów: ustawienia jednej usługi, jedna baza Postgres i
zmienne. To, co musi poczekać, aż się zalogujesz (kolejne usługi, woluminy, magazyn plików, e-mail, własne domeny), jest pomijane, a
`config.warnings` w wyniku wymienia każdą z tych części. CLI robi to od wersji 0.3.0; wcześniejsze wersje ignorują ten plik przed
zalogowaniem się.

Adres aplikacji działa od początku, ale do czasu przejęcia wszyscy poza osobą przejmującą widzą neutralną stronę.

## Zasady

- **Jedna godzina.** Aplikacja, której nikt nie przejmie, jest usuwana po jednej godzinie.
- **Link do przejęcia działa przez 15 minut.** Poproszenie o nowy (`figala claim`) unieważnia poprzedni, dlatego agent
  tworzy go wtedy, gdy możesz go od razu otworzyć.
- **Kto zaakceptuje link, ten otrzymuje aplikację.** Nie przekazuj go dalej; agent podaje ci go w niezmienionej postaci i nigdy
  sam go nie otwiera.
- **Po przejęciu** aplikacja jest darmowym projektem w twojej organizacji osobistej, pod wybranym przez ciebie adresem
  (`<name>.figala.app`); po krótkiej kontroli treści każdy może ją otworzyć. Karta nie jest potrzebna. Tymczasowy dostęp
  agenta wygasa: aby kontynuować, agent się loguje (`figala login`).
- **Limit dzienny** obowiązuje dla każdego adresu sieciowego, a platforma może odrzucać wdrożenia przed zalogowaniem się, gdy jest
  obciążona (`sandbox.daily_limit`, `sandbox.no_capacity`). Wdrożenia po zalogowaniu się nie mają takiego limitu.

## Dla agenta

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

API, z którego to korzysta: `POST https://api.figala.dev/v1/sandbox/deployments` bez uwierzytelniania zwraca wdrożenie
i tymczasowy `agent_token`; `PUT /v1/projects/{project_id}/config` z tym tokenem stosuje treść pliku
`figala.toml`; `POST /v1/sandbox/deployments/{id}/claim` zwraca `claim_url`, `user_code`, `expires_in`
i `interval`. Odpytuj `GET /v1/sandbox/deployments/{id}` co `interval` sekund, aż `status` będzie miał wartość `claimed`. Pełny
przewodnik po logowaniu dla agentów: `https://figala.dev/auth.md`.
