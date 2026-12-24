---
description: Co wysyłają CLI Figala i serwery MCP, a czego nie wysyłają. Bez telemetrii, bez identyfikatora instalacji, bez raportów o awariach; dokładne nagłówki, co opuszcza twój folder przy wdrożeniu i jak długo jest przechowywane.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Co wysyła CLI

CLI Figala nie ma telemetrii. Nie wysyła zdarzeń użycia, identyfikatora instalacji ani raportów o awariach i nie sprawdza dostępności aktualizacji. Nie ma
czego wyłączać.

Łączy się z `api.figala.dev` tylko wtedy, gdy polecenie potrzebuje platformy: `figala help` i `figala --version` nie otwierają żadnego połączenia
(zmierzono w wersji 0.3.0 dnia 2026-12-24). Z innymi adresami łączy się w dwóch przypadkach: wdrożenie z folderu przesyła paczkę pod
adres podany przez API, a `figala db connect`, `figala db shell` i `figala run` otwierają tunel do twojej bazy danych.

## Przy każdym żądaniu

- Nagłówek `User-Agent`: wersja CLI, system operacyjny i wersja Node.js, na przykład `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Twój token, jeśli jesteś po zalogowaniu, oraz organizacja, w której pracujesz.

Dziennik połączeń (adres IP, ścieżka, czas) jest przechowywany przez 30 dni na potrzeby bezpieczeństwa i rozwiązywania problemów.

## Przy wdrożeniu z folderu

- Pliki z folderu, z wyjątkiem tych, które pomijają `.gitignore` i `.figalaignore`. `.git`, `node_modules`, `.figala` i każdy plik `.env*`
  zawsze pozostają na twoim komputerze.
- Bez konta ([wdrożenie przed zalogowaniem](claim.md)) także wersja CLI i nazwa agenta, który je uruchamia, jeśli agent podaje
  ją w zmiennej środowiskowej (`claude-code`, `codex`, `cursor`), a w przeciwnym razie `figala-cli`. Razem z twoim adresem IP służą do egzekwowania
  dziennego limitu i są usuwane po 30 dniach.

## Serwery MCP

- **Lokalny** (`figala mcp`): to jest CLI, więc obowiązuje wszystko powyżej. Nie wysyła twojej rozmowy ani twoich promptów; wywołanie narzędzia
  wysyła tylko własne parametry.
- **Hostowany** (`mcp.figala.dev`): otrzymuje wywołania narzędzi wykonywane przez twojego agenta, wraz z ich parametrami, oraz nazwę klienta, któremu
  udzielono dostępu. Nie widzi twojego komputera ani rozmowy.

Zmiany wprowadzone przez człowieka lub przez agenta są widoczne w dzienniku audytu twojej organizacji przez rok: która osoba lub który token, co, kiedy i z jakiego
adresu IP.

## Na twoim komputerze

- `.figala/` w projekcie: do którego projektu należy folder. Przed zalogowaniem także token tymczasowej aplikacji.
- Token logowania w systemowym pęku kluczy; gdy nie ma pęku kluczy, w pliku, który tylko ty możesz odczytać.

Kod źródłowy CLI i lokalnego serwera MCP jest publiczny: [github.com/getfigala/cli](https://github.com/getfigala/cli). Pełna lista
danych, które przetwarzamy, znajduje się w [informacji o prywatności](https://figala.dev/legal/privacy).
