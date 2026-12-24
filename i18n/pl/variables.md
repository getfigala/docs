---
description: Zmienne środowiskowe w Figala: domyślnie sekrety, publiczne prefiksy, wartości dostępne podczas buildu, zakresy, odwołania do baz danych i innych usług, generowane sekrety oraz zmienne automatyczne.
nav: Zmienne i sekrety
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Zmienne i sekrety

Konfiguracja, która nie jest kodem, trafia do zmiennych: klucze, hasła, adresy, flagi funkcji. Nowa zmienna jest
**sekretem**, chyba że jej nazwa ma publiczny prefiks: wartość sekretu jest szyfrowana, maskowana w logu buildu i nie jest
zwracana przy wyświetlaniu listy zmiennych. [Jak obsługiwane są sekrety](secrets.md) wyjaśnia, kto nadal może odczytać sekret i co zrobić,
gdy dojdzie do jego wycieku.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

W MCP: `set_env` i `get_env`. Zmiana zaczyna obowiązywać przy następnym wdrożeniu; `figala redeploy` ponownie wdraża działającą
wersję bez buildu.

## Publiczne prefiksy i czas buildu

Zmienne o nazwach zaczynających się od `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` lub `GATSBY_`
nie są sekretami i są przekazywane także do buildu, ponieważ framework umieszcza je w kodzie, który otrzymuje przeglądarka.
Zmiana takiej zmiennej wymaga nowego buildu (`figala deploy` lub push). Każdą inną zmienną można udostępnić podczas buildu za pomocą
`--build`.

## Zakresy

Zmienna należy do usługi (domyślnie), środowiska, projektu lub organizacji (`--scope`). Pierwszeństwo ma węższy
zakres: wartość usługi zastępuje wartość środowiska, a ta zastępuje wartość projektu.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Odwołania

Wartość może wskazywać na inny zasób tego samego środowiska za pomocą `${{name.KEY}}`. Odwołanie jest rozwiązywane przy każdym wdrożeniu,
więc zawsze ma aktualną wartość; odwołanie do sekretu samo jest sekretem.

| Odwołanie | Wartość |
|---|---|
| `${{db.DATABASE_URL}}` | baza danych `db` ([Bazy danych](databases.md#the-variables-the-app-gets) zawiera listę wszystkich kluczy) |
| `${{api.PRIVATE_URL}}` | `http://api`: usługa `api` w sieci projektu |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app`: publiczny adres usługi `web` |
| `${{files.S3_BUCKET}}` | bucket `files` i jego klucze `S3_*` ([Magazyn plików](storage.md)) |
| `${{mail.SMTP_URL}}` | e-mail aplikacji z własnymi danymi uwierzytelniającymi SMTP usługi ([E-mail aplikacji](email.md)) |

Nieznane odwołanie zatrzymuje wdrożenie przed rozpoczęciem buildu (`build.variables_unresolved`, z nazwą
odwołania); poprzednia wersja nadal działa.

## W pliku figala.toml

Wartości, które nie są sekretami, oraz odwołania mogą znajdować się w pliku; sekrety nigdy.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` tworzy losowy sekret (64 znaki szesnastkowe) przy pierwszym wdrożeniu i później go zachowuje:
szablony używają go do kluczy sesji i kluczy szyfrowania.

## Zmienne automatyczne

Każda usługa otrzymuje poniższe zmienne; ich nazwy są zastrzeżone, podobnie jak każda nazwa zaczynająca się od `FIGALA_`.

| Zmienna | Wartość |
|---|---|
| `PORT` | port, na którym aplikacja musi nasłuchiwać, pod adresem `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production` lub nazwa podglądu (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | identyfikator działającego wdrożenia |
| `FIGALA_PUBLIC_URL` | publiczny adres usługi, jeśli go ma |

## Programowanie lokalne

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` nie zapisuje sekretów na dysku, a z bazą danych łączy się przez lokalny tunel.
