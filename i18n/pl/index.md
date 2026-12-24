---
description: Wdróż pierwszą aplikację na Figala za pomocą agenta AI lub jednego polecenia, zanim jeszcze założysz konto, a potem ją przejmij.
nav: Wdróż pierwszą aplikację
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Wdróż pierwszą aplikację

<!-- box: fit -->

### Do czego służy Figala

Kompletne aplikacje: usługi webowe, workery w tle, zadania cron, Postgres z przywracaniem do punktu w czasie, magazyn plików i e-mail
aplikacji w jednym projekcie, za stałą miesięczną cenę, z danymi w UE (Norymberga). Twój agent AI może zrobić to wszystko.

### Do czego nie służy

Praca na GPU i uruchamianie modeli AI, funkcje edge, skrzynki pocztowe i newslettery. Żądanie może trwać najwyżej 125 sekund,
a przesyłany plik może mieć najwyżej 100 MB.

<!-- /box -->

Ta strona prowadzi cię do pierwszej aplikacji działającej na żywo. Są dwie drogi: wdraża ją twój agent albo uruchamiasz jedno polecenie. Obie
zaczynają się bez konta; na końcu dostajesz link, który przenosi projekt na twoje konto.

## 1. Podłącz agenta

Lokalny serwer MCP jest częścią polecenia `figala`, więc najpierw je zainstaluj (Node.js 22 lub nowszy):

```bash
npm i -g figala
```

Następnie dodaj serwer do agenta:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

Serwer hostowany loguje się przez OAuth w przeglądarce. Nie widzi twojego komputera, więc wdraża repozytoria
i szablony.

<!-- /tabs -->

Inni agenci oraz wtyczki z umiejętnościami: [Podłącz agenta](agents.md).

## 2. Poproś o wdrożenie

Otwórz folder aplikacji w agencie i napisz:

<!-- prompt -->

> Umieść tę aplikację na Figala.

<!-- /prompt -->

Agent odczytuje folder, tworzy plik `figala.toml`, jeśli aplikacja go potrzebuje, i wdraża. Jeśli aplikacja potrzebuje bazy danych,
agent ją tworzy i przekazuje aplikacji jej adres jako zmienną. Build startuje od razu, bez konta.

## 3. Przejmij projekt

Na końcu agent podaje ci link do przejęcia. Otwórz go, zaloguj się przez GitHub, Google lub e-mail, a projekt będzie twój.

1. **Otwórz link.** Pokazuje, co zostało wdrożone: usługi, bazę danych, adres.
2. **Zaloguj się lub zarejestruj.** Projekt trafia do twojej osobistej organizacji jako darmowy projekt, pod adresem `<name>.figala.app`.
   Karta nie jest potrzebna; własna domena i aplikacja, która nigdy nie usypia, są dostępne w planie Pro.
3. **Gotowe.** Podłącz GitHub, a każdy push uruchomi wdrożenie.

Aplikacja wdrożona przed zalogowaniem czeka na ciebie jedną godzinę; link do przejęcia działa 15 minut, a `figala claim` generuje
nowy. Więcej: [Wdrażanie przed zalogowaniem](claim.md).

## 4. To samo bez agenta

W folderze aplikacji, bez instalowania czegokolwiek:

```bash
npx figala deploy
```

CLI pakuje folder (bez `.git`, `node_modules`, `.env*` i tego, co wyklucza `.gitignore`), buduje go, czeka,
aż aplikacja zacznie działać na żywo, i wypisuje adres. Każde polecenie ma wyjście `--json`; uruchomione przez agenta lub w CI nigdy nie zadaje
pytań. Jeśli potrzebne jest zalogowanie, kończy działanie z kodem 3, a link znajduje się w wyjściu.

## Limity na pierwszy dzień

| Co | Limit | Co zrobić |
|---|---|---|
| Treść żądania | 100 MB | Duże pliki przesyłaj bezpośrednio do magazynu plików przez wstępnie podpisany URL. |
| Czas odpowiedzi | 125 s | Odpowiedź musi się do tego czasu zacząć; dłuższa praca powinna trafić do zadania lub workera. |
| Połączenie na żywo | 30 s | SSE i WebSocket wysyłają heartbeat co najmniej tak często. |
| Pliki cookie pod `figala.app` | nie są izolowane | Nigdy nie ustawiaj cookie w domenie nadrzędnej; dla wrażliwej aplikacji użyj własnej domeny. |
| Sekrety | nie w pliku | Klucze i hasła są zmiennymi (`figala env set`), nigdy nie trafiają do `figala.toml`. |

Wszystkie limity, bez upiększeń: [Limity](limits.md).

## Co dalej

<!-- next -->

- [Frameworki](frameworks/README.md): Next.js, Nuxt, React Router, Nitro i Astro, z przetestowaną konfiguracją.
- [figala.toml](figala-toml.md): usługi, bazy danych i zmienne w jednym pliku.
- [Własne domeny](domains.md): rekordy do ustawienia dla każdego dostawcy DNS, z domeną główną (apex).

<!-- /next -->
